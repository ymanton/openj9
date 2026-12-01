---
type: architecture
title: JITServer (Remote JIT Compilation)
description: How JITServer moves JIT compilation to a separate server process - client/server roles, compilation lifecycle, messaging and networking, client sessions and caches, remote front end and resolved methods, CHTable and IProfiler caching, AOT cache, memory model, build and debugging.
tags: [jit, jitserver, remote-compilation, networking, caching, aot-cache]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T19:20:16.658Z
sources:
  - id: openwiki-source-9f2e17a7900723706c5b5987
    resource: repo://doc/compiler/jitserver/AOTCache.md
  - id: openwiki-source-00ad679a0a9dd9cf5d50b636
    resource: repo://doc/compiler/jitserver/CHTable.md
  - id: openwiki-source-837c0f7cdc87848c8f571cfd
    resource: repo://doc/compiler/jitserver/ClientSession.md
  - id: openwiki-source-e8546df15452a59f36d557ae
    resource: repo://doc/compiler/jitserver/Frontend.md
  - id: openwiki-source-323c9855aa326850f5517cbb
    resource: repo://doc/compiler/jitserver/Memory.md
  - id: openwiki-source-98b77e7675ef096ba40bde40
    resource: repo://doc/compiler/jitserver/Messaging.md
  - id: openwiki-source-5f56fec2b5fa20b47cb1eead
    resource: repo://doc/compiler/jitserver/Networking.md
  - id: openwiki-source-e80c4627039f12a200d702ed
    resource: repo://doc/compiler/jitserver/Overview.md
  - id: openwiki-source-d1295a5cc0fcdccd607a95c7
    resource: repo://runtime/CMakeLists.txt
  - id: openwiki-source-9f0f9c04923e4974d160626e
    resource: repo://runtime/compiler/CMakeLists.txt
  - id: openwiki-source-a994cfdaba73697a63314be5
    resource: repo://runtime/compiler/env/VMJ9Server.hpp
  - id: openwiki-source-83160bcfa6295d419871e465
    resource: repo://runtime/compiler/net/CommunicationStream.hpp
  - id: openwiki-source-3927e692bbadf0bf35d56a26
    resource: repo://runtime/compiler/runtime/JITClientSession.hpp
  - id: openwiki-source-f71ce4703cfe9032b1f0bcde
    resource: repo://runtime/compiler/runtime/JITServerAOTCache.hpp
generated: { by: "bob", at: "2026-12-01T19:20:16.658Z" }
---

# JITServer (Remote JIT Compilation)

<!-- openwiki: broken internal link [../../doc/compiler/jitserver] file "../../doc/compiler/jitserver" does not exist. Fix the href or restore the target, then delete this comment. -->
JITServer is a disaggregated JIT. A **client** JVM runs the application and sends compilation requests over the network to a **server** process where only the JIT compiler is active. The user-facing docs are in [`doc/compiler/jitserver`](../../doc/compiler/jitserver), starting from its [`README.md`](../../doc/compiler/jitserver/README.md). The implementation is spread across the normal compiler directories and is enabled with the `J9VM_OPT_JITSERVER` build flag.

Related pages: [jit-compiler-architecture.md](jit-compiler-architecture.md), [jit-compilation-control.md](jit-compilation-control.md) and [aot-compilation-and-relocation.md](aot-compilation-and-relocation.md).

## Roles

Details are in [`Overview.md`](../../doc/compiler/jitserver/Overview.md).

- **Server.** The `jitserver` launcher ([`runtime/jitserver_launcher/jitserver.c`](../../runtime/jitserver_launcher/jitserver.c)) starts a JVM that halts after startup and listens for compilation requests. It defaults to 64 compilation threads, raisable with `-XcompilationThreadsNNN`, and serves multiple clients at once. It can do all compilation types, including AOT, thunks and hot compilations.
- **Client.** An ordinary JVM started with `-XX:+UseJITServer`. If the server is unavailable, the client falls back to local compilation and can reconnect later.

