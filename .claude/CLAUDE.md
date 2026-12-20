# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## **IMPORTANT: Git Workflow Policy**

**Never force-push.** Use only regular `git push`. Force-push (including
`--force` and `--force-with-lease`) rewrites remote history and is
prohibited in this repository's workflow.

To avoid the need for a force-push, always base feature branches off
the **latest `origin/main`**:

1. `git fetch origin`
2. `git checkout main && git pull --ff-only origin main`
3. `git checkout -b <feature-branch>`
4. Make commits, then `git push`, then create the PR.

If `origin/main` has moved forward while you were working, **merge**
`origin/main` into the feature branch (or rebase locally before the
first push) — do **not** amend or rebase commits that have already
been pushed.

### Editing CLAUDE.md

When editing this file:

- Ensure Prettier formatting is followed (empty lines before/after lists, before code blocks, etc.)
- After making changes, the file will be autoformatted by Prettier
- Maintain proper Markdown structure with consistent spacing

## Project Overview

This is the **Senzing Java gRPC SDK** - a gRPC client and server implementation that provides remote access to Senzing entity resolution capabilities. The project consists of:

- **gRPC Client**: Java implementations of Senzing SDK interfaces that communicate over gRPC
- **gRPC Server**: Server that wraps the native Senzing Core SDK and exposes it via gRPC
- **Protocol Buffers**: Proto definitions in `sz-sdk-proto/` that define the gRPC service contracts

## Build Commands

### Basic Build

```bash
mvn clean install
```

### Build with Code Quality Profiles

```bash
# Run with checkstyle validation
mvn clean install -Pcheckstyle

# Run with spotbugs static analysis
mvn clean install -Pspotbugs

# Run with code coverage
mvn clean install -Pjacoco
```

### Running Tests

```bash
# Run all tests
mvn test

# Run a single test class
mvn test -Dtest=EngineBasicsTest

# Run a specific test method
mvn test -Dtest=EngineBasicsTest#testPrimeEngine
```

**Important**: Tests require environment variables `SENZING_PATH` and `SENZING_DEV_LIBRARY_PATH` to be set, pointing to a Senzing installation.

### Generate Javadoc

```bash
mvn javadoc:javadoc
```

### Build Shaded JARs

The build produces two artifacts:

- `sz-sdk-grpc.jar` - Client library only (default Maven artifact)
- `sz-sdk-grpc-server.jar` - Standalone server with all dependencies (shaded)

Both are created automatically during `mvn package`. Only the client
JAR (with its sources and javadoc JARs) is deployed to Maven Central;
since 1.0.3 the server JAR is attached to the GitHub release instead.
See `RELEASING.md`.

## Code Architecture

### Client-Server Design Pattern

The codebase follows a clean separation between client and server:

**Client-side** (`com.senzing.sdk.grpc` package):

- `SzGrpcEnvironment` - Main entry point for gRPC client, manages gRPC channel and lifecycle
- `SzGrpcEngine`, `SzGrpcConfig`, `SzGrpcConfigManager`, `SzGrpcDiagnostic`, `SzGrpcProduct` - Client implementations that communicate via gRPC stubs
- Each client class wraps a gRPC blocking stub and translates SDK interface calls to gRPC requests

**Server-side** (`com.senzing.sdk.grpc.server` package):

- `SzGrpcServer` - Main server class using Armeria framework
- `SzGrpcServer` can be constructed with an existing `SzEnvironment` or can create one from settings — the `manageEnv` flag controls whether the server destroys the environment on shutdown
- `SzGrpcEngineImpl`, `SzGrpcConfigImpl`, etc. - Service implementations that receive gRPC requests and delegate to native Senzing Core SDK
- `WrapperMain` - Entry point for standalone server execution
- Server implementations translate gRPC requests to Core SDK calls and handle exception mapping

### Key Architectural Patterns

**Environment Lifecycle Management**:

- `SzGrpcEnvironment` uses a state machine (`ACTIVE`, `DESTROYING`, `DESTROYED`) with read-write locks
- The `execute()` method ensures operations complete before destruction
- Client never destroys the gRPC channel - it's externally managed
- Server creates a restricted proxy of `SzEnvironment` (via `restrictedProxy()`) that prevents gRPC service implementations from destroying the actual environment — only the server controls destruction

**Exception Mapping**:

- Server creates structured JSON error messages with error codes, reasons, stack traces
- Client parses these JSON errors back into appropriate `SzException` subclasses
- See `SzGrpcEnvironment.createSzException()` and `SzGrpcServer.toStatusRuntimeException()`

**Streaming Support**:

- Export operations use server-side streaming (`StreamExportJsonEntityReport`, `StreamExportCsvEntityReport`)
- Client maintains export handle mappings to stream iterators
- Fibonacci sequence used for export handles to avoid collisions

