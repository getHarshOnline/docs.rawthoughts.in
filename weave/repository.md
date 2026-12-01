---
title: "Weave"
description: "Agents decide far more often than people, and a record can change between the time an agent reads it and the time it writes."
---

<a id="weave"></a>

Agents decide far more often than people, and a record can change between the time an agent reads it and the time it writes\. Weave is designed to give organisations of people and agents a shared record of work, relationships, decisions and outcomes\. A read identifies what else the caller must read\. Before a write, Weave checks what the change would affect and whether it can go through on its own, must go through with other changes or needs the owners’ approval\. A person can set direction with a short decision and the next agent can pick it up from the records\. [Radar](/weave/signals) proposes a direction or a finding for review\. A finding becomes work when someone takes responsibility for it\.

Weave combines the jobs of a work tracker and a relationship manager in a headless backend\. Tasks, goals, accounts, comments and relationships share one record model, with each change attributed to its actual actor\. The design lets a configured agent on an accepted host and model work from the same records \([acting is a capability](/weave/concepts#acting-is-a-capability-not-a-kind)\)\. A chat room, terminal, web page or agent conversation can [render the same record controls](/weave/interfaces#components-look-the-same-on-every-surface) under the same checks\. Weave is designed to run independently\. With Pale coordinating roles and agents, people and agents can work within one organisation and across several\. Weave still owns the records and keeps each organisation’s instance separate\.

Weave is a RawThoughts project of RawThoughts Enterprises Private Limited \(RTEPL\)\.

The repository holds six crates: core, authoring, ports, application, the PostgreSQL adapter and the repository\-quality checks\. It also holds the dependency manifest, shared repository checks and licences\. The first working path needs a service, record operations and a PostgreSQL store that can save and recover a change\.

## Read the design {#read-the-design}

The design uses a standalone Rust engine and one relational store per instance\. PostgreSQL is the first store to exercise, with SQLite another option\. The kernel answers graph queries over that relational store unless an engineering need calls for a graph database\. Pale can reach Weave as a service or run it as a module in its own process\. Both routes use the same commands and checks, and Pale has not yet chosen between them\. If selected, Twenty connects as a client\. Weave keeps its own runtime and store, and its decisions cannot read values people can edit in Twenty\.

Start with the [developer guide](/weave/overview)\. It explains records and commands, storage and recovery, queries, access, provider effects, domains and independent instances\. The [commercial\-work domain](/weave/commercial-work) supplies the first relationship and work model\. [Acceptance journeys](/weave/acceptance) preserve the positive, failure, concurrency and recovery cases each feature must eventually pass\.

The first proof is a complete standalone journey through public interfaces and a deterministic local provider, with no live mail or calendar requirement\. There is no first\-version browser application, built\-in model or historical\-data import\. Backup, restore, schema evolution and decommissioning remain required\.

## Find the implementation home {#find-the-implementation-home}

- [Core](/weave/source/crates/weave-core/src/lib-rs), [ports](/weave/source/crates/weave-ports/src/lib-rs) and [application](/weave/source/crates/weave-application/src/lib-rs) explain what belongs in each layer, and [authoring](/weave/source/crates/weave-authoring/src/lib-rs) builds domain definitions as inert data that reaches only core\.
- [The crates](/weave/crates) names every planned crate, with what it builds on and the rule it keeps: the kernel, the Rust facade, the other adapters, the REST, GraphQL, CLI, MCP, ACP and A2A interfaces, the instance server and lifecycle host, the integrations and the tools\. Each arrives with its first real operation and test\.
- `adapters/postgres` holds the PostgreSQL store the first vertical will prove\. The SQLite store adapter is still to be added\.
- [Pale](/weave/integrations/pale) and [Buzz](/weave/integrations/buzz) describe their integrations\. No mail, calendar or model provider is selected\.
- [Contracts](/weave/contracts) and [tests](/weave/acceptance), which also lists the performance cases, keep emitted shapes, behavioural proof and measurement separate\.

The intended package names are `weave-*` Rust components, `@rtepl/weave` for JavaScript/TypeScript, an RTEPL\-namespaced Python distribution imported as `weave`, and a Go module under RTEPL's getHarshOnline organisation\. No package is published yet, and a name listed here may already be taken on its registry\.

## Build and check {#build-and-check}

Use Rust 1\.94 or later\. From this repository:

```sh
cargo build --workspace --locked
cargo test --workspace --locked
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --locked -- -D warnings
RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps --locked
```

This builds the layered crates and runs the architecture test, which is all there is to run today\. The entry point, working API, SDKs, integrations, database schema, migrations and released contracts are the work in front, so nothing here deploys yet\.

The architecture test uses the `rtepl-repository` Git dependency from [rtepl\-common](https://github.com/getHarshOnline/rtepl-common), pinned to an exact commit; Weave keeps its own small graph policy in [the test](/weave/source/tests/architecture/main-rs)\. Cargo fetches that commit on the first build\. Do not replace the pin with a sibling path dependency or commit a machine\-specific mapping\.

The suite checks the exact local graph, outside production dependencies and Rust source rules\. Core and authoring may not reach ambient filesystem, network, environment, clock, randomness or async\-runtime operations\. The application may not expose ports or adapters, and protected result types cannot acquire implicit construction traits\. Negative fixtures exercise those refusals\. Source inspection runs before macro expansion and does not prove the behaviour of allowed dependencies; generated code and exposed APIs still need review\.

Rustdoc is generated under `target/doc/` and stays out of Git\. The test\-suite READMEs describe future behaviour, while the architecture suite checks the crate layout and dependency rules\. [AGENTS\.md](/weave/source/AGENTS-md) supplies working conventions\.

## Licence {#licence}

The engine, application, adapters, interfaces, integrations, first\-party domains, Rust SDK and tools use [AGPL\-3\.0\-or\-later](/weave/source/LICENSE)\. Emitted contracts and generated types in `contracts/generated`, and genuinely thin JavaScript/TypeScript, Python and Go bindings in their own source homes, use Apache\-2\.0\. Commercial use is permitted under the applicable licence\. Alternative terms require a separate written agreement with RawThoughts Enterprises Private Limited; this repository grants none\. See [NOTICE](/weave/source/NOTICE) for ownership, [CITATION\.cff](/weave/assets/CITATION.cff) for citation and [CONTRIBUTING\.md](/weave/source/CONTRIBUTING-md) for contribution requirements\. Outside contributions remain closed pending review of the [draft agreement](/weave/source/CLA-md) and a way to record acceptance\. Third\-party material keeps its own terms and required notices\.

A binding implementing compiler, permission, graph, runtime, reconciliation or effect logic is not thin and falls under the AGPL\.

The test is that a thin binding computes no Weave fact\. Everything it shows its caller is a field the server returned, a fact about the client's own input and output \(these bytes were sent, no reply arrived\) or a fixed instruction the published contract declares, so two conforming clients given the same server bytes and the same input and output history show the same outcome and next step\. Saving a request and its key before sending, reporting a lost reply as the client's own value, calling the lookup by identity and following the server's recovery instruction are thin\. Computing the replay digest, deciding from record fields that a command committed, treating a missing lookup as safe to resend, choosing per route whether a resend is allowed, working out which commands to offer, or embedding the engine are not\.

An adopter's own systems, private configuration and data remain theirs\. Alternative terms require a separate agreement with RawThoughts Enterprises Private Limited\. [NOTICE](/weave/source/NOTICE) records the scope and shared\-check origin\.
