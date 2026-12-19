# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog], [markdownlint],
and this project adheres to [Semantic Versioning].

## [1.0.3] - 2026-12-18

### Changes/Additions/Fixes in version 1.0.3

No API changes. This release rolls dependencies forward after the move of
the Senzing Java repositories out of `senzing-garage`, and changes where
the standalone server JAR is distributed from.

#### The server JAR is no longer published to Maven Central

`sz-sdk-grpc-<version>-server.jar` was attached to the Maven Central
deployment under a `server` classifier by a `build-helper:attach-artifact`
execution. That execution is removed.

It is a shaded JAR with no package relocation, so consuming it as a Maven
dependency added a second copy of Netty, Armeria, Guava, the AWS SDK and
SQLite to the consumer's classpath. It is also large: at 1.0.2 it was
80.6MB, about 90% of everything published to Maven Central under
`com.senzing` in December 2026, while Senzing's own code is roughly 2.5%
of its uncompressed contents.

**The JAR itself is not going away.** It is now attached to each GitHub
release, so it can be downloaded rather than built. The client library
`sz-sdk-grpc.jar` is unaffected and is still published to Maven Central as
the default artifact.

If you declare `com.senzing:sz-sdk-grpc` with the `server` classifier,
switch to running the JAR from the release. Artifacts published at 1.0.2
and earlier remain on Maven Central.

#### Release process

- `RELEASING.md` documents the release sequence, including the
  `gh release upload` step that attaches the server JAR built by the
  release deploy.
- A new `attach-server-jar` workflow acts as a backstop: on a published
  release it checks for a `*-server.jar` asset and, only if none is
  present, rebuilds from the tag and uploads one.

#### Dependency updates

- `com.senzing/senzing-commons` 4.0.4 to 4.0.7.
- `com.senzing/sz-sdk-auto` 1.1.1 to 1.1.2.
- `com.senzing/data-mart-replicator` 2.1.0 to 2.2.0.
- `io.netty/netty-bom` 4.2.20.Final to 4.2.22.Final.
- `build-helper-maven-plugin` 3.6.2 to 3.9.0.
- `exec-maven-plugin` 3.6.4 to 3.8.0.

#### Fixed

- The `com.senzing/sz-sdk` version range was `[4.4.0,4.9999999.9999999]`,
  one digit short in each position compared with the
  `[4.4.0,4.99999999.99999999]` used by `sz-sdk-java-auto` and
  `data-mart-replicator`. The ranges now match across the three
  repositories.

## [1.0.2] - 2026-12-09

### Changes/Additions/Fixes in version 1.0.2

Maintenance release: dependency updates (including the latest
`senzing-commons`, `sz-sdk-auto` and `data-mart-replicator`), Trivy
CVE fixes, compatibility with Senzing 4.5.0, and adoption of the
shared Java coding standards. No API changes.

#### Consumer-facing dependency updates (compile/runtime scope)

- Updated `com.senzing/senzing-commons` from 4.0.1 to 4.0.4.
- Updated `com.senzing/sz-sdk-auto` from 1.0.1 to 1.1.1.
- Updated `com.senzing/data-mart-replicator` from 2.0.1 to 2.1.0.
- Updated the `com.senzing/sz-sdk` minimum version from 4.3.0 to
  4.4.0.
- Updated `io.grpc/grpc-bom` from 1.81.0 to 1.85.1.
- Updated `com.google.protobuf/protobuf-java-util` from 4.35.0 to
  4.36.2.
- Updated `com.linecorp.armeria/armeria-bom` from 1.39.0 to 1.42.0.
- Updated `com.fasterxml.jackson/jackson-bom` from 2.21.3 to 2.22.4
  (addresses GHSA-r7wm-3cxj-wff9, CVE-2026-89407 and CVE-2026-89425
  in `jackson-core`, and CVE-2026-54512, CVE-2026-54513,
  CVE-2026-68497, CVE-2026-91776 and CVE-2026-91777 in
  `jackson-databind`).
- Updated `io.netty/netty-bom` from 4.2.15.Final to 4.2.20.Final
  (addresses CVE-2026-59901 in `netty-codec-compression`,
  CVE-2026-55851 in `netty-codec-haproxy`, CVE-2026-55831,
  CVE-2026-55833 and CVE-2026-56745 in `netty-codec-http`,
  CVE-2026-56819 in `netty-codec-http2`, and CVE-2026-75595, an SNI
  routing bypass in `netty-handler`).
