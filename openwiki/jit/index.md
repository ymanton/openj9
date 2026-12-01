# Files

- [AOT Compilation, Relocations and Symbol Validation](aot-compilation-and-relocation.md)
- [JIT Compilation Control, Options and Profiling](jit-compilation-control.md) - How OpenJ9's JIT decides what to compile and when - invocation counts, compilation queue and threads, JIT states, recompilation triggers, option processing phases, VM hooks, profiling (IProfiler, JProfiling), OSR/nextGenHCR and code cache reclamation.
- [JIT Compiler Architecture (Testarossa)](jit-compiler-architecture.md) - Structure of OpenJ9's JIT compiler under runtime/compiler - how it extends the OMR compiler, front-end (VMJ9), IL generation, optimizer, per-architecture code generators, runtime and metadata, memory management, and the VM-side glue in codert_vm and jit_vm.
- [JITServer (Remote JIT Compilation)](jitserver.md) - How JITServer moves JIT compilation to a separate server process - client/server roles, compilation lifecycle, messaging and networking, client sessions and caches, remote front end and resolved methods, CHTable and IProfiler caching, AOT cache, memory model, build and debugging.