**Builder Pattern**:

- `SzGrpcEnvironment.Builder` for client initialization
- `SzGrpcServerOptions` for server configuration with command-line parsing support

**Data Mart Replication** (optional):

- Server can be configured with `--data-mart-uri` to enable data mart replication via `SzReplicator`
- When enabled, data mart REST report endpoints are exposed at the `/data-mart` path prefix using Armeria's `AnnotatedService`
- Uses Jackson for JSON request/response conversion on the data mart endpoints

**CORS Support**:

- Server supports `--allowed-origins` for Cross-Origin Resource Sharing
- CORS decorator is applied to the entire server (not individual services) to handle path redirects consistently

### Generated Code

**Protocol Buffers** are compiled during build:

- Proto files in `sz-sdk-proto/` are compiled by `protobuf-maven-plugin`
- Generated code goes to `target/generated-sources/protobuf/`
- Maven replacer plugin adds Javadoc to generated gRPC service classes
- `InstallUtilities.java` is copied from the `sz-sdk-java` submodule and
  repackaged into `com.senzing.sdk.grpc.server` by the
  `maven-replacer-plugin` (see the `copy-install-utilities` execution in
  `pom.xml`). The copy applies four regex rewrites: (1) rewrite the
  package declaration, (2) rewrite the static import for
  `OperatingSystemFamily` to point at the repackaged copy, (3) rename
  `public static void main` to `notMain` (to avoid a competing entry
  point in the shaded server JAR), and (4) replace the
  `RUNTIME_SENZING_VERSION` static initializer block — which uses the
  package-private `NativeProduct`/`NativeProductJni` — with a simple
  `static { RUNTIME_SENZING_VERSION = null; }`. `WrapperMain` does not
  use the runtime-version value, so the field remains declared (for the
  other references in `InstallUtilities`) but is always `null`. The
  replacements are applied in `pom.xml` declaration order, and the
  `DOTALL` regex flag is what allows the strip pattern's non-greedy
  `.*?` to cross newlines and match the full multi-line static block.
- `OperatingSystemFamily.java` is also copied from the submodule into
  `com.senzing.sdk.grpc.server` by the `copy-operating-system-family`
  execution; it only needs its `package` declaration rewritten.
- A `maven-antrun-plugin` execution (`verify-install-utilities-strip`)
  runs at `process-sources` to confirm the generated
  `InstallUtilities.java` no longer contains `new NativeProductJni(`
  and does contain `RUNTIME_SENZING_VERSION = null;`. If either check
  fails, the build stops with a clear, actionable error message rather
  than letting it surface as a confusing "cannot find symbol" error
  against the generated-sources file. (Note: if the upstream source
  file itself is missing — e.g. the submodule renamed or moved it —
  `maven-replacer-plugin` fails earlier in `generate-sources` with its
  own "File ... does not exist" error.)

### Test Structure

Tests inherit from `AbstractGrpcTest` which:

- Starts a gRPC server before tests
- Provides shared test data and utilities
- Manages server lifecycle
- Tests are organized by SDK interface: `ConfigTest`, `EngineBasicsTest`, `EngineGraphTest`, etc.
- The `maven-compiler-plugin` excludes tests from the `sz-sdk-java` submodule (`com/senzing/sdk/core/**`) to prevent duplicate execution of core SDK tests

## Development Guidelines

### Dependencies and Shading

The build produces two JARs via `maven-shade-plugin`:

- **Server JAR** (`sz-sdk-grpc-server.jar`): Fat JAR bundling all dependencies (no package relocation). `sz-sdk` interfaces are excluded from the bundle (required on the classpath separately). Netty native transports are excluded (NIO transport is forced via system property).
- **Client JAR** (`sz-sdk-grpc.jar`): Contains only `com.senzing.sdk.grpc` classes, excluding the `server` subpackage.

### Armeria NIO Transport

The system property `com.linecorp.armeria.transportType=nio` must be set in a **static initializer** before any Armeria class is loaded. See `SzGrpcServer.java` lines 94-96 and `AbstractGrpcTest.java` lines 21-24. This is critical when adding new classes that use Armeria.

### When Adding New gRPC Methods

1. Update proto file in `sz-sdk-proto/`
2. Run `mvn generate-sources` to regenerate gRPC stubs
3. Implement server-side handler in appropriate `*Impl` class
4. Implement client-side method in corresponding gRPC client class
5. Map request/response objects and handle exceptions appropriately

### Exception Handling Convention

Server-side exception handling in `SzGrpcServices`:

- Map Java exception types to gRPC `Status` codes via `STATUS_MAP`
- For `SzException`, preserve error code in reason string as `SENZ<code>|<message>`
- Include stack trace and function information in JSON structure
- See `SzGrpcServices.inferStatus()` and `SzGrpcServices.toStatusRuntimeException()`

