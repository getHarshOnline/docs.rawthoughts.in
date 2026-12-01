---
title: "RawFish's layers"
description: "The RawFish rebuild is designed so another product can call the part of a rehearsal it needs."
---

<a id="rawfish&#45;s&#45;layers"></a>

The RawFish rebuild is designed so another product can call the part of a rehearsal it needs\. It gives the swarm simulation, the comparison of interventions and the lanes separate layers, each with one implementation\. This page describes those planned layers\. The [prototype architecture](/rawfish/architecture) explains what this checkout runs, and the [rebuild contract](/rawfish/rebuild-target) covers the cockpit and operations it specifies today\.

## The swarm simulation runs a world {#the-swarm-simulation-runs-a-world}

The swarm takes a prepared world and a seed schedule\. The request names the source material, scenario, cohorts and limits that shape that world\. The run keeps its state, artifacts, findings and the agents' actions\. Generated personas give you hypotheses to investigate\. Findings about a real population need observations of that population\. In the prototype, Creator writes a deterministic completion marker and calls a model separately for its report\.

## The intervention and counterfactual layer compares arms {#the-intervention-and-counterfactual-layer-compares-arms}

Change one declared thing in the same simulated world\. Use the same sequence of random seeds for the baseline and alternatives so the choice of seeds stays fixed\. To try a different draw, change the seed and keep the scenario fixed\. The layer reports the difference between the simulated arms and its spread\. Establishing a causal effect requires its own design and evidence\.

The prototype declares baseline, counterfactual and sensitivity variants, and a counterfactual variant names its base\. Its endpoints compare saved statistical settings; the catalogue keeps counterfactual analysis disabled, and the old counterfactual handlers stay retired\. The rebuild gives the comparison its own operation and contract\.

## The lanes supply a domain's questions {#the-lanes-supply-a-domain-s-questions}

A lane supplies the questions, cohorts, scenario fields, report sections and caveats for one domain, such as a creator announcement, an internal policy or a public policy\. The lanes share the comparison, and comparisons reuse the swarm\. Each mechanism has one home and one set of checks\. Today three lanes register through manifests and adapters, and a fourth needs cockpit changes as well; [Extending RawFish](/rawfish/contributing/lanes) shows how\.

## What a caller supplies and receives {#what-a-caller-supplies-and-receives}

The planned SDK, API, command line and agent protocols would each let a caller ask at the layer its question needs\. The caller supplies a request that names its inputs and its limits: what the evidence is allowed to support, the budget and what happens if an input or provider becomes unavailable\. A change to an existing run names the revision it expects, so an old request cannot overwrite newer work\. In the prototype today, the cockpit supplies an expected hash for saving a settings patch, but the backend accepts patches without it\. The caller receives references to the run, its state, artifacts, findings, evaluations and the record of a cancellation\. A run, an arm, a claim and a finding are each addressable, so a caller can refer to one on its own, for example a planning tool that tries a direction beside another, or a work record that links a rehearsal to the proposal it tested\.

## Components a host renders {#components-a-host-renders}

The rebuild would give hosts the components and their rendering descriptors: a run, a cohort, a claim with its evidence or a comparison of two arms can appear as a card in a chat or another host, with the same fields, staleness and access filtering\. In the rebuild the standalone cockpit would be a composition of those components; today it is one Vue application\.
