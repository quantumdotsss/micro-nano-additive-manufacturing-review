<div align="center">

# Precision Additive Manufacturing

### Micro/nanoscale processes, emerging devices, industrialization, and deep-tech diligence

[![Review](https://img.shields.io/badge/type-narrative%20review-1f6feb)](docs/SCOPE_AND_LIMITATIONS.md)
[![References](https://img.shields.io/badge/references-35-0b8f55)](paper/references.bib)
[![Source](https://img.shields.io/badge/source-LaTeX-008080)](paper/review.tex)
[![Public edition](https://img.shields.io/badge/edition-rights--aware-f59e0b)](RIGHTS_AND_ATTRIBUTION.md)

**[Read the paper (PDF)](micro_nano_additive_manufacturing_review_en.pdf)** · **[Executive summary](docs/EXECUTIVE_SUMMARY.md)** · **[Build from source](#build-the-paper)**

<img src="assets/paper_cover.png" alt="Cover of the precision additive manufacturing review" width="760">

</div>

## The question behind this review

**How do we distinguish an impressive laboratory result from a manufacturable, defensible technology platform?**

This review connects the physics of precision additive manufacturing to the questions that determine whether a process can become an industrial system: **resolution, throughput, material behavior, repeatability, yield, qualification, post-processing, service, and total cost of ownership**.

> **Core thesis:** durable advantage rarely comes from headline printer specifications alone. It emerges from the integration of **proprietary process know-how, application-specific materials, precision hardware, qualification workflows, and domain expertise**.

## At a glance

| | |
|---|---|
| **Deliverable** | English-language review paper with reproducible LaTeX source |
| **Technical scope** | Micro- and nanoscale photopolymerization, printed functional materials, metal additive manufacturing, and AI-enabled design |
| **Application scope** | Soft robotics, MEMS, engineered surfaces, tissue engineering, hydrogel electronics, quantum dots, ceramics, aerospace, and automotive |
| **Analytical lens** | Process physics → application value → industrial readiness → commercialization |
| **Evidence base** | 35 representative academic, policy, and industry references |
| **Positioning** | Narrative review and technology perspective; not a systematic review or investment recommendation |

## Review architecture

~~~mermaid
flowchart LR
    A["Process physics<br/>optics · chemistry · heat · motion"] -->
    B["Manufacturing system<br/>materials · equipment · control · metrology"]
    B --> C["Functional application<br/>geometry creates performance"]
    C --> D["Industrial readiness<br/>yield · repeatability · qualification · TCO"]
    D --> E["Commercial defensibility<br/>know-how · data · service · domain expertise"]
    E -. "inspection and field feedback" .-> B
~~~

The paper deliberately follows this full chain. It treats additive manufacturing not as one printer market, but as an **industrial stack** spanning feedstocks, optical engines, motion systems, process control, metrology, post-processing, engineering software, and application-specific production.

## Technology landscape

| Process family | What it enables | Central engineering trade-off |
|---|---|---|
| **Laser direct writing / two-photon polymerization** | Sub-micrometre and nanoscale free-form structures | Exceptional resolution versus serial throughput and narrow process windows |
| **Projection micro-stereolithography** | Parallel, high-resolution layer exposure | Optical field uniformity, resin response, pixelation, and scale |
| **Continuous liquid interface production** | Faster continuous photopolymerization | Oxygen inhibition, heat and mass transport, resin replenishment, and geometry |
| **Volumetric printing** | Rapid, non-layerwise solidification | Tomographic dose control, material transparency, and reconstruction fidelity |
| **Functional-material printing** | Hydrogels, ceramics, electronics, quantum dots, and responsive lattices | Printability versus retained electrical, optical, biological, or mechanical function |
| **Metal additive manufacturing** | Complex internal channels, part consolidation, and low-volume high-value parts | Defects, anisotropy, residual stress, surface finish, post-processing, and qualification |

## What I contributed

I researched and structured a **cross-disciplinary technology review** that connects:

- **Photochemistry and optical architectures** with achievable feature size, exposure strategy, and throughput.
- **Functional materials and geometry** with soft robotics, sensing, wetting, biofabrication, electronics, and optoelectronics.
- **Metal-AM process physics** with aerospace and automotive deployment constraints.
- **AI-enabled engineering design** with simulation, manufacturability, inspection, and field-performance feedback.
- **Scientific evidence** with practical diligence around repeatability, yield, uptime, qualification, service, and total cost.

My contribution is the **selection, interpretation, and synthesis** of representative public literature and the resulting technical-commercial framework. The paper does not claim original experimental results; quantitative findings remain attributable to the cited researchers.

## Key conclusions

- **Precision AM is systems engineering.** Optics, chemistry, motion, exposure, thermal behavior, metrology, software, and post-processing jointly determine the result.
- **Resolution is never a sufficient product metric.** Throughput, process window, yield, surface quality, material properties, and calibration decide manufacturability.
- **Material chemistry is part of the machine.** Photoinitiator response, inhibition, rheology, particle loading, curing, debinding, and sintering cannot be separated from equipment design.
- **Geometry is valuable when it creates function.** The strongest applications exploit structures that conventional processes cannot economically make.
- **Metal AM wins selectively.** Internal channels, topology optimization, consolidation, and low-volume high-value production can justify it; machining or forging remains superior for many parts.
- **AI needs a verified engineering loop.** The defensible workflow is design → simulation → printing → inspection → field performance, not geometry generation in isolation.
- **The most durable opportunities may be enabling layers.** Specialized feedstocks, optical subsystems, precision stages, printheads, metrology, controls, finishing, and reliability software can carry stronger barriers than commodity printers.

A shorter decision-oriented version is available in the **[executive summary](docs/EXECUTIVE_SUMMARY.md)**.

## Repository contents

| Path | Purpose |
|---|---|
| [micro_nano_additive_manufacturing_review_en.pdf](micro_nano_additive_manufacturing_review_en.pdf) | Compiled public portfolio edition |
| [paper/review.tex](paper/review.tex) | Full LaTeX manuscript |
| [paper/references.bib](paper/references.bib) | Curated bibliography |
| [docs/EXECUTIVE_SUMMARY.md](docs/EXECUTIVE_SUMMARY.md) | Recruiter-friendly technical and strategic summary |
| [docs/SCOPE_AND_LIMITATIONS.md](docs/SCOPE_AND_LIMITATIONS.md) | Evidence boundary, currency, and interpretation notes |
| [RIGHTS_AND_ATTRIBUTION.md](RIGHTS_AND_ATTRIBUTION.md) | Figure provenance and reuse status |
| [CITATION.cff](CITATION.cff) | Citation metadata |

## Build the paper

A TeX distribution with XeLaTeX and BibTeX is required. With latexmk:

~~~bash
cd paper
latexmk review.tex
~~~

Or run the standard tools directly:

~~~bash
cd paper
xelatex review.tex
bibtex review
xelatex review.tex
xelatex review.tex
~~~

The compiled file is written to <code>paper/review.pdf</code>. The public release artifact at the repository root is built from the same source.

## Public-edition note

The original working document used raster figures from cited papers and industry sources for private research. **Those raster files are intentionally excluded from this public repository.** The public PDF retains the corresponding captions and citations and replaces each image with a clear rights notice, allowing readers to locate the original source without redistributing third-party artwork.

See [RIGHTS_AND_ATTRIBUTION.md](RIGHTS_AND_ATTRIBUTION.md) and [SCOPE_AND_LIMITATIONS.md](docs/SCOPE_AND_LIMITATIONS.md) before reusing material.

---

**Author:** Yunbo Wang