Client-side parsing in `SzGrpcEnvironment`:

- Extract error code from reason prefix
- Parse JSON error structure for additional context
- Reconstruct appropriate `SzException` subclass using `SzCoreUtilities.createSzException()`
- See `SzGrpcEnvironment.createSzException()`

### Checkstyle Suppressions

Shared suppressions live in
`.java-coding-standards/checkstyle/senzing-checkstyle-suppressions.xml`.
Project-specific suppressions go in `checkstyle-suppressions-local.xml`
at the project root, which the shared config loads automatically. See
"Java Coding Standards" below.

### SpotBugs Exclusions

Security and bug pattern exclusions are in `spotbugs-exclude.xml`.

## Running the Server

```bash
# Run the shaded server JAR
java -jar target/sz-sdk-grpc-server.jar \
  --ini-file <path-to-senzing-config> \
  --port 8261 \
  --concurrency 10

# See all available options
java -jar target/sz-sdk-grpc-server.jar --help
```

Key server options (from `SzGrpcServerOption`):

- `--ini-file` / `--settings` - Senzing configuration
- `--port` - gRPC server port (default: 8261)
- `--bind-address` - Network interface to bind
- `--concurrency` - Thread pool size for request handling
- `--grpc-concurrency` - gRPC executor concurrency
- `--allowed-origins` - CORS allowed origins (use `*` for any)
- `--data-mart-uri` / `--data-mart-database-uri` - Data mart database connection
- `--data-mart-processing-rate` - Data mart replication processing rate

## Project Structure Notes

- `sz-sdk-java/` - Included as Git submodule, provides shared tests and utilities
- `sz-sdk-proto/` - Proto definitions (shared across language implementations)
- Tests use `target/java-wrapper/bin/java-wrapper.bat` - a generated wrapper that sets up Senzing native library paths
- Demo code in `src/demo/java/` is included in test classpath for Javadoc snippets (Java 18+)

## Repository Home and Releasing

- This repository lives at `barrycaceres/sz-sdk-java-grpc` (transferred
  out of `senzing-garage` in December 2026). Use that owner for `gh`
  commands, links and release notes.
- The submodules (`sz-sdk-java`, which is private, `sz-sdk-proto` and
  `.java-coding-standards`) still live in `senzing-garage`. The
  workflows mint a GitHub App token for the private submodule with the
  owner set to `senzing-garage` explicitly; do not change it back to
  `github.repository_owner`.
- Releases are cut by hand from a clean `main`. **Follow `RELEASING.md`
  step by step** — in particular: warm the GPG agent in the foreground
  first, deploy to Maven Central before tagging, use a signed annotated
  tag, and create the GitHub release as a draft with
  `target/sz-sdk-grpc-server.jar` attached before publishing it.

## Maven Profiles

- `release` - Enables GPG signing for deployment
- `jacoco` - Code coverage reporting
- `checkstyle` - Style validation
- `spotbugs` - Static analysis with security checks (findsecbugs)
- `java-17` / `java-18+` - Java version-specific configurations for Javadoc

## Java Coding Standards

**IMPORTANT — apply when generating or modifying Java code:** All Java code
(new and existing) in this repository must conform to the formatting rules in
`.java-coding-standards/docs/java-coding-standards.md`. Apply these rules
**from the start** — do not write code first and reformat afterward. When in
doubt about a specific case (parameter alignment, method continuation,
ternary tier, javadoc reflow), read the full standards document or search
the FAQ:
`mcp__sz-sdk-java-grpc-faq__search_faqs(query="java formatting")`.

### Quick reference

- **80-character line limit** (enforced by checkstyle via `-Pcheckstyle`).
  Lines beyond 80 chars must be wrapped.
- **Allman braces** for class/interface/enum/method/constructor definitions
  (opening `{` on its own line, left-aligned with the declaration).
- **Same-line braces** for control flow: `if`/`else`/`for`/`while`/`do`/
  `try`/`catch`/`finally`/`switch`/`synchronized`, lambdas, array
  initializers, static init blocks.
- **Multi-line conditions**: when an `if`/`catch`/etc. condition wraps to
  multiple lines, the opening brace goes on its own line (Allman) to
  visually separate condition from body.
- **Method parameters** (priority order): single line if it fits; otherwise
  paren-aligned with types/names aligned in columns; otherwise next-line
  double-indented.
- **`throws` clauses** go on their own line, single-indented.
- **Continuation indentation**: +4 per wrap level (cumulating to
  8 spaces of displacement for the typical double-wrap; see the
  full standards doc for the per-level rule).
- **Operators on continuation lines**: break **before** `+`, `&&`, `||`, `?`,
  `:`, `.` (the operator starts the continuation line).
- **Short-circuit `if`**: `if (cond) statement;` on one line is preferred
  (Tier 1) when it fits; otherwise add braces.