Typical options: `-XX:JITServerAddress` (default `localhost`), `-XX:JITServerPort` (default 38400), `-XX:+JITServerLogConnections`, `-XX:+RequireJITServer` (exit the client if the server fails) and TLS encryption. See [`Usage.md`](../../doc/compiler/jitserver/Usage.md).

## Compilation lifecycle

1. The client generates a request and queues it.
2. A client compilation thread takes it and serializes the request to the server.
3. The server listener thread receives it and queues it on the server.
4. A server compilation thread starts the compile.
5. During the compile, the server sends **queries** to the client about the VM, classes, options and profiling data.
6. A final message carries the compiled code.
7. The client relocates and installs the code.

Client-side code is in [`JITClientCompilationThread.cpp`](../../runtime/compiler/control/JITClientCompilationThread.cpp): `remoteCompile` starts the request, `handleServerMessage` answers server queries and `remoteCompilationEnd` finishes. Server-side code is in [`JITServerCompilationThread.cpp`](../../runtime/compiler/control/JITServerCompilationThread.cpp), with `TR::CompilationInfoPerThreadRemote` as the server compilation thread class. Shared helpers are in `JITServerHelpers.cpp`.

## Messaging and networking

<!-- openwiki: broken internal link [../../runtime/compiler/net] file "../../runtime/compiler/net" does not exist. Fix the href or restore the target, then delete this comment. -->
Protocol details are in [`Messaging.md`](../../doc/compiler/jitserver/Messaging.md) and [`Networking.md`](../../doc/compiler/jitserver/Networking.md). The code is in [`runtime/compiler/net`](../../runtime/compiler/net).

- Every message needs a response, so messages are exchanged in pairs. The client sends only compilation requests. The server sends all other message types.
- Each message type is defined in `MessageTypes.hpp` and fixes the number, order and types of the datapoints. Datapoints are trivially copyable types or types with `onRecv()` and `onSend()` specializations in `RawTypeConvert`.
- Client and server must run matching protocol versions. `CommunicationStream` keeps `MAJOR_NUMBER` and `MINOR_NUMBER`. Adding or changing a message type requires incrementing the version.
- `TR_Listener` is the server listener thread. It opens a TCP socket and polls for connections. `CommunicationStream` is the base class for reading and writing. `ClientStream` and `ServerStream` specialize it. Streams are assigned to queued compilation entries, not permanently to a thread.
- TLS through OpenSSL is optional (`LoadSSLLibs.cpp`). A network error throws `JITServer::StreamFailure`.

## Front end and resolved methods

On the server, the normal front-end classes are specialized to fetch information from the client ([`Frontend.md`](../../doc/compiler/jitserver/Frontend.md)):

- `TR_J9ServerVM` specializes `TR_J9VM` ([`VMJ9Server.hpp`](../../runtime/compiler/env/VMJ9Server.hpp)), and `TR_J9SharedCacheServerVM` specializes it for AOT.
- `J9::ClassEnv`, `J9::VMEnv` and `J9::ObjectModel` have server variants that do remote calls or read caches.

Resolved methods ([`ResolvedMethod.md`](../../doc/compiler/jitserver/ResolvedMethod.md)) become `TR_ResolvedJ9JITServerMethod` and `TR_ResolvedRelocatableJ9JITServerMethod`. Creating one on the server also creates a "mirror" on the client. Resolved methods are created so often that their messages are a large part of total traffic, so some answers are cached inside them from `TR_ResolvedJ9JITServerMethodInfo`.

A common bug source is code that dereferences a client pointer such as a `J9Class*` on the server. This crashes or corrupts data. New compiler code must fetch the data from the client instead ([`Problem.md`](../../doc/compiler/jitserver/Problem.md)).

## Caching and client sessions

Without caching, a compilation makes hundreds of remote calls, which would cost the client more CPU than compiling locally ([`Caching.md`](../../doc/compiler/jitserver/Caching.md)). There are two kinds of cache:

- **Global (persistent)** caches for data stable over a client's life, such as GC mode, parent class or IProfiler data for compiled methods. They are dropped when classes unload or are redefined.
- **Per-compilation** caches on the compilation heap for data that is stable only during one compile.

