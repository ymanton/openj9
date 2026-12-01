---
type: "Reference"
title: "Tracing, Tracepoints and RAS"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T19:20:16.658Z
sources:
  - id: openwiki-source-7cbf74316aa99e92a1bd8be2
    resource: repo://doc/diagnostics/AddingTracepoints.md
  - id: openwiki-source-f613e6f33b23f4c8d8664abe
    resource: repo://doc/diagnostics/VMState.md
  - id: openwiki-source-51b30f113f8dffd81ca5df92
    resource: repo://runtime/verbose/verbose.c
  - id: openwiki-source-c24faeaaa8ae890e5cdc592f
    resource: repo://runtime/vm/rastrace.c
generated: { by: "bob", at: "2026-12-01T19:20:16.658Z" }
---


# Tracing, Tracepoints and RAS

OpenJ9's RAS (reliability, availability, serviceability) tracing is built on OMR's trace engine ("UTE"), with OpenJ9 supplying the VM-side wiring (`runtime/rastrace`, `runtime/vm/rastrace.c`), per-component tracepoint definitions (`*.tdf`), and the `-verbose` output layer (`runtime/verbose`).

## Pipeline from definition to output

1. **Define** tracepoints in a component's `.tdf` file (e.g. `runtime/vm/j9vm.tdf`, `runtime/rastrace/j9trc.tdf`, `runtime/verbose/j9vrb.tdf`, `runtime/jvmti/j9jvmti.tdf`, `runtime/jnichk/j9jni.tdf`, `runtime/vmchk/j9vmchk.tdf`, `runtime/rasdump/j9dmp.tdf`, `runtime/compiler/ras` for the JIT). The first line (`Executable=j9vm`) names the trace *module* used by `-Xtrace` selectors like `j9vm.123`.
2. **Generate** with `tracegen` (built from OMR; CMake: `omr_add_tracegen(j9vm.tdf)`; UMA: `*.tracesentinel` per TDF, then `tracemerge`). Output: `ut_<module>.h` (macros) and `ut_<module>.c` (module info), plus an updated `lib/J9TraceFormat.dat` used by the formatter. See [Build System](../build/build-system.md).
3. **Emit** at run time via the macro, e.g. `Trc_VM_xxx(thr, args...)`, which tests `<module>_UtActive[n]` and calls the trace interface's `Trace()` with the per-thread buffer (found via `J9VMThread`, or `j9thread_self()` + TLS for `NoEnv` tracepoints).
4. **Collect** into per-thread cyclic memory buffers; a trace worker thread (`startTraceWorkerThread` in `rastrace/trcmain.c`) and the queue code (`trcqueue.c`) write them to files, to subscribers (`trcRegisterTracePointSubscriber`) or to snap dumps (`trcTraceSnap`).
5. **Format** either online (`-Xtrace:print`, `trcformatter.c`, reading `J9TraceFormat.dat`) or offline with `traceformat`.

## Startup (`configureRasTrace`)

`runtime/vm/rastrace.c::configureRasTrace` runs early in VM init. If no `-Xtrace` option exists, it uses the platform default. If the *rightmost* `-Xtrace` is `-Xtrace:none` the trace DLL is not loaded; otherwise the trace DLL (`J9_RAS_TRACE_DLL_NAME`) is flagged `EARLY_LOAD`. All `-Xtrace:` arguments are consumed from the VM args; they are parsed later by the trace engine itself (`trcoptions.c`). See [JVM Startup](../vm/jvm-startup-and-shutdown.md).

## The rastrace library (`runtime/rastrace`)

| File | Responsibility |
|---|---|
| `trcmain.c` | Engine lifecycle, trace registration, snap, subscriber/listener APIs, worker thread. |
| `trcoptions.c` | `-Xtrace` option table: `minimal`, `maximal`, `count`, `print`, `iprint`, `external`, `exception`, `output`, `buffers`, `suspend`/`resume`, `suspendcount`/`resumecount`, `trigger`, `methods`, `properties` file, etc. Sub-option errors go through `reportCommandLineError`. |
| `trccomponent.c`, `trcengine.c` | Component (module) registry and enable bitmaps; `trcGetComponent` returns the active bitmap range. |
| `trctrigger.c`, `method_trigger.c` | `-Xtrace:trigger=` actions (e.g. dump on a tracepoint). |
| `method_trace.c` | Java method entry/exit tracing (`-Xtrace:methods=`). |
| `trclog.c`, `trcqueue.c`, `trcformatter.c`, `trcmisc.c`, `trcwrappers.c` | Output, queues, formatting, helpers (including `UT_THREAD_FROM_ENV`). |
| `j9trc.tdf`, `dg.tdf`, `mt.tdf` | Tracepoints for the trace engine, data-gathering and method trace. |

