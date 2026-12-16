# ucdk

Pre-release, not usable. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Scope

ucdk is cloud infrastructure: the declarative plan, apply and destroy of cloud resources. The
deployment engine that will plan, apply and destroy is not built yet; there are no cloud resources,
no planner and no providers in the tree today. What the tree holds for it is the framework that
engine will sit on, in the crates kept for cloud infrastructure below.

Release machines (build, test and publish) are not part of ucdk's scope. They moved to the build
rules and a separate runner. The release crates are still in the tree, unchanged, until a later
change removes them; their design documents, `docs/release*.md`, are kept as history until then.
Two kept crates still lean on them, and that removal takes them off: `ucdk-api` depends on
`ucdk-release-proto` for `exit_class`, which classifies a release run's verdict, and `ucdk-ledger`'s
tests use release records.

## Layout

Kept for cloud infrastructure:

- `crates/ucdk-core`: the values the other crates share: record paths and keys, hashes, dependency order and the ledger's clock.
- `crates/ucdk-ledger`: the ledger: one document with compare-and-swap writes, a lease and a fence, in memory or in a file.
- `crates/ucdk-api`: the `ucdk.api.v1` messages and the one function that shows a ledger.
- `crates/ucdk-capi`: the C ABI, a shared library of five functions.
- `crates/ucdk-codegen`: the generator of the Python and TypeScript SDK sources.
- `crates/ucdk-cli`: the `ucdk` command line: `ucdk ledger show`.
- `sdk/python`, `sdk/typescript`: the SDKs.
- `xtask`: the repository checks, run as `cargo xtask <verb>`.

The release crates, out of scope and to be removed:

- `crates/ucdk-release-proto`: the `ucdk.release.v1` messages: a release machine, what a build produces, and what a run reports.
- `crates/ucdk-release`: the release model: reading a machine against its rules, the text rules of its flags and environment, and the selection of what a run does.
- `crates/ucdk-release-seams`: the seams of a release (build system, process runner, output files, artifact store, publisher, grant source, source) with the classified error, the pause and the heartbeat.
- `crates/ucdk-release-fake`: working in-memory implementations of those seams, with fault injection and call logs.
- `crates/ucdk-release-engine`: the release engine: Test actions and validations, run through those seams under the run's lease, which progress keeps alive.
- `crates/ucdk-release-build`: the real build side of a release: a process runner over child processes, a reader of the local files a build wrote, and the Buck2 and Bazel build systems over them.
- `crates/ucdk-release-mopm`: the mopm registry channel of a release: its configuration, transport, mapping and answer classification, the grants and their exchange, and stage, abort and the reads against a transport.