- Updated `org.xerial/sqlite-jdbc` from 3.53.1.0 to 3.54.1.0 (matches
  `senzing-commons` 4.0.4 to satisfy the enforcer
  `requireUpperBoundDeps` rule).
- Updated `org.slf4j/slf4j-api` from 2.0.18 to 2.0.20.
- Updated `org.slf4j/slf4j-simple` from 2.0.18 to 2.0.20.
- Added a `dependencyManagement` override for `com.google.guava/guava`
  to 33.8.0-jre to address CVE-2026-102554. This dependency is brought
  in transitively by `grpc-services` (which still brings in 33.6.0-jre
  as of grpc 1.85.1). The override also pins
  `com.google.errorprone/error_prone_annotations` to 2.52.0 and
  `org.jspecify/jspecify` to 1.0.1 to satisfy the enforcer
  `requireUpperBoundDeps` rule; all three can be removed once
  `grpc-services` brings in guava 33.7.2 or later.
- Added a `dependencyManagement` override for `commons-io/commons-io`
  to 2.22.0 to satisfy the enforcer `requireUpperBoundDeps` rule.
  `senzing-commons` brings it in at two versions (2.20.0 via
  `commons-csv` and 2.22.0 via `commons-configuration2`); the override
  can be removed once `senzing-commons` aligns them.
- Updated the transitive `org.postgresql/postgresql` dependency (via
  `data-mart-replicator`) to 42.7.14, addressing CVE-2026-54291 (SCRAM
  authentication denial-of-service in pgjdbc).
- Updated the transitive `com.rabbitmq/amqp-client` dependency (via
  `data-mart-replicator`) to 5.37.0, addressing CVE-2026-63337,
  CVE-2026-69219 and CVE-2026-75516.
- Both of these were first fixed with interim `dependencyManagement`
  overrides. `data-mart-replicator` 2.1.0 now brings in the same
  versions directly, so 1.0.2 ships without those two overrides.

#### Test-scope dependency updates

- Updated `org.junit.jupiter/junit-jupiter` from 6.1.0 to 6.1.3.
- Updated `org.apache.commons/commons-configuration2` from 2.15.0 to
  2.15.1.

#### sz-sdk-java submodule

- Advanced the `sz-sdk-java` submodule pointer from the `4.3.0`
  release tag to `de29ea5` on `main`. The shared tests compiled from
  the submodule need these changes to build and pass against current
  Senzing releases:
  - The modernized JNI layer (`Modernize JNI layer (native
error-mapping cutover) (#356)` and `feat(core): move exception
code→class mapping into the native layer (#361)`). The 4.3.0 test
    code no longer compiles against the `staging-v4` native library.
  - `macOS test-JVM libzip fix + GDEV-4364 redo-test compat (#375)`.
    GDEV-4364 makes the engine enqueue a `REPAIR_ENTITY` redo when
    `deleteRecord()` removes an entity's last observation, which broke
    the `testCountRedoRecordsZero` and `testGetRedoRecordZero`
    empty-queue assertions; the shared tests now drain those redos
    first.
  - `Update test install check for Senzing 4.5.0 config files (#400)`
    and `Stop requiring defaultGNRCP.config in the test install check
(#418)`. Senzing 4.5.0 compiles `cfgVariant.json` into `libSz` and
    no longer installs it, so the shared test harness's
    `InstallLocations` check failed every test class with
    `InvalidInstallationException`; it now checks only for config
    files that 4.5.0 still installs.
  - `Adopt java-coding-standards 0.8.0 and fix javadoc snippet markup
(#420)`, along with the submodule's own dependency updates and
    `SzCoreEnvironment` locking fixes.
- Loosened the `RUNTIME_SENZING_VERSION` static-block strip regex in
  the `copy-install-utilities` maven-replacer-plugin execution
  (`static \{` → `static\s*\{`) to match the reformatted `static\n{`
  form now present upstream. The
  `verify-install-utilities-strip` antrun guardrail flagged the
  mismatch on the initial build attempt.

#### Java coding standards