Levels: 0–1 on by default (written to the cyclic buffers used by GC history and snap dumps), 2 on after startup, 3–9 increasingly detailed. Types: event, exception, entry/exit (incl. exception exits), assert, debug.

## Rules for adding tracepoints (from `doc/diagnostics/AddingTracepoints.md`)

* **Append only.** New tracepoints go at the end of the `.tdf`; numbering follows file order, and the formatter from a newer release must format traces from older releases (also required by Health Center).
* **Never change a signature.** If the type, order or count of format specifiers changes, mark the old one `Obsolete` and add a new tracepoint. `Overhead`, `Level`, `NoEnv` and cosmetic template text may change.
* **Overhead** > the preprocessor threshold (default 1) compiles the tracepoint away; use for very hot paths.
* Parameters are *not* type-checked against the template: a `%s` given an integer or `%x` given a 64-bit value can corrupt the next parameter or crash the engine.
* Supported specifiers: `%d %u %lld %llu %x %llx %zu %zd %zx %f %p %s %.*s` (max 16 parameters).
* Test with `java -Xtrace:print=j9vm.122-123 -version`, or `-Xtrace:maximal=j9vm.123,output=trace.out` then `traceformat trace.out`; add `-Xtrace:none` first to suppress default tracepoints in the output.
* A *new module* needs a `.tdf`, tracegen output added to its build, inclusion of its generated header, and a registration call at module startup (with an optional unload call) — `UT_MODULE_LOADED(J9_UTINTERFACE_FROM_VM(vm))` appears in each module's `J9VMDllMain` at the `JIT_INITIALIZED` stage.
* `J9TraceFormat.dat` entry format: `<component>.<n> <type> <overhead> <level> <flag> <symbol> "<template>"` (types: 0 event, 1 exception, 2 entry, 4 exit, 5 exit-with-exception, 8 debug, 12 assert).

## `-verbose` (`runtime/verbose`)

`verbose.c` parses `-verbose:` options (`class`, `gc`, `gcterse`, `jni`, `dynload`, `sizes`, `stack`, `stackwalk=`, `stacktrace`, `shutdown`, `init`, `relocations`, `romclass`, `debug`, `module`/`nomodule` on Java 11+, `none`, plus `noclass`/`nogc`) into a settings struct, with errors reported as "unrecognised option for -verbose:<opt>". It hooks VM events to print output, and supports toggling `class` verbosity at run time. It also contains the **bytecode verifier error-message machinery** (`errormessage*.c`) used by `bcverify` to produce readable `VerifyError` text (see [Class Loading](../vm/class-loading-and-rom-ram-classes.md)). GC verbose logging lives in the separate `gc_verbose_*` libraries ([GC](../gc/garbage-collection.md)); JIT verbose/log output is controlled by `-Xjit:` options.

## VM state word

`J9VMThread->omrVMThread->vmState` is a 32-bit encoding of what the thread is doing. The high half names the component (0x1 interpreter, 0x2 GC, 0x3 stack growth, 0x4 JNI, 0x5 JIT compilation, 0x6 bytecode verifier, 0x7 runtime verifier, 0x8 shared class cache, 0x11 sniff-n-whack validator); for the JIT the low half encodes code-generation phase (high byte `0xFF`) or optimization and phase. Constants are `J9VMSTATE_*` in `runtime/oti/j9nonbuilder.h`. The state appears on crashes and in javacore ("VM flags"); `java -Xjit:vmstate=0x000501ff` decodes a value. See [`doc/diagnostics/VMState.md`](../../doc/diagnostics/VMState.md).

## Related

* [Dumps and DDR](dtfj-ddr-and-dump-analysis.md) — `snap` dump agent and `-Xdump:...:trace` triggers.
* [Hooks, JVMTI and Management](hooks-events-and-jvmti.md) — modules register their trace at `J9VMDllMain` stages.
