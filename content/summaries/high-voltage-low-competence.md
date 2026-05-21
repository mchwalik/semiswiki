---
title: High Voltage, Low Competence
created: 2026-05-21
updated: 2026-05-21
type: summary
tags: [ai-infrastructure, semiconductors, power, data-centers, supply-chain, thesis]
sources: [raw/articles/high-voltage-low-competence.md]
confidence: medium
contested: true
contradictions: []
---

## Summary
This article is a deep, opinionated walkthrough of high-voltage power semiconductors for AI data centers and grid infrastructure. Its core claim is that the EV downturn and Chinese oversupply obscured a coming shift toward quality-based pricing in SiC and GaN, because data-center sidecars, grid conversion, and solid-state-transformer architectures care more about efficiency, footprint, and protection than about the lowest-cost device.

## What it adds to the wiki
- Sharpens [[ai-power-supply-chain-inheritance]] by arguing that AI power demand is not just inheriting EV capacity, but may also restore pricing power to the best wide-bandgap vendors.
- Adds a much more explicit competitive map across vendors such as [[infineon]], [[navitas]], [[texas-instruments]], [[stmicroelectronics]], [[onsemi]], and [[wolfspeed]].
- Complements the earlier semis memo by giving a better conceptual bridge from device winners to downstream VRM names like [[monolithic-power-systems]], [[vicor]], [[renesas]] and grid-edge incumbents like [[eaton]], [[abb]], [[schneider-electric]], and [[ge-vernova]].
- Strengthens the solid-state-transformer branch of the thesis by arguing that very-high-voltage SiC devices could simplify grid-facing conversion.

## Key takeaways
- The article rejects a winner-take-all “SiC vs GaN” framing: GaN is better for higher switching frequencies, while SiC is better for higher voltage and power density.
- For 650V GaN, the author ranks [[texas-instruments]] and [[navitas]] highest because integrated driver and protection circuitry simplify real-world implementation.
- For 650V and 1200V SiC, the piece is strongest on [[infineon]], with [[stmicroelectronics]] close in some classes and [[wolfspeed]] plus [[onsemi]] still relevant contenders.
- [[wolfspeed]] gets a separate bullish call around a 10kV device that could matter for solid-state transformers and grid infrastructure, albeit with severe thermal-management demands.
- The article also emphasizes that multi-sourcing remains common, but in efficiency- and footprint-constrained data-center designs, lower-quality second sources may not actually be acceptable.

## Related pages
- [[ai-power-supply-chain-inheritance]]
- [[rating-ai-supply-chain-bottlenecks]]
- [[infineon]]
- [[navitas]]
- [[texas-instruments]]
- [[wolfspeed]]
