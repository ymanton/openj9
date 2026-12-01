---
type: guide
title: "Testing: AQA/TKG, Functional Tests and Native Unit Tests"
description: How OpenJ9 is tested - the test/ layout, TKG and playlist.xml targets, functional and command-line Java tests, native unit tests under runtime/tests and runtime/gc_tests, running and excluding tests, and the CI workflows.
tags: [testing, tkg, aqa, playlist, functional, cmdlinetester, native-tests, ci]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-01T19:20:16.658Z
sources:
  - id: openwiki-source-8f8154c28c27c38de07f56d4
    resource: repo://.github/workflows/autoTestPR.yml
  - id: openwiki-source-0294be172750a874865db84b
    resource: repo://.github/workflows/runAqa.yml
  - id: openwiki-source-3d60c1460a792b7348222e8c
    resource: repo://runtime/gc_tests/CMakeLists.txt
  - id: openwiki-source-8319f8c6656a757e41478b92
    resource: repo://runtime/tests/CMakeLists.txt
  - id: openwiki-source-fe37aa95d3c63b94e0dca889
    resource: repo://test/docs/OpenJ9TestUserGuide.md
  - id: openwiki-source-a6422389994cc9ec2256b00a
    resource: repo://test/functional/Java8andUp/playlist.xml
  - id: openwiki-source-2d58f6a6fcc12e1b2934dec9
    resource: repo://test/README.md
generated: { by: "bob", at: "2026-12-01T19:20:16.658Z" }
---

# Testing: AQA/TKG, Functional Tests and Native Unit Tests

OpenJ9 has three layers of tests:

<!-- openwiki: broken internal link [../../test] file "../../test" does not exist. Fix the href or restore the target, then delete this comment. -->
1. **Java-driven functional tests** under [`test/`](../../test). They run against a built SDK and are driven by the TKG test framework (Adoptium AQA).
<!-- openwiki: broken internal link [../../test/functional/cmdLineTests] file "../../test/functional/cmdLineTests" does not exist. Fix the href or restore the target, then delete this comment. -->
2. **Command-line tests** under [`test/functional/cmdLineTests`](../../test/functional/cmdLineTests). They launch the JVM with specific options and check its output.
<!-- openwiki: broken internal link [../../runtime/tests] file "../../runtime/tests" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../../runtime/gc_tests] file "../../runtime/gc_tests" does not exist. Fix the href or restore the target, then delete this comment. -->
3. **Native unit tests** under [`runtime/tests`](../../runtime/tests) and [`runtime/gc_tests`](../../runtime/gc_tests). They are C and C++ programs built together with the VM.

To build the product first, see [build-system.md](../build/build-system.md). The main entry docs are [`test/README.md`](../../test/README.md) and [`test/docs/OpenJ9TestUserGuide.md`](../../test/docs/OpenJ9TestUserGuide.md).

## Layout of `test/`

| Path | Role |
| --- | --- |
<!-- openwiki: broken internal link [../../test/TestConfig] file "../../test/TestConfig" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`test/TestConfig`](../../test/TestConfig) | The test configuration (`build.xml`, `scripts`, `resources`). `resources/excludes` holds exclude lists such as `latest_exclude_<ver>.txt` and `current_exclude_8.txt`, and `feature_*_exclude.txt` for feature-specific exclusions. |
<!-- openwiki: broken internal link [../../test/functional] file "../../test/functional" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`test/functional`](../../test/functional) | The functional test projects. Groups are split by minimum Java level (`Java8andUp`, `Java11andUp`, ... `Java22andUp`, `Java21Only`) and by feature (`JIT_Test`, `VM_Test`, `CacheManagement`, `DDR_Test`, `Jsr292`, `UnsafeTest`, `Valhalla`, `NativeTest` and others). `build.xml` and `testVars.mk` tie them together. |
<!-- openwiki: broken internal link [../../test/functional/cmdLineTests] file "../../test/functional/cmdLineTests" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`test/functional/cmdLineTests`](../../test/functional/cmdLineTests) | Command-line tests, one directory per topic (`gcCheck`, `criu`, `fips`, `dumpromtests` and others). They are driven by XML files and run through a `cmdLineTester` harness. |
<!-- openwiki: broken internal link [../../test/Utils] file "../../test/Utils" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`test/Utils`](../../test/Utils) | Helper code used by tests. |
<!-- openwiki: broken internal link [../../test/docs] file "../../test/docs" does not exist. Fix the href or restore the target, then delete this comment. -->
| [`test/docs`](../../test/docs) | The user guide, prerequisites and dependent-libraries docs. |

TKG itself is not part of the repository. The quick start clones it into `test/TKG`.

## Running tests

The quick start in [`test/README.md`](../../test/README.md):

```
cd openj9/test
git clone https://github.com/adoptium/TKG.git
cd TKG
export TEST_JDK_HOME=/my/openj9/jdk
make compile                       # downloads libs and compiles tests
make _sanity.functional.regular    # generates makefiles and runs tests
```

Key environment variables are `TEST_JDK_HOME` (required), `BUILD_LIST` (limit the projects compiled and run), `SPEC`, `JDK_VERSION`, `JDK_IMPL` and `NATIVE_TEST_LIBS`. TKG auto-detects some of these.

Make targets compose three dimensions:

- **level**: `sanity`, `extended`, `special`
- **group**: `functional`, `system`, `openjdk`, `external`, `perf`, `jck`
- **type**: `regular`, `native`

Targets look like `_sanity`, `_functional`, `_extended.perf`, `_sanity.native` or `_extended.functional.native`. To run specific targets use `make _testList TESTLIST=name1,name2`, where the names are `testCaseName` values from playlist files. Level, group and type cannot be used inside `TESTLIST`.

