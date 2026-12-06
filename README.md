# KFE-006: Direct Energy Conversion for a D–3He Tandem-Mirror Burner: Recovering Charged-Particle Power Directly Without a Thermal Cycle

- **Paper:** [10.5281/zenodo.24546749](https://doi.org/10.5281/zenodo.24546749)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> The flagship physics case for direct energy conversion of a low-neutron D-3He tandem-mirror burner. Because 94.56% of the 4298.5 MW fusion power leaves as charged particles (neutron fraction 5.44%), the exhaust can be recovered electrostatically as electricity without a thermal cycle on the direct channel. Writing the physics out, the axial loss at reactor temperature is dominated by a directed electron stream (55.5% against 44.5% ion), inverting the birth-spectrum picture; the converter efficiency is resolved into a ladder (0.49 conservative anchor, 0.70 design, 0.85 ceiling) and placed in the recirculating balance, where the burner closes at engineering gain 1.318 and net +850.0 MWe and direct energy conversion is a bounded upside lever, not the closure mechanism. Public baseline only: no financial, supply-chain, or intellectual-property content.

## What is in this repository

| Path | Contents |
|---|---|
| [`direct-energy-conversion-for-a-d-3he-tandem-mirror-burner.pdf`](direct-energy-conversion-for-a-d-3he-tandem-mirror-burner.pdf) | The paper, print-clean PDF |
| [`direct-energy-conversion-for-a-d-3he-tandem-mirror-burner.html`](direct-energy-conversion-for-a-d-3he-tandem-mirror-burner.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-006%20%E2%80%94%20direct-energy-conversion/direct-energy-conversion-for-a-d-3he-tandem-mirror-burner.html)) |
| [`KFE-006_package/`](KFE-006_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-006_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-006_LICENSE-DATA`](KFE-006_package/KFE-006_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-006_package
sh KFE-006_verify.sh       # check every file against its SHA-256 checksum
sh KFE-006_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-006_REPRODUCE.md`](KFE-006_package/KFE-006_REPRODUCE.md).
Provenance and validation: [`KFE-006_PROVENANCE.md`](KFE-006_package/KFE-006_PROVENANCE.md).
Field definitions: [`KFE-006_DATA_DICTIONARY.md`](KFE-006_package/KFE-006_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *Direct Energy Conversion for a D–3He Tandem-Mirror Burner: Recovering Charged-Particle Power Directly Without a Thermal Cycle*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24546749

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