Caches are per client, except that `-XX:+JITServerShareROMClasses` lets servers share ROM classes between clients.

Per-client state lives in `ClientSessionData` ([`JITClientSession.hpp`](../../runtime/compiler/runtime/JITClientSession.hpp), [`ClientSession.md`](../../doc/compiler/jitserver/ClientSession.md)). It holds `ClassInfo` (including the full ROM class copy), `J9MethodInfo`, `VMInfo` and the server copy of the CHTable. All sessions are in `ClientSessionHT`, indexed by a random client ID. Unloaded and redefined classes are processed at the start of every compilation, and inactive sessions are purged periodically. Adding a new cached item means updating the structures, the `ClassInfoTuple` and `JITServerHelpers`, and bumping the protocol `MINOR_NUMBER`.

**CHTable.** The server keeps a per-client cache of the class hierarchy table. The client tracks changes and sends a delta once per compilation. The server frees a client's cache after 5 minutes without contact. See [`CHTable.md`](../../doc/compiler/jitserver/CHTable.md), [`JITServerPersistentCHTable.cpp`](../../runtime/compiler/env/JITServerPersistentCHTable.cpp) and [`JITServerCHTable.cpp`](../../runtime/compiler/env/JITServerCHTable.cpp).

**IProfiler.** `JITServerIProfiler` and `JITClientIProfiler` are allocated in `onLoadInternal` in `rossa.cpp`. Bytecode profile entries are cached in the client session. The client may send the data for a whole method when the server asks for one bytecode. See [`IProfiler.md`](../../doc/compiler/jitserver/IProfiler.md).

## Memory model

The server uses the same memory kinds as a regular JIT (scratch and persistent), but it creates a persistent allocator per client. When a client disconnects, its allocator is destroyed, which frees all of its caches at once and also reduces lock contention. A compilation enters per-client allocation with `enterPerClientAllocationRegion()`. RAII `PerClientAllocationRegion` and `GlobalAllocationRegion` objects switch between per-client and global allocation. See [`Memory.md`](../../doc/compiler/jitserver/Memory.md).

## JITServer AOT cache

The AOT cache lets the server share AOT code between clients that have different local shared class caches ([`AOTCache.md`](../../doc/compiler/jitserver/AOTCache.md)). Local AOT relocation records use opaque SCC offsets, which are not the same across clients. The server therefore builds **serialization records** that describe how to find the data behind each offset. A client-side `JITServerAOTDeserializer` uses these records to rewrite offsets before the normal relocation runtime relocates the method (see [aot-compilation-and-relocation.md](aot-compilation-and-relocation.md)).

The code is in [`JITServerAOTCache.cpp`](../../runtime/compiler/runtime/JITServerAOTCache.cpp), `JITServerAOTDeserializer.cpp` and `JITServerAOTSerializationRecords.hpp`. With `-XX:[+|-]JITServerAOTCachePersistence`, the server saves its named caches to disk periodically and loads them on demand, so new server instances can reuse them.

## Build, testing and debugging

- Build with `--enable-jitserver` on `configure`, or `J9VM_OPT_JITSERVER=1` for compiler-only builds ([`Build.md`](../../doc/compiler/jitserver/Build.md)). [`runtime/CMakeLists.txt`](../../runtime/CMakeLists.txt) adds `jitserver_launcher` only when `J9VM_OPT_JITSERVER` is set, and [`runtime/compiler/CMakeLists.txt`](../../runtime/compiler/CMakeLists.txt) does the same for the compiler's `net` directory. See [build-system.md](../build/build-system.md).
- Test procedures (local or Docker) are in [`Testing.md`](../../doc/compiler/jitserver/Testing.md). See also [test-framework.md](../testing/test-framework.md).
- Debugging guidance, including client and server crash causes and JitDump, is in [`Problem.md`](../../doc/compiler/jitserver/Problem.md). Option handling is in [`OptionsDev.md`](../../doc/compiler/jitserver/OptionsDev.md).
