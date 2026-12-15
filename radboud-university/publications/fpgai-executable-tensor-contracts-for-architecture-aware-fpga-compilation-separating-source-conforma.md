---
title: |
  FPGAI: Executable Tensor Contracts for Architecture-Aware FPGA Compilation, Separating Source Conformance from Hardware Realization
authors:
  - "Umut Can Altin"
  - "Marcel van Gerven"
year: 2026
journal: "arXiv"
arxiv_id: "2612.13340v1"
url: "https://arxiv.org/abs/2612.13340v1"
lab: "radboud-university"
faculty:
  - "Marcel van Gerven"
tags:
  - "publication"
  - "radboud-university"
abstract: |
  Mapping neural networks to field-programmable gate arrays (FPGAs) changes not only where computations execute, but also when intermediate values become available and how long they must be stored. This matters most when a tensor is shared by operators with different hardware mappings. We present FPGAI, an architecture-aware compiler that attaches executable contracts for tensor production, consumer access, and source memory lifetime to each operator's spatial and temporal mapping. Architectural choices are refined into generated C++ with observable memory operations, while the functional operator graph is preserved. We evaluate the contracts with an independent finite event interpreter, exact storage allocation references, and faults injected into generated programs. The source checks detected all 216 injected memory and arithmetic faults, and contract-preserving reuse reduced scratch allocation by a median of 50\\% across 54 executed fanout configurations. High-level synthesis reveals a less direct relation: 47 of 57 eligible one-factor memory contrasts left the estimated block memory unchanged, and in two timing-eligible network pairs, independently selected operator mappings increased estimated worst-case cycles by factors of 1.46 and 2.30. A policy-independent interface certifies architecture edits conservatively, but certifying complete candidate catalogs cost more than demand-driven caching. These results separate architecture intent, source conformance, and hardware realization.
fulltext_available: false
fulltext_source: "none"
created: "2026-12-15T06:20:04.381459"
---

# FPGAI: Executable Tensor Contracts for Architecture-Aware FPGA Compilation, Separating Source Conformance from Hardware Realization

## Abstract

Mapping neural networks to field-programmable gate arrays (FPGAs) changes not only where computations execute, but also when intermediate values become available and how long they must be stored. This matters most when a tensor is shared by operators with different hardware mappings. We present FPGAI, an architecture-aware compiler that attaches executable contracts for tensor production, consumer access, and source memory lifetime to each operator's spatial and temporal mapping. Architectural choices are refined into generated C++ with observable memory operations, while the functional operator graph is preserved. We evaluate the contracts with an independent finite event interpreter, exact storage allocation references, and faults injected into generated programs. The source checks detected all 216 injected memory and arithmetic faults, and contract-preserving reuse reduced scratch allocation by a median of 50\% across 54 executed fanout configurations. High-level synthesis reveals a less direct relation: 47 of 57 eligible one-factor memory contrasts left the estimated block memory unchanged, and in two timing-eligible network pairs, independently selected operator mappings increased estimated worst-case cycles by factors of 1.46 and 2.30. A policy-independent interface certifies architecture edits conservatively, but certifying complete candidate catalogs cost more than demand-driven caching. These results separate architecture intent, source conformance, and hardware realization.

## Links

- arXiv: [arXiv:2612.13340v1](https://arxiv.org/abs/2612.13340v1)
- URL: [Link](https://arxiv.org/abs/2612.13340v1)

## Faculty

- [[radboud-university/faculty#marcel-van-gerven|Marcel van Gerven]]
