# Witnessability Model

What can a record establish about an action taken by an AI agent or a software system? A customer approves an order, an agent sends the request, and a shop accepts it. Each step supports a different claim. A signed approval can help establish what was authorized. To establish which order the shop accepted, a reviewer needs evidence tied to that order at the shop.

The Witnessability Model helps reviewers identify the claim, the party that could witness it, and the evidence that connects the two. Its scope is technical evidence about software execution. A legal reviewer can use these distinctions when assessing the facts of a dispute.

**Read the paper** · [Witnessability Model 1.1 (PDF, 25 pages)](https://github.com/Witnessability/witnessability-model/releases/download/wm-v1.1.0/WM-1.1.pdf) · [Version DOI](https://doi.org/10.5281/zenodo.21970802) · [SSRN](https://ssrn.com/abstract=6994720)

## Where to start

| If you want to understand… | Read in the paper |
| --- | --- |
| How approvals, tool calls and completed actions leave different records | §2, *Motivating Examples*, pp. 4–5 |
| What an agent’s log can establish when it reports a successful tool call | §9, *Canonical Classification Examples*, pp. 15–16 |
| How to assess a disputed claim, including when the reviewer lacks access to evidence | §11, *Acceptance and Appraisal Semantics*, p. 17 |

Version 1.1 uses four content levels to describe what a record captures about an action. They range from observation (WL0) through intent (WL1) and invocation (WL2) to execution (WL3). Under the **Boundary Ceiling** (Axiom BC), the strongest claim a witness can support depends on the boundary it controlled for that action. A witness may rely on a boundary controlled by another party when evidence identifies that boundary and links it to the particular action.

Independent verifiability can qualify a claim at any captured level. Provenance linkage can qualify an execution claim at WL3. Both qualifiers preserve the level of the underlying claim. For example, a third party can verify a signed record of a tool call while the tool’s execution remains an open question. See §§5.7 and 6.1 and the [errata to 1.0, corrected in 1.1](https://github.com/Witnessability/witnessability-model/blob/main/releases/1.1/WM-1.1-ERRATA-SCHEME-B-FINAL.md).

## Cite version 1.1

Mikhail A. Sergeev and Vladimir Ikher (2026). *Toward a Witnessability Model for AI and Software Execution Systems: A Boundary-Based Framework for Classifying Execution Evidence*. Version 1.1. Zenodo. [10.5281/zenodo.21970802](https://doi.org/10.5281/zenodo.21970802)

ORCID profiles · [Mikhail A. Sergeev, ORCID 0009-0001-6443-855X](https://orcid.org/0009-0001-6443-855X) · [Vladimir Ikher, ORCID 0009-0000-0084-704X](https://orcid.org/0009-0000-0084-704X)

Use the version DOI above when citing the paper you read. The [concept DOI](https://doi.org/10.5281/zenodo.21824435) identifies the work across versions.

## Release and feedback

The title page reads “Draft, July 2026”. This is the PDF released on 16 August 2026 under the tag `wm-v1.1.0`. The release record identifies the published file by its SHA-256. [GitHub release](https://github.com/Witnessability/witnessability-model/releases/tag/wm-v1.1.0) · [Release record and checksums](https://github.com/Witnessability/witnessability-model/blob/main/releases/1.1/README.md) · [Changes from 1.0](https://github.com/Witnessability/witnessability-model/blob/main/paper/CHANGELOG-WM-1.0-to-1.1.md) · [Version 1.0 record](https://github.com/Witnessability/witnessability-model/blob/main/releases/1.0/RELEASE-RECORD.md)

Questions, counterexamples and corrections are welcome in [GitHub Issues](https://github.com/Witnessability/witnessability-model/issues). For a counterexample, name the section, the specific action and claim, and the record a reviewer could examine.

## Verify or reproduce the release

From the repository root, run `make verify` to compare the tracked 1.0 and 1.1 PDFs and the 1.1 errata with their recorded checksums. This check works offline with Bash, Make and either `shasum` or `sha256sum`.

To rebuild version 1.1, use a checkout with Make, Bash, Python 3, `shasum`, `cmp` and a running Docker engine. The first build needs network access to obtain the toolchain if it is absent locally.

```sh
make reproduce-release
```

This command rebuilds the paper using the recorded release timestamp, checks its SHA-256 and compares the rebuilt PDF byte for byte with the published copy in the repository. For work on the current source, `make paper` writes to `build/`. A plain `make all` runs the `verify`, `semantic`, `refs`, `paper` and `qa` targets. [Makefile](https://github.com/Witnessability/witnessability-model/blob/main/Makefile) · [Reproduction details](https://github.com/Witnessability/witnessability-model/blob/main/tooling/REPRODUCIBILITY.md)

## Repository and related work

This repository maintains the [paper source](https://github.com/Witnessability/witnessability-model/tree/main/paper), the reproducible build and the [release history](https://github.com/Witnessability/witnessability-model/tree/main/releases). Source files, local build output, released files and external publication records have separate identities. Published files stay fixed. The [public release state](https://github.com/Witnessability/witnessability-model/blob/main/publication/RELEASE-STATE-PUBLIC.json) records the publication status and artifact identity.

- [Witnessability Conceptual Core](https://github.com/Witnessability/witnessability-core) defines the broader framework. Section 14 of the paper explains how the model applies it to software execution.
- [Witnessability Research](https://github.com/Witnessability/witnessability-research) gives a worked example of two histories with identical starting and ending values but different writes between them.
- The [WEXP organization](https://github.com/WEXP-dev) maintains separate specifications for [Appraisal Core](https://github.com/WEXP-dev/wexp-appraisal-core-spec) and [Coverage](https://github.com/WEXP-dev/wexp-coverage-spec).

The paper and publication materials are licensed under CC BY 4.0. The software and build tooling are licensed under Apache-2.0. [Licensing and attribution by path](https://github.com/Witnessability/witnessability-model/blob/main/LICENSES/NOTICE.md)