- Adopted the shared
  [senzing-garage/java-coding-standards](https://github.com/senzing-garage/java-coding-standards)
  repo as a git submodule at `.java-coding-standards/` pinned to
  `0.8.0`, and reformatted all Java sources under `src/` with its
  tree-sitter formatter (`format_file.py`).
- The `checkstyle` profile now uses the shared
  `senzing-checkstyle.xml` and also checks test sources
  (`includeTestSourceDirectory`). Split one long assertion message
  literal in the engine tests and removed an unused import so test
  sources pass the 80-column limit.
- Removed the copied-in standards artifacts the submodule supersedes:
  `checkstyle.xml`, `checkstyle-suppressions.xml`,
  `.claude/java-coding-standards.md`, `.claude/scripts/fix_*.py` and
  `.vscode/java-formatter.xml`. Project-specific checkstyle
  suppressions now go in `checkstyle-suppressions-local.xml`.
- Added the `sz-sdk-java-grpc-faq` MCP server (`.mcp.json`), the
  `/init-java` slash command, Claude Code format/checkstyle hooks,
  and VS Code format-on-save and format tasks.

#### Build-only updates

- Updated `org.apache.maven.plugins/maven-compiler-plugin` from 3.15.0
  to 3.16.0.
- Updated `org.apache.maven.plugins/maven-surefire-plugin` from 3.5.5
  to 3.6.1.
- Updated `org.codehaus.mojo/build-helper-maven-plugin` from 3.6.1 to
  3.6.2.
- Updated `org.codehaus.mojo/exec-maven-plugin` from 3.6.3 to 3.6.4.
- Updated `org.jacoco/jacoco-maven-plugin` from 0.8.14 to 0.8.16.
- Updated `com.github.spotbugs/spotbugs-maven-plugin` from 4.9.8.3 to
  4.10.5.0.
- Updated `org.sonatype.central/central-publishing-maven-plugin` from
  0.10.0 to 0.12.0.
- Updated `actions/cache` GitHub Action from `v5.0.5` to `v6.1.0`.
- Updated `actions/checkout` GitHub Action from `v6.0.2` to `v7.0.1`
  across all workflows.
- Updated `actions/create-github-app-token` GitHub Action from `v3.2.0`
  to `v3.3.0` across all workflows.
- Updated `actions/setup-java` GitHub Action from `v5.2.0` to `v6.1.0`.
- Updated `madrapps/jacoco-report` GitHub Action from `v1.7.2` to
  `v1.8.0`.
- Skipped `**/pom.xml` in the super-linter Trivy configuration to
  avoid Maven Central rate limiting (HTTP 429) during linting; the
  dedicated Trivy dependency-scan workflow still scans Maven
  dependencies.
- Migrated `.github/renovate.json` from the deprecated
  `matchPackagePrefixes` to `matchPackageNames`.
- Grouped `org.slf4j:*` Maven updates in Dependabot so `slf4j-api` and
  `slf4j-simple` are always bumped together.
- Updated the Dockerfile `REFRESHED_AT` to 2026-12-09 and `Version`
  labels to 1.0.2.

## [1.0.1] - 2026-06-19

### Changes/Additions/Fixes in version 1.0.1

#### Consumer-facing dependency updates (compile/runtime scope)

- Updated `com.senzing/data-mart-replicator` from 2.0.0 to 2.0.1.
- Updated `com.senzing/sz-sdk-auto` from 1.0.0 to 1.0.1.
- Updated `com.senzing/senzing-commons` from 4.0.0 to 4.0.1.
- Updated `io.netty/netty-bom` from 4.2.13.Final to 4.2.15.Final
  (aligns with `data-mart-replicator` 2.0.1 to avoid enforcer
  `requireUpperBoundDeps` conflicts on transitive netty).
- Updated `com.google.protobuf/protobuf-java-util` from 4.34.1 to
  4.35.0.
- Updated `org.xerial/sqlite-jdbc` from 3.53.0.0 to 3.53.1.0.
- Updated `org.slf4j/slf4j-api` from 2.0.17 to 2.0.18.
- Updated `org.slf4j/slf4j-simple` from 2.0.17 to 2.0.18.

#### Test-scope dependency updates

- Updated `org.junit.jupiter/junit-jupiter` from 6.0.3 to 6.1.0.
- Updated `org.apache.commons/commons-configuration2` from 2.14.0 to
  2.15.0.

#### Build-only updates

- Updated `com.google.protobuf/protoc` (Maven plugin protocol compiler)
  from 4.34.1 to 4.35.0 to match the `protobuf.version` property.
- Updated `org.apache.maven.plugins/maven-enforcer-plugin` from 3.6.2 to
  3.6.3.
- Updated `org.apache.maven.plugins/maven-antrun-plugin` from 3.1.0 to
  3.2.0.
- Updated `actions/setup-java` GitHub Action from `v5` to `v5.2.0` in
  the `maven-darwin`, `maven-linux`, `maven-windows`,
  `trivy-dependency-scan`, and `create-javadoc-documentation` workflows.
- Updated `actions/checkout` GitHub Action from `v6` to `v6.0.2` across
  all workflows.
- Updated `actions/create-github-app-token` GitHub Action from `v3.1.1`
  to `v3.2.0` across all workflows.
- Updated `peaceiris/actions-gh-pages` GitHub Action from `v4` to
  `v4.1.0` in `create-javadoc-documentation`.
- Removed the `Code Change Policy` section from `.claude/CLAUDE.md`
  (which previously forbade direct file edits and commits by Claude)
  and added a new `Git Workflow Policy` section that prohibits
  force-push and mandates basing feature branches off the latest
  `origin/main`.

## [1.0.0] - 2026-05-16

### Changes/Additions/Fixes in version 1.0.0

- Promoted to first stable release.
- Applied Java coding standards and reformatted all source files
  (Allman braces for definitions, same-line braces for control flow,
  80-character line limit, Javadoc prose and tag reflow).
- Added `UnusedImports` checkstyle module (with `processJavadoc=true`
  default so Javadoc-only references count as valid usage).
- Removed unused wildcard static imports from `SzGrpcConfig` and
  `SzGrpcEngine`.
- Updated `sz-sdk-java` submodule pointer to the 4.3.0 release tag and
  adjusted the `maven-replacer-plugin` configuration and `WrapperMain`
  for the 4.3.0 `InstallUtilities` API (renamed `RUNTIME_OS_TYPE` to
  `RUNTIME_OS_FAMILY` and replaced the nested `OSType` enum usage with
  the new top-level `OperatingSystemFamily` enum, which is now also
  copied and repackaged into `com.senzing.sdk.grpc.server`).
- Added a `maven-antrun-plugin` build-time verification step
  (`verify-install-utilities-strip`) that fails the build early if the
  `RUNTIME_SENZING_VERSION` static-block strip in the generated
  `InstallUtilities.java` did not match the upstream source.
- Updated `io.netty/netty-bom` from 4.2.12.Final to 4.2.13.Final
  (addresses CVE-2026-42583, CVE-2026-42579, CVE-2026-42584,
  CVE-2026-42587).
- Updated `com.linecorp.armeria/armeria-bom` from 1.37.0 to 1.39.0
  (natively bundles netty 4.2.13.Final).
- Updated `io.grpc/grpc-bom` from 1.80.0 to 1.81.0 (required by
  armeria 1.39.0).
- Updated `com.fasterxml.jackson/jackson-bom` from 2.21.2 to 2.21.3
  (required by armeria 1.39.0).
- Updated `com.senzing/data-mart-replicator` from 2.0.0-beta.2.4 to
  2.0.0 (brings in postgresql 42.7.11 transitively, addressing
  CVE-2026-42198).
- Updated `com.senzing/senzing-commons` from 4.0.0-beta.3.0 to 4.0.0.
- Updated `org.apache.commons/commons-configuration2` from 2.13.0 to
  2.14.0.

## [0.8.0] - 2026-04-07

### Changes/Additions/Fixes in version 0.8.0

- Updated `io.grpc/grpc-bom` from 1.79.0 to 1.80.0.
- Updated `com.google.protobuf/protobuf-java-util` from 4.33.6 to 4.34.1.
- Updated `com.google.protobuf/protoc` from 4.33.2 to 4.34.1.
- Updated `io.netty/netty-bom` from 4.2.10.Final to 4.2.12.Final.
- Updated `com.senzing/data-mart-replicator` from 2.0.0-beta.2.2 to 2.0.0-beta.2.4.
- Updated `com.ibm.icu/icu4j` from 78.2 to 78.3.
- Updated `com.senzing/sz-sdk` minimum version from 4.1.0 to 4.3.0.
- Updated `com.github.spotbugs/spotbugs-maven-plugin` from 4.9.8.2 to 4.9.8.3.

## [0.7.2] - 2026-03-24

### Changes/Additions/Fixes in version 0.7.2

- Added Java code style and formatting settings (`checkstyle.xml`,
  `.vscode/java-formatter.xml`, `.vscode/settings.json`).
- Updated `checkstyle-suppressions.xml` to align with shared Senzing style
  (added `FileLength`, `NoWhitespaceAfter`; removed `LeftCurly`, `LineLength`
  suppressions now handled by `checkstyle.xml`).
- Updated `com.senzing/data-mart-replicator` dependency from 2.0.0-beta.2.1 to
  2.0.0-beta.2.2.
- Updated `com.linecorp.armeria/armeria-bom` from 1.36.0 to 1.37.0.
- Updated `com.fasterxml.jackson/jackson-bom` from 2.21.0 to 2.21.2.
- Updated `org.xerial/sqlite-jdbc` from 3.51.2.0 to 3.51.3.0.
- Updated `com.google.protobuf/protobuf-java-util` from 4.33.5 to 4.33.6.
- Updated `org.junit.jupiter/junit-jupiter` from 6.0.2 to 6.0.3.
- Updated `org.apache.maven.plugins/maven-surefire-plugin` from 3.5.4 to 3.5.5.
- Updated `org.apache.maven.plugins/maven-shade-plugin` from 3.6.1 to 3.6.2.
- Updated `org.apache.maven.plugins/maven-resources-plugin` from 3.4.0 to 3.5.0.

## [0.7.1] - 2026-03-05

### Changes/Additions/Fixes in version 0.7.1

- Fixed server JAR not being published to Maven Central by attaching it as a
  classified artifact (`server` classifier).

## [0.7.0] - 2026-03-02

### Changes/Additions/Fixes in version 0.7.0

- **Breaking:** Replaced `SzGrpcServices.getDataMartMessageQueue()` with
  `getInfoMessageConsumer()` returning `Consumer<String>`.
- **Breaking:** Replaced `SzGrpcServer.getDataMartMessageQueue()` with
  `getInfoMessageConsumer()`.
- Added new public constructor `SzGrpcServices(SzEnvironment, Consumer<String>)`
  allowing an external info message consumer to receive INFO messages without
  requiring data mart infrastructure.
- When both a data mart URI and an external info message consumer are provided
  (via the protected 4-argument constructor), both receive INFO messages.
- Updated maven central publishing to use `central-publishing-maven-plugin`
  version 0.10.0.

## [0.6.1] - 2026-02-25

### Changes/Additions/Fixes in version 0.6.1

- Fixed parsing of license expiration date to be tolerant of dates and timestamps.
- Updated dependency for `sz-sdk-auto` to version `0.5.1`
- Updated dependency for `data-mart-replicator` to version `2.0.0-beta.2.1`
- Updated dependency for `armeria-bom` to version `1.36.0`

## [0.6.0] - 2026-02-24

### Changes/Additions/Fixes in version 0.6.0

- **Breaking:** Changed `SzGrpcServices.configureServer(ServerBuilder)` to
  `configureServer(ServerBuilder, String)` — callers must now pass a data mart
  path prefix (e.g. `"/data-mart"`).
- **Breaking:** Removed `SzGrpcServices.DATA_MART_PREFIX`; use
  `SzGrpcServer.DATA_MART_PREFIX` instead.
- Made data mart path prefix configurable so callers can mount data mart
  endpoints at a custom path (e.g. `/api/senzing/data-mart`). The default
  `/data-mart` prefix is defined on `SzGrpcServer.DATA_MART_PREFIX`.

## [0.5.0] - 2026-02-24

### Changes/Additions/Fixes in version 0.5.0

- Refactored `SzGrpcServices` from `SzGrpcServer` to enable composition of the
  gRPC server in an existing Armeria server.
- Updated `data-mart-replicator` and `senzing-commons` dependencies.

## [0.4.1] - 2026-01-07

### Changes/Additions/Fixes in version 0.4.1

- Updated `com.senzing/data-mart-replicator` dependency to version 2.0.0-beta.1.4

## [0.4.0] - 2025-12-18

### Changes/Additions/Fixes in version 0.4.0

- Initial stable pre-release version.
- Adds handling core CORS `Access-Control-Allow-Origins` header.
- Updated dependencies.
