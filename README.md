# JADE: Translucency Needs a Medium – Editable Subsurface Scattering on Radiant Foam

## Guillermo Figueroa-Araneda¹\*, Héctor Andrade-Loarca²,³\*, Shrisudhan Govindarajan⁴, Manny Ko⁵, Andrea Tagliasacchi⁴,⁶, Daniel Cremers²,³

¹ Centro Nacional de Inteligencia Artificial (CENIA) · ² Technical University of Munich · ³ Munich Center for Machine Learning · ⁴ Simon Fraser University · ⁵ Independent Researcher · ⁶ University of Toronto

\* Equal contribution

<div align="center">

[![Project Page](https://img.shields.io/badge/Project-Page-blue?style=for-the-badge&logo=githubpages&logoColor=white)](https://hectorandrade.xyz/jade/)
[![arXiv](https://img.shields.io/badge/arXiv-Paper-b31b1b?style=for-the-badge&logo=arxiv&logoColor=white)](https://arxiv.org/html/2611.39801v1)

</div>

This repository contains the official implementation of **JADE: Translucency Needs a Medium – Editable Subsurface Scattering on Radiant Foam**. JADE reconstructs a reflecting surface enclosing an editable scattering medium from multi-view, multi-light images, and simulates light transport inside the same Radiant Foam that renders it. The code has not been released yet; this README will be updated with setup, training and evaluation instructions once it lands.

![JADE teaser](assets/teaser.png)

*JADE reconstructs a translucent object as a single radiant foam (left; a quarter of the head is cut away, beside a back-lit render). A signed distance field splits its cells into a closed surface, which reflects light, and an interior medium, in which we simulate how light scatters and diffuses instead of learning it for each light. Because the medium is described by a few optical constants, the reconstruction can be relit and edited without retraining (right, physics only): a held-out back light (GT inset), a more translucent medium, a light placed inside, and new materials, with refraction added at render time for glass. We name our method after jade, a stone that glows because light scatters beneath its surface, the material the dragon is made of.*

## Abstract

Editing a captured object's translucency requires modeling how light travels inside it. Relightable Gaussian splatting methods learn subsurface appearance without recovering a light- and view-independent interior. We propose JADE, which reconstructs a reflecting surface enclosing an editable scattering medium from multi-view, multi-light images. We simulate light transport in the volumetric representation that renders it, a Radiant Foam. Optical constants independent of light and view let us edit translucency without retraining. After fixing the physical model, a learned correction captures unexplained appearance. Under unseen lights, JADE relights real captures as accurately as state-of-the-art Gaussian methods, and unlike them, its medium is editable: edits of the recovered extinction follow reference renders, while scaling the scattering parameters of a Gaussian baseline does not.

## Getting started

Code coming soon.

## BibTeX

```bibtex
@article{figueroaaraneda2026jade,
  title         = {{JADE}: Translucency Needs a Medium -- Editable Subsurface Scattering on Radiant Foam},
  author        = {Figueroa-Araneda, Guillermo and Andrade-Loarca, H{\'e}ctor and Govindarajan, Shrisudhan and Ko, Manny and Tagliasacchi, Andrea and Cremers, Daniel},
  journal       = {arXiv preprint arXiv:2611.39801},
  year          = {2026},
  eprint        = {2611.39801},
  archivePrefix = {arXiv},
  primaryClass  = {cs.GR}
}
```