## Playlist files

Each test project has a `playlist.xml` validated against TKG's `playlist.xsd`. Each `<test>` element defines:

- `testCaseName`: the target name.
- `command`: the shell command, built from TKG variables such as `$(JAVA_COMMAND)`, `$(JVM_OPTIONS)`, `$(TEST_RESROOT)` and `$(REPORTDIR)`. For TestNG-based tests it runs `org.testng.TestNG` against the project's `testng.xml`.
- `levels`, `groups` and `impls` (for example `openj9` and `ibm`): selection metadata.
- Optional `<disables>` with an issue link to disable the test.

[`test/functional/Java8andUp/playlist.xml`](../../test/functional/Java8andUp/playlist.xml) is a typical example, with sanity-level functional targets run through TestNG. For command-line tests, see for example [`gcCheck/playlist.xml`](../../test/functional/cmdLineTests/gcCheck/playlist.xml), where targets are named `cmdLineTester_*` and read an XML description of expected output.

### Adding a test

For a TestNG functional test, add the class to an existing `<test>` in `testng.xml`, or create a new `<test>` and add a matching entry to `playlist.xml`. A new test method in an existing class is picked up automatically. See the FAQ in [`test/README.md`](../../test/README.md).

### Excluding a test

- Add a `<disables><disable><comment>issue URL</comment></disable></disables>` block inside the `<test>` element in `playlist.xml`.
- For a TestNG test, add a line with the class, the issue number and the platform specs to `test/TestConfig/resources/excludes/latest_exclude_$(JDK_VERSION).txt`.
- Comment `auto exclude test <testName>` on a GitHub issue. The `autoTestPR.yml` workflow runs TKG's `disable.py` and opens a pull request.

The user guide has a longer treatment: exclusion by variation, implementation, vendor, Java version, platform or mode.

## Native unit tests

<!-- openwiki: broken internal link [../../runtime/tests] file "../../runtime/tests" does not exist. Fix the href or restore the target, then delete this comment. -->
[`runtime/tests`](../../runtime/tests) is added to the CMake build and holds one directory per component under test. Examples:

- `port`, `thread`, `jsig`: see [port-and-thread-libraries.md](../platform/port-and-thread-libraries.md)
- `shared`, `sharedclassapi`, `shared_service`: see [shared-classes-cache.md](../vm/shared-classes-cache.md)
- `bcverify`, `vm`, `vm_lifecycle`, `lazyclassload`, `redirector`
- `jvmtitests`, `jni`, `jniarg`, `clinkerffi`, `annotationtests`, `algorithm`, `gp`

<!-- openwiki: broken internal link [../../runtime/tests/cutest] file "../../runtime/tests/cutest" does not exist. Fix the href or restore the target, then delete this comment. -->
Some directories are added only on certain platforms. For instance `aixerrmsg` is AIX-only, `unresolved` is Linux-only and `zos` is z/OS-only. [`runtime/tests/cutest`](../../runtime/tests/cutest) is the C test harness (`CuTest`) that these programs share. It links the port, util and thread libraries.

<!-- openwiki: broken internal link [../../runtime/gc_tests] file "../../runtime/gc_tests" does not exist. Fix the href or restore the target, then delete this comment. -->
[`runtime/gc_tests`](../../runtime/gc_tests) holds two GC native suites, `hooktests` and `rwlocktests` (see [garbage-collection.md](../gc/garbage-collection.md)).

Platform-specific limits on tests are written in the CMake files themselves, so look at [`runtime/tests/CMakeLists.txt`](../../runtime/tests/CMakeLists.txt) before assuming a test runs everywhere.

## Continuous integration

<!-- openwiki: broken internal link [../../.github/workflows] file "../../.github/workflows" does not exist. Fix the href or restore the target, then delete this comment. -->
- GitHub workflows in [`.github/workflows`](../../.github/workflows):
  - `runAqa.yml` runs AQA builds and tests when a pull request comment starts with `run aqa`.
  - `autoTestPR.yml` is the auto-exclusion bot described above.
  - `presubmit.yml` is a manually dispatched linter.
  - `openwiki-update.yml` refreshes the generated OpenWiki on a schedule.
  - The `Triage*` and `triggerTriagerx.yml` workflows handle issue triage.
<!-- openwiki: broken internal link [../../buildenv/jenkins] file "../../buildenv/jenkins" does not exist. Fix the href or restore the target, then delete this comment. -->
- Jenkins pipelines are in [`buildenv/jenkins`](../../buildenv/jenkins). Its [`README.md`](../../buildenv/jenkins/README.md) explains how a PR comment can request a compile-only or compile-and-test build for a given spec, and lists the supported levels, groups and platforms.

## Which tests to use for a change

| Changing | Look at |
| --- | --- |
| JIT behavior | `test/functional/JIT_Test`, `Jsr292` and the `cmdLineTests` projects that use `-Xjit` options. See [jit-compilation-control.md](../jit/jit-compilation-control.md) |
| JITServer | [`Testing.md`](../../doc/compiler/jitserver/Testing.md) and the `x86-64_linux_jit` spec in Jenkins. See [jitserver.md](../jit/jitserver.md) |
| Shared classes | `test/functional/CacheManagement`, `runtime/tests/shared` |
| CRIU | `test/functional/cmdLineTests/criu`. See [checkpoint-restore-criu.md](../vm/checkpoint-restore-criu.md) |
| GC options | `cmdLineTests/gcCheck`, `gcRegressionTests` |
| Diagnostics, DDR | `test/functional/DDR_Test`, `cmdLineTests/dumpromtests`. See [dtfj-ddr-and-dump-analysis.md](../diagnostics/dtfj-ddr-and-dump-analysis.md) |
