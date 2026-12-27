# Awesome Build Caching

A curated list of open source tools, protocols and guides for build caching, remote caching and remote execution.

Most of the time a build spends is spent doing work it has already done: compiling a file that has not changed, rebuilding a library a colleague built an hour ago, or running the same step on every CI runner. A build cache stores the output of each step under a key made from its inputs (the source files, flags, tool versions and environment), so that when the same inputs come back the output can be reused instead of recomputed. A remote cache shares those outputs between machines, and remote execution goes one step further by sending the work itself to a pool of build servers. This list collects the compiler caches, cache and execution servers, build systems, CI integrations and documentation that make this work, across languages and build tools. It is not tied to any one build system.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are projects by the maintainers of this list; see [Disclosure](#disclosure).

## Contents

- [Compiler caches](#compiler-caches)
- [Distributed compilation](#distributed-compilation)
- [Remote cache and execution servers](#remote-cache-and-execution-servers)
- [Protocols and client libraries](#protocols-and-client-libraries)
- [Build systems with built-in caching](#build-systems-with-built-in-caching)
- [Monorepo task runners](#monorepo-task-runners)
- [Change detection](#change-detection)
- [Container image builds](#container-image-builds)
- [Nix binary caches](#nix-binary-caches)
- [CI integrations](#ci-integrations)
- [Guides and documentation](#guides-and-documentation)
- [Related lists](#related-lists)

## Compiler caches

- [ccache](https://github.com/ccache/ccache) - Compiler cache for C, C++ and related languages that skips recompilation when the same compilation has been done before.
- [sccache](https://github.com/mozilla/sccache) - Compiler wrapper in the style of ccache for C, C++, Rust and CUDA that can keep its cache locally or in cloud storage, with an optional distributed compilation mode.

## Distributed compilation

- [distcc](https://github.com/distcc/distcc) - Distributes C, C++ and Objective-C compilation jobs across several machines on a network.
- [icecream](https://github.com/icecc/icecream) - Distributed compiler with a central scheduler that sends compile jobs to the least loaded machines.
- [reclient](https://github.com/bazelbuild/reclient) - Client tools for running build actions through the Remote Execution API, used by the Chromium build.

## Remote cache and execution servers

- [bazel-remote](https://github.com/buchgr/bazel-remote) - HTTP and gRPC remote cache for Bazel and other Remote Execution API clients, backed by local disk and optionally cloud storage.
- [Buildbarn browser](https://github.com/buildbarn/bb-browser) - Web interface for inspecting the action cache and content-addressable storage of a Buildbarn or other Remote Execution API deployment.
- [Buildbarn deployments](https://github.com/buildbarn/bb-deployments) - Example configurations for running Buildbarn with Docker Compose, Kubernetes and other platforms.
- [Buildbarn remote execution](https://github.com/buildbarn/bb-remote-execution) - Scheduler and worker components that run build actions for Remote Execution API clients.
- [Buildbarn storage](https://github.com/buildbarn/bb-storage) - Storage daemon that serves the action cache and content-addressable storage of the Remote Execution API.
- [BuildBuddy](https://github.com/buildbuddy-io/buildbuddy) - Open-core build event viewer, result store, remote cache and remote execution service for Bazel.
- [Buildfarm](https://github.com/buildfarm/buildfarm) - Remote caching and execution service for Bazel and other Remote Execution API clients.
- [BuildGrid](https://gitlab.com/BuildGrid/buildgrid) - Python implementation of a Remote Execution API server with a cache, scheduler and workers.
- [FosterStack Cache](https://github.com/fosterstack/cache) - Self-hosted remote build cache server for Gradle and the Maven Build Cache Extension that stores entries on disk and evicts the least recently used ones at a size cap.
- [Turborepo remote cache](https://github.com/ducktors/turborepo-remote-cache) - Self-hosted implementation of the Turborepo custom remote cache server with several storage back ends.

## Protocols and client libraries

- [Remote APIs SDKs](https://github.com/bazelbuild/remote-apis-sdks) - Go client libraries for talking to Remote Execution API servers.
- [Remote Execution API](https://github.com/bazelbuild/remote-apis) - Open gRPC protocol for caching and executing build actions on remote systems, shared by Bazel, Buck2, Pants and other clients.

## Build systems with built-in caching

- [Bazel](https://github.com/bazelbuild/bazel) - Multi-language build system that caches every action by its inputs and supports remote caching and execution.
- [Buck2](https://github.com/meta/buck2) - Build system from Meta, written in Rust, with remote execution as a first-class mode.
- [BuildXL](https://github.com/microsoft/BuildXL) - Microsoft build engine that caches and distributes build steps for large codebases.
- [Gradle](https://github.com/gradle/gradle) - Build tool for the JVM and other languages with a local and remote build cache for task outputs.
- [Pants](https://github.com/pantsbuild/pants) - Build system for Python, Go, Java, Scala, Shell and Docker with fine-grained caching and Remote Execution API support.
- [Please](https://github.com/thought-machine/please) - Multi-language build system with hermetic builds, a local cache and remote execution support.
- [rninja](https://github.com/neul-labs/rninja) - Drop-in replacement for Ninja, written in Rust, that reads existing build.ninja files and adds a local and remote content-addressed build cache (maintained by the list authors).

## Monorepo task runners

- [moon](https://github.com/moonrepo/moon) - Build system and monorepo task runner, written in Rust, that hashes task inputs and caches outputs.
- [Nx](https://github.com/nrwl/nx) - Monorepo build tool that caches task results locally and remotely and runs only tasks affected by a change.
- [Turborepo](https://github.com/vercel/turborepo) - Task runner for JavaScript and TypeScript monorepos with content-hashed local and remote caching.

## Change detection

- [bazel-diff](https://github.com/Tinder/bazel-diff) - Computes the Bazel targets affected by changes between two Git revisions, so CI builds and tests only those.
- [target-determinator](https://github.com/bazel-contrib/target-determinator) - Determines which Bazel targets were affected between two Git commits.

## Container image builds

- [BuildKit](https://github.com/moby/buildkit) - Container image builder behind docker build, with layer caching and exportable cache back ends such as registries and CI caches.
- [cargo-chef](https://github.com/LukeMathWalker/cargo-chef) - Cargo subcommand that splits Rust dependency builds into their own Docker layer so they are cached between image builds.
- [Dagger](https://github.com/dagger/dagger) - Engine for writing build and CI pipelines as code that caches each operation by its inputs.
- [Docker Buildx](https://github.com/docker/buildx) - Docker CLI plugin for extended builds with BuildKit, including layer cache export and import to registries and local directories for CI reuse.
- [Earthly](https://github.com/earthly/earthly) - Build tool combining Dockerfile and Makefile ideas, with layer caching and a shared remote cache.
- [kaniko (Chainguard)](https://github.com/chainguard-forks/kaniko) - Maintained fork of kaniko, which builds container images inside Kubernetes without a Docker daemon and can cache layers in a registry.

## Nix binary caches

- [Attic](https://github.com/zhaofengli/attic) - Self-hosted, multi-tenant Nix binary cache server backed by S3-compatible storage, with global deduplication.
- [Harmonia](https://github.com/nix-community/harmonia) - Nix binary cache server written in Rust that serves a local Nix store over HTTP.
- [Nix](https://github.com/NixOS/nix) - Package manager and build tool whose content-addressed store lets build outputs be fetched from binary caches instead of rebuilt.

## CI integrations

- [actions/cache](https://github.com/actions/cache) - GitHub Action for caching dependencies and build outputs between workflow runs.
- [ccache-action](https://github.com/hendrikmuhs/ccache-action) - GitHub Action that sets up ccache or sccache and saves its cache between runs.
- [gradle/actions](https://github.com/gradle/actions) - GitHub Actions for Gradle, including setup-gradle, which caches Gradle state between workflow runs.
- [Magic Nix Cache action](https://github.com/DeterminateSystems/magic-nix-cache-action) - GitHub Action that uses the GitHub Actions cache as a Nix binary cache.
- [Rust Cache](https://github.com/Swatinem/rust-cache) - GitHub Action that caches Cargo dependencies and build artifacts for Rust projects.
- [sccache-action](https://github.com/Mozilla-Actions/sccache-action) - GitHub Action that installs sccache and connects it to the GitHub Actions cache.
- [setup-bazel](https://github.com/bazel-contrib/setup-bazel) - GitHub Action that configures Bazel, including its disk, repository and external caches.

## Guides and documentation

- [Bazel remote caching](https://bazel.build/remote/caching) - Bazel's guide to how its remote cache works and how to set one up.
- [Bazel remote execution](https://bazel.build/remote/rbe) - Bazel's overview of remote build execution and its requirements.
- [ccache manual](https://ccache.dev/manual/latest.html) - Reference for ccache's configuration, cache storage and how it decides when a result can be reused.
- [Gradle build cache](https://docs.gradle.org/current/userguide/build_cache.html) - Gradle user guide chapter on making tasks cacheable and using a shared remote cache.
- [Nx caching](https://nx.dev/docs/concepts/how-caching-works) - Explanation of how Nx computes task hashes and replays cached results.
- [Turborepo remote caching](https://turborepo.com/docs/core-concepts/remote-caching) - Turborepo documentation on sharing task caches between machines and CI.
- [Zipline Actions cache](https://zipline.fast/docs/cache) - Documentation of how actions/cache and the setup actions' built-in caches behave on Zipline's GitHub Actions runners, with restore keys, cross-branch scopes and expiry.

## Related lists

- [Awesome Bazel](https://github.com/jin/awesome-bazel) - Curated list of Bazel rules, tooling and resources.
- [Awesome Monorepo](https://github.com/korfuri/awesome-monorepo) - Curated list of monorepo tools, software and architectures.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by Neul Labs, which also maintains this list. They are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
