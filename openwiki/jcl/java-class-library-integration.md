---
type: "Reference"
title: "Java Class Library Integration (JCL, natives and OpenJ9 modules)"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T19:20:16.658Z
sources:
  - id: openwiki-source-6b97a90711eba404125745d7
    resource: repo://jcl/jpp_configuration.xml
  - id: openwiki-source-24364ee36c63b1b38e6017e1
    resource: repo://runtime/jcl/CMakeLists.txt
  - id: openwiki-source-272ac6634342148b40521e01
    resource: repo://runtime/jcl/common/vm_scar.c
  - id: openwiki-source-11ac30d23437b2c2082e67b5
    resource: repo://runtime/oti/vmconstantpool.xml
  - id: openwiki-source-45936914bb5e65ee76069cd1
    resource: repo://runtime/sunvmi/sunvmi.c
generated: { by: "bob", at: "2026-12-01T19:20:16.658Z" }
---


# Java Class Library Integration (JCL, natives and OpenJ9 modules)

OpenJ9 supplies the JVM; the bulk of `java.*` comes from OpenJDK. The integration has four parts: (1) **Java source overlays** in `jcl/src`, (2) **native implementations** of JDK `native` methods and the `JVM_*` interface in `runtime/jcl` and `runtime/sunvmi`, (3) a **VM constant pool** that lets VM C code reference well-known Java classes/fields/methods, and (4) build tools in `sourcetools`.

## Java sources (`jcl/src`)

`jcl/src/<module>/share/classes` holds Java code organised by Java module name:

* **Overlays of OpenJDK modules**: `java.base`, `java.desktop`, `java.logging`, `java.management`, `jdk.attach`, `jdk.jcmd`, `jdk.jlink`, `jdk.management`, `jdk.incubator.foreign`. These replace or add classes in the OpenJDK modules. For example `java.base` carries OpenJ9 versions of `java.lang.Class`, `ClassLoader`, `Object`, `String`, `StackWalker`, `Access`, `J9VMInternals`, plus `com.ibm.oti.vm.VM`, `BootstrapClassLoader`, `com.ibm.jit.JITHelpers`, `com.ibm.oti.util`, and `com.ibm.sharedclasses`.
* **OpenJ9-only modules** (`openj9.*`): `openj9.jvm` (RAS APIs `com.ibm.jvm.Dump`, `Log`, `Trace`, `Stats`), `openj9.sharedclasses`, `openj9.criu`, `openj9.cuda`, `openj9.gpu`, `openj9.dataaccess`, `openj9.dtfj`, `openj9.dtfjview`, `openj9.traceformat`, `openj9.zosconditionhandling`.

Sources are **not plain Java**: they contain **JPP** conditional-compilation comments such as `/*[IF JAVA_SPEC_VERSION >= 11]*/ ... /*[ENDIF]*/`, so one file serves many JDK levels. [`jcl/jpp_configuration.xml`](../../jcl/jpp_configuration.xml) defines configurations (e.g. `SIDECAR18-SE` for Java 8, with flag sets like `Sidecar18-SE`, `SharedClasses`, and feature flags such as `CRIU_SUPPORT`, `CRAC_SUPPORT`, `INLINE-TYPES`, `JFR_SUPPORT`, `OPENJDK_METHODHANDLES`, `OPENJCEPLUS_SUPPORT`) and the source-path list for each. The preprocessor itself is the Java program in `sourcetools/com.ibm.jpp.preprocessor` (built to `jpp.jar` by `sourcetools/buildj9tools.mk`). In an OpenJDK build the overlays are preprocessed and merged into the matching JDK modules by the OpenJDK-side make files; `sourcetools/JCL_Ant_Build/symlink_jcl.xml` supports IDE layouts.

`com.ibm.oti.vm.VM` and `J9VMInternals` are the Java-side counterparts of VM internals: class initialisation helpers, finalizer plumbing, JIT helpers, reflection support. The JDK calls into them from its own code, and native methods on them are implemented via the FastJNI / OutOfLineINL tables in `runtime/vm` ([Interpreter](../vm/interpreter-and-execution-core.md)).

## Native library: `jclse` (`runtime/jcl`)

