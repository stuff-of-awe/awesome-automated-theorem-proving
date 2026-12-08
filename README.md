<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
# Awesome Automated theorem proving

Tools for automated first-order, higher-order and equational theorem proving. Strategy search, proof production and independently checked consequences are different layers.

**Status:** starter collection, 2026-11-15. Curator: unassigned. These are independently written short annotations of external resources; no benchmark, integration, solver invocation or checker execution has been performed for this starter.

## Learn and get started

- [E theorem prover](https://github.com/eprover/eprover) — Superposition-based automated reasoning; examine the SZS status and derivation format.
- [Vampire](https://github.com/vprover/vampire) — Automated reasoning across first-order and other supported fragments; note version-specific modes.
- [SPASS](https://www.spass-prover.org/) — Classic first-order reasoning engine; inspect current release and documentation status.

## References and implementations

- [LEO-III](https://github.com/leoprover/LEO-III) — Higher-order automation and proof exchange; trace source theory assumptions.
- [Zipperposition](https://github.com/sneeuwballen/zipperposition) — Experimental/academic superposition prover; check maintained state before relying on it.
- [TPTP problem library](https://tptp.org/) — Shared problem and format vocabulary for repeatable comparisons.

## Proof search, rewriting and ontology reasoning

Resource review, 8 December 2026.

- [Satallax](https://www.ps.uni-saarland.de/~cebrown/satallax/) — Read the author's description of tableau search for simple type theory before choosing a higher-order TPTP problem.
- [Lash](https://project-smart.uibk.ac.at/docs/22/cbck-ijcar22.pdf) — The system paper describes its Satallax lineage and how term sharing changes the implementation of higher-order search.
- [agsyHOL](https://tptp.org/CASC/J7/SystemDescriptions.html) — Use the CASC system description to identify the higher-order calculus and competition version before comparing results.
- [iProver](https://gitlab.com/korovin/iprover) — Start with the implementation and examples for instantiation-based first-order reasoning. Record the problem and options in comparisons.
- [Princess](https://github.com/uuverifiers/princess) — Explore a first-order arithmetic problem and check when the tool can produce an interpolant.
- [Twee](https://codeberg.org/nick8325/twee) — Try an equational theorem and inspect the rewrite rules used to establish it.
- [MetiTarski](https://www.cl.cam.ac.uk/~lp15/papers/Arith/) — Read the authors' work on proving inequalities involving transcendental functions by combining reasoning about bounds with real arithmetic.
- [MleanCoP](https://jens-otten.de/provers.html) — Select the modal connection prover from the author's directory and record the modal logic of the input.
- [ileanCoP](https://jens-otten.de/provers.html) — Use the intuitionistic connection prover for a problem whose proof depends on constructive consequence.
- [nanoCoP](https://jens-otten.de/provers.html) — Find the non-clausal connection prover and compare its input representation with the clausal family.
- [MetTeL2](https://pure.manchester.ac.uk/ws/portalfiles/portal/34139316/FULL_TEXT.PDF) — Inspect how a tableau calculus becomes a generated prover and which rule conditions the calculus assumes.
- [Prover9](https://www.cs.unm.edu/~mccune/prover9/) — Follow the first-order proof examples alongside Mace4's finite-model examples. Record which tool produced the result.
- [CSI](https://cl-informatik.uibk.ac.at/software/csi/) — Inspect confluence problems for term rewriting and distinguish a reported result from an independently checked certificate.
- [ELK](https://github.com/liveontologies/elk-reasoner) — Classify an OWL EL ontology and check the supported language profile before interpreting inferred subsumptions.
- [Konclude](https://github.com/konclude/Konclude) — Inspect OWL reasoning tasks such as classification and consistency checking and record the ontology and supported semantics.

## Benchmark, examples and community paths

- [CASC competition](https://www.tptp.org/CASC/) — Results and categories provide comparative context, not universal correctness guarantees.
- [E's curated companion](https://github.com/stuff-of-awe/awesome-eprover) — Focused introductory route for E and TPTP.

## First exercise — not executed here

Choose one small TPTP problem and compare the exact conjecture, input limits, SZS status and available derivation across E and Vampire. No such run has been conducted in this collection.

## Evidence and interoperability

Keep first-order, higher-order, paramodulation, induction and model finding distinct. A prover's 'Theorem' output alone is not a machine-checked certificate.

Capture provenance (source commit, tool and checker versions, flags, inputs, assumptions, certificate formats, output status, elapsed time, licence) before using an entry in a research/assurance claim.

## Upstream survey, curation and contribution

A preliminary survey on 2026-11-15 compared broader resources such as [awesome-formal-verification](https://github.com/hohieuai/awesome-formal-verification), [formal-verification-resources](https://github.com/astrio-labs/formal-verification-resources), plus canonical projects above. This is not an exhaustive survey and no external descriptions were imported. The focused value here is evidence-aware navigation and links from the [ECHIDNA coverage ledger](https://github.com/stuff-of-awe/.github/blob/main/docs/collections/CATALOGUE.adoc). Inclusion is not an endorsement, and upstream materials retain their respective licences.

Contribute fixes and additional learning material through an [issue](https://github.com/stuff-of-awe/awesome-automated-theorem-proving/issues) or [PR](https://github.com/stuff-of-awe/awesome-automated-theorem-proving/pulls); see [maintenance policy](https://github.com/stuff-of-awe/.github/blob/main/docs/collections/MAINTENANCE.adoc). Original annotations are CC-BY-SA-4.0. Collectors and maintainers are invited; quarterly review is a goal, not evidence of actual review.
