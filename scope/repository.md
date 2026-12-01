---
title: "Scope"
description: "Scope is a cache for the context a task needs."
---

<a id="scope"></a>

Scope is a cache for the context a task needs\. An agent can resume work with its project’s purpose, decisions and latest relevant records without reading everything again\. Each source owner supplies a snapshot without secrets and keeps access to the original\. Scope’s design selects what the caller may see within the request’s size limit, showing where the information came from, how old it is and what was left out\. The caller still needs its own permission to act\.

Scope is optional\. If you use it, it requires Pale, Weave or both\. Without Pale, it runs over Weave\. With Pale it reranks results as Pale’s genealogy changes \(the history of what work relied on, what changed and what followed\) and records a pointer there to the context it gave the agent\. Weave’s records stay read\-only to Scope\. This repository holds the Rust code and developer documentation\.

## What is here {#what-is-here}

The [development guide](/scope/development) says where each kind of change belongs: the Rust kernel, source adapters, service, command line, contracts and bindings\. It also distinguishes the research paper in `paper/` from the service design\.

The build produces `scope-kernel`, a library that so far holds only its crate comment; the test command compiles the targets and runs no tests yet\. The specification describes the rest: how to accept snapshots, decide what is eligible and retrieve it, and the service, resolver, command line and integration contracts\.

## Building {#building}

[Build the Rust library and check its test targets](/scope/development#building-the-library)\. The development guide gives the commands, test coverage and contribution instructions\.

## Documentation {#documentation}

The [product guide](https://rawthoughts.in/scope/context-for-a-task/) follows context through a task\. The [developer introduction](/scope/overview) leads into the [architecture](/scope/concepts) and [development guide](/scope/development)\.

The [full engineering specification](/scope/engineering) explains the contracts, data model, retrieval, recovery and acceptance cases in detail for implementation and review\.

## Data and secrets {#data-and-secrets}

No operational data, personal data or credentials belong in this repository\. The ignore rules exclude database files, encrypted stores and credential files\. Source credentials stay with the source owners\. Scope's service signer proves the origin of its own bundles and grants no source access\.

## Licence {#licence}

Scope's kernel, design documents and paper use [AGPL\-3\.0\-or\-later](/scope/source/LICENSE)\. Third\-party material keeps its own terms and required notices\.

Commercial use is permitted under the applicable licence\. Alternative terms require a separate written agreement with RawThoughts Enterprises Private Limited, which can grant them only for material it is entitled to relicense; this repository grants none\. See [NOTICE](/scope/assets/NOTICE) for ownership, [CITATION\.cff](/scope/assets/CITATION.cff) for citation and [CONTRIBUTING\.md](/scope/source/CONTRIBUTING-md) for contribution requirements\. Outside contributions remain closed pending review of the [draft agreement](/scope/source/CLA-md) and a way to record acceptance\. Licensing enquiries go to info@rawthoughts\.in, or open a GitHub issue with the label `commercial-license`\.