- **Javadoc**: reflow prose and `@param`/`@return`/`@throws` to fill lines
  near 80 chars; do not leave 1-3 orphan words on a line.
- **CSOFF/CSON**: only for deliberately aligned multi-line output
  (column-formatted diagnostics, ASCII art, SQL DDL with aligned clauses)
  — never a general escape hatch.

### Verification

Run checkstyle: `mvn -Pcheckstyle validate` (must report `BUILD SUCCESS`
before opening a PR).

### Bulk formatting

`.java-coding-standards/tooling/scripts/format_file.py` is the
single end-user entry point — a thin wrapper that invokes the
tree-sitter-based AST formatter at `format_java.py` in-process.
Accepts one or more file or directory targets (directories are
recursively scanned for `.java` files):

```bash
# Format a single file in place.
python3 .java-coding-standards/tooling/scripts/format_file.py path/to/File.java

# Format every .java file under src/main/java/ in place.
python3 .java-coding-standards/tooling/scripts/format_file.py src/main/java
```

The same script is wired to the VSCode `Format Java file to
Senzing standards` task, the `emeraldwalk.runonsave` extension
(format-on-save), and the Claude Code `PostToolUse` hook — so
every save runs the canonical formatter. Same input → same
output, regardless of caller. The `building/java-formatting-
standards` FAQ summarizes day-to-day usage.

## FAQ MCP Server

This project ships a local FAQ MCP server registered in `.mcp.json` under
the name `sz-sdk-java-grpc-faq`. It serves both:

- **Shared FAQs** from the standards-repo submodule
  (`.java-coding-standards/docs/faqs/`) — coding standards, javadoc reflow
  rules, system-stubs/ResourceLock test pattern, FAQ-authoring conventions.
- **Project-local FAQs** from `.claude/faqs/<category>/<topic>.md` —
  project-specific architecture, conventions, build/release notes,
  troubleshooting.

The server merges both into one BM25-ranked search index. Tool surface:

- `mcp__sz-sdk-java-grpc-faq__get_faq_categories`
- `mcp__sz-sdk-java-grpc-faq__search_faqs(query=...)`
- `mcp__sz-sdk-java-grpc-faq__get_faq(title=...)`

**Use it BEFORE making design assumptions or troubleshooting.** Specifically:

- Before changing build, test, or release configuration (`pom.xml`,
  surefire, checkstyle, jacoco, spotbugs, release process), call
  `search_faqs` for relevant topics.
- Before modifying public APIs, search for any documented invariants or
  rationale.
- When a build, test, or dependency issue surfaces, search the
  `troubleshooting` category first.
- When unsure what is documented, call `get_faq_categories` to enumerate
  what's available.

**After resolving a non-obvious issue**, ask the user whether to capture
the solution as a new FAQ. Project-specific lessons go in
`.claude/faqs/<category>/<topic>.md`. Lessons about the standards
themselves go via PR to the standards repo. Restart the session so the
server re-indexes.

FAQs are pulled on demand, so detail is cheap there. Keep CLAUDE.md lean
and push operational/troubleshooting depth into FAQ files.

## Testing Configuration

Tests use JUnit Jupiter with parallel execution enabled (configured in
`pom.xml` surefire plugin):

- Classes run concurrently.
- Methods within a class run in same thread (default).
- Dynamic parallelism factor.

### System Stubs, ExecutionMode, and ResourceLock

Tests that **stub environment variables** or **capture stdout / stderr**
must follow the project's `system-stubs` + `@Execution(SAME_THREAD)` +
`@ResourceLock` pattern to avoid build-log noise and inter-class capture
races. Before writing such a test, search the FAQ:
`mcp__sz-sdk-java-grpc-faq__search_faqs(query="system stubs")`.

Headline rules:

- Use `system-stubs-jupiter` **programmatically at the method level**
  (`new EnvironmentVariables(...).execute(...)`, `new SystemOut().execute(...)`,
  `new SystemErr().execute(...)`) — never the `@ExtendWith` annotation form.
- Tag the test (or the class) with `@Execution(ExecutionMode.SAME_THREAD)`
  — `System.setOut` / `setErr` are JVM-wide, so concurrent redirects race.
- Add `@ResourceLock(Resources.SYSTEM_OUT)` and/or
  `@ResourceLock(Resources.SYSTEM_ERR)` for cross-class mutual exclusion.
  When both are present, **always declare `SYSTEM_OUT` first, `SYSTEM_ERR`
  second** to avoid deadlock.
- If the production code starts a background thread in its constructor,
  place the `new ...()` call **inside** the `stub.execute(...)` lambda so
  the redirect is active before the thread starts.

Full pattern, examples, and the JVM-warning suppression details are in the
shared `testing/system-stubs-and-output-capture` FAQ.