[`runtime/jcl/CMakeLists.txt`](../../runtime/jcl/CMakeLists.txt) builds the shared library `jclse` (`jclse<version>`), linked with `sunvmi`, `omrsig`, `j9hookable`, `j9util*`, `j9thr`, `j9zlib` and others. Files under `runtime/jcl/common` implement JNI natives for classes in `jcl/src` and for the JDK (examples: `java_lang_Class.cpp`, `clsldr.cpp`, `com_ibm_oti_vm_VM.cpp`, `java_lang_J9VMInternals.cpp`, `java_lang_ref_Reference.cpp`, `java_lang_StackWalker.cpp`, `sun_misc_Unsafe.cpp`, `jdk_internal_vm_Continuation.cpp`, `jdk_internal_foreign_abi_UpcallStubs.cpp`, `jdk_jfr_internal_JVM_*.cpp`, `criu.cpp`, `attach.c`, `jclreflect.c`, `getstacktrace.c`, `mgmt*.c`). Platform pieces live in `unix/` and `win32/`. Which source files and exports are included for a given JDK level/config is described by UMA metadata in `runtime/jcl/uma` (`se8_*`, `se7_*`, `attach_*`, `criu_*`, `sun_misc_Unsafe_*`, …) and `natives.lst.ftl`, or by `exports.cmake` for CMake.

`jclse`'s `J9VMDllMain` (in `common/vm_scar.c`) participates in the stage machine ([JVM Startup](../vm/jvm-startup-and-shutdown.md)): it initialises unsafe memory tracking at `ALL_LIBRARIES_LOADED`, and at `JCL_INITIALIZED` runs `scarInit` and `completeInitialization`, wiring Java-level state (system properties, class loader fields, and so on) to the VM. It also cleans up at interpreter shutdown/unload. The `jclcinit.c` file performs JCL-side initialisation helpers.

## `JVM_*` interface (`runtime/sunvmi`, `runtime/j9vm`)

`sunvmi` implements the Sun VM interface (`JVM_*` functions) that OpenJDK's native libraries call (e.g. `JVM_FindClassFromClassLoader`, class/field/method reflection, array and monitor helpers). The launcher-side forwarders are provided by the [redirector](../architecture/repository-overview.md). `runtime/j9vm` additionally holds per-JDK-level VM interface files (`j7vmi.c`, `j8vmi.c`, `java11vmi.c`, `javanextvmi.cpp`, `valhallavmi.cpp`, `jvm.c`) and `j9vmnatives.xml`. Tracepoints for this layer are in `sunvmi.tdf`.

## VM constant pool

[`runtime/oti/vmconstantpool.xml`](../../runtime/oti/vmconstantpool.xml) lists the classes (`<classref>`), fields and methods the VM needs by name, many guarded by flags such as `opt_valhallaValueTypes` or `opt_valhallaStrictFields`. At build time the **VMCPTool** (`com.ibm.oti.VMCPTool.Main`, in `sourcetools/j9constantpool`, built as `j9vmcp.jar`) reads this XML plus the CMake cache and Java spec level and generates `j9vmconstantpool.c/.h`, which VM and JCL code use to refer to e.g. `J9VMJAVALANGSTRING_...` symbols and resolve them on demand. CMake exposes this as target `run_cptool`; everything linking `j9vm_interface` depends on it ([Build System](../build/build-system.md)). Similarly, `sourcetools/j9nls` generates NLS message headers.

## CDS adapter (`cdsadapter`)

`cdsadapter/com.ibm.cds` is a small Java bundle originally providing Equinox/OSGi "class data sharing" classes backed by OpenJ9's shared classes cache. Its README notes the code has moved to Eclipse Equinox (`org.eclipse.osgi.internal.cds`), so the directory is largely historical. The VM-side cache is covered in [Shared Classes Cache](../vm/shared-classes-cache.md).

## Related subsystems

* Management beans: `runtime/mgmt` plus `jcl/common/mgmt*.c` ([Hooks, JVMTI and Management](../diagnostics/hooks-events-and-jvmti.md)).
* DTFJ and trace formatter modules ([DDR/DTFJ](../diagnostics/dtfj-ddr-and-dump-analysis.md)).
* MethodHandle natives (`java_lang_invoke_MethodHandleNatives.cpp`), Valhalla and FFI natives ([Method Handles, Value Types, Foreign Linker](../vm/invokedynamic-valuetypes-and-foreign-linker.md)).
