---
title: "Weave"
description: "An agent may be working from an older revision by the time it writes."
---

<a id="weave"></a>

An agent may be working from an older revision by the time it writes\. Weave’s design tells the caller what else it must read and checks what a proposed write would affect\. The application can commit the change on its own, commit it with related changes or ask the owners to approve it\. Weave combines work tracking and relationship management in a headless backend\. Accounts, commitments, evidence, goals and work share one record model, so you can follow a relationship through what people promised, supplied and accepted\. Parent and child work, comments and relationships keep their own histories\. People and agents use their own identities and permissions\. [The same record controls](/weave/interfaces#components-look-the-same-on-every-surface) work across host applications, and Weave’s records stand on their own\. An optional [Pale](https://rawthoughts.in/pale/) integration sets up roles and coordinates agents within and across organisations\. Each organisation’s Weave instance stays separate\. Scope and Gazette also read from Weave's records\.

The [repository README](/weave/repository#build-and-check) records what is built\. These chapters describe the design, rather than an installation recipe for a working service\. Use them to trace a command, design a domain or work out what an integration owns\. For the participants' experience, start with [From a request to accepted work](https://rawthoughts.in/weave/from-request-to-accepted-work/)\.

## Keep submission and acceptance separate {#a-system-that-refuses}

An agent supplies a trace for a customer's failed export\. The person named to review the investigation decides whether it answers the question\. The design has a command for each action\. A comment saying “done” cannot stand in for either one\.

Every interface uses the same commands and checks\. A missing trace causes a refusal\. A newer revision causes a conflict\. A lost response calls for recovery of the original command's outcome\. The developer's responsibility is to preserve those checks when adding a caller or domain\. [Concepts](/weave/concepts) explains the record model and four outcomes\.

## Follow a command through the runtime {#follow-a-command-through-the-runtime}

The design uses one Rust runtime and one transactional database per instance\. PostgreSQL is the first store to exercise, with SQLite another option\. The same engine can run in its own service or as a module inside Pale’s process\. The engine supplies records, relations, definitions and operations\. A domain uses the public SDK to define accounts, work items and Radar records in terms of that shared model\.

1. **Identify the action\.** The interface binds the acting record, operation, subject and expected revisions\. It carries the request to the application without deciding the business rule\.
2. **Check the decision\.** The application checks permission and the installed domain's rules\. It protects every record, relationship and absence used by that decision through commit\.
3. **Commit and confirm\.** The store writes changes, history, commit receipt data and secret\-free outbox in one transaction\. Independent read\-back confirms the named commit before the committing module creates a `CommitReceipt`\.
4. **Deliver later consequences\.** A dispatcher carries committed occurrences to consumers\. Message delivery, outside effects and another party's acceptance each need their own result\.

A chat card can show an accepted investigation while its own update is still pending\. Read the acceptance in Weave and check the card update with the chat provider\. A handler that writes directly to business tables would bypass the application's checks\.

Dependencies point towards the core: shared record meaning in the core, deterministic mechanics in the kernel, use cases in the application and infrastructure implementations behind narrow ports\. Domain logic cannot hide in an adapter or interface handler\. Keeping the decision apart from the database and from outside calls makes it repeatable from known inputs, and lets a database or an interface change without changing what a decision means\. A store port inverts dependencies without promising arbitrary database support\. [Repository instructions](/weave/source/AGENTS-md) govern changes to these layers\.

Universal identities, revisions, relations, commands, history, commit receipts and outbox entries use normalised tables\. Domain fields use validated JSONB and declared indexes\. This takes more explicit modelling than a table and handler per feature, but gives every caller the same rules and recoverable history\.

## Find the contract you need {#find-the-contract-you-need}

| Question | Chapter |
| --- | --- |
| What is a record, who can act, and what can a command return? | [Concepts](/weave/concepts) |
| How does a command protect its decision and recover a lost reply? | [Store and recovery](/weave/store) |
| How do graph questions, history and search remain private and bounded? | [Queries](/weave/queries) |
| Which surface should a caller use, and how do sign\-in and revocation work? | [Interfaces and access](/weave/interfaces) |
| How are providers, recurring work, files and erasure handled? | [Effects, schedules and artifacts](/weave/effects) |
| How does a domain define and evolve its rules? | [Extending Weave](/weave/extending) |
| How do independently owned instances exchange work? | [Instances](/weave/instances) |
| Which crates exist, which are planned, and what rule does each keep? | [The crates](/weave/crates) |

Remote clients never open the store's database or embed another server, and an agent using REST follows the same rules as any caller\. A protocol task does not become a Weave work item by implication, and request cancellation cannot undo an outside effect\. Access checks cover what filtering, ordering, traversal, existence, counts and aggregation reveal as well as the fields returned\. Export and model use retain their purpose limits; the internal query representation stays private\.

## Integrations keep their owners {#integrations-keep-their-owners}

Weave works without chat, agents or [Pale](https://rawthoughts.in/pale/)\. Pale consumes Weave through the same SDK and contracts as any other client, whether Weave runs as its own service or inside Pale's process, and Weave's definitions have one compiler, Weave's own; no integration gets a second one\. Removing an integration must preserve records and uncertain outcomes\. Under the [committed\-occurrence design](/weave/contracts/pale-occurrences), each product records its own part of shared work\. The [Weave publisher](/weave/integrations/pale) sends committed references; Pale's acquisition and command caller belongs in Pale's repository\. There is no supported live connector until its wire format and recovery have been proved\.

The paths to Scope, Counsel and Reckon go through Pale, for the requests Weave's own work makes; Weave itself never calls Scope on either route\. In the other direction, Scope reads Weave, with Pale or without it, through Weave's read port, which Scope's and Weave's builders have still to propose\. That port is not one of the infrastructure contracts in `weave-ports`, and where it lives is part of the proposal\. Without Pale, Scope is how an agent reads Weave\. With Pale, Scope reranks as Pale's genealogy updates arrive, writes into that genealogy a pointer to the context it gave each agent, and never writes Weave's state\. Gazette may acquire [publication facts](/weave/contracts/publication-facts) directly before freezing its build input\. [Buzz](/weave/integrations/buzz) carries conversation, explicit commands and permitted cards\. Event delivery alone grants no permission and proves no consumer action or acceptance\.

## The first complete service {#the-first-complete-service}

The first service is designed to take an account from a steward’s qualification against recorded evidence, through an explicit command that creates the next work item, to acceptance by its reviewer\. The [standalone journey](/weave/source/tests/standalone/README-md) specifies those acceptance checks for Weave on its own, without Pale or Buzz\.

The first version combines a standalone service with a complete [commercial\-work domain](/weave/commercial-work)\. Its first outside\-effect provider is a deterministic local test provider that exposes duplicates, lost responses and failures; live mail and calendar accounts are not prerequisites\.

It includes no browser application, built\-in models or historical\-data migration\. Recovery, backup, restore, schema evolution and decommissioning are still required\. `weave-server` serves one instance; `weave-host` manages lifecycle without business\-data access\. The [acceptance journeys](/weave/acceptance) specify what each implemented capability must prove for an exact release\.

Return to [reviewing the investigation](https://rawthoughts.in/weave/from-request-to-accepted-work/#keep-the-result-and-the-remaining-responsibility-visible) for what these responsibilities mean to the person waiting for a result\.
