# First-Principles Screening of Fluoride-Ion Battery Materials

This repository collects MatterGen structures and screening results for solid-state fluoride-ion electrolytes. The two model branches are [Alex-MP-20](alex-mp-20/README.md) and [MP-F](mp-F/README.md).

[Four relaxed CIFs](structures/final_candidate/)

## Screening workflow

![Screening workflow](figures/screening_workflow.png)

Each directory name includes its structure count. The table distinguishes the archived ALIGNN selections from the subset that also passes the current ORANGE filter.

| Stage | Selection | Alex-MP-20 | MP-F |
|---|---|---:|---:|
| RED | All generated structures | 108,000 | 21,600 |
| SUN | Stable, unique and novel before fluorine selection | 47,911 | 6,158 |
| ORANGE | F-containing SUN structures, MatterSim energy above hull ≤ 0.10 eV/atom | 2,358 | 6,128 |
| YELLOW | Archived ALIGNN band gaps ≥ 3.5 eV | 672 | 1,259 |
| GREEN | Exclude noble gases, radioactive elements, Hg and Tl | 608 | 1,201 |
| BLUE | DFT inputs after oxidation-state screening and O/H exclusion | 284 | 639 |
| DFT | Valid Materials Project-compatible GGA/GGA+U hull results | 235 | 630 |
| DFT | Energy above the MP reference hull ≤ 0.02 eV/atom | 15 | 14 |
| NAVY | HSE06 band gap ≥ 3.5 eV | 15 | 10 |
| Practical and elastic screening | Exclude two MoF6 entries and require a positive-definite elastic tensor | 15 | 8 |
| BVSE | Fluoride migration screen | 2 | 4 |
| Final | After structural deduplication | 2 | 2 |



## Repository layout

| Directory | Contents |
|---|---|
| [alex-mp-20](alex-mp-20/) | Alex-MP-20 screening stages |
| [mp-F](mp-F/) | MP-F screening stages |
| [structures](structures/) | Final relaxed structures and candidate identifiers |
| [figures](figures/) | Screening workflow |

## References


### MatterGen / Alex-MP-20

1. C. Zeni et al., "A generative model for inorganic materials design," *Nature* (2025).  
   [DOI: 10.1038/s41586-025-08628-5](https://doi.org/10.1038/s41586-025-08628-5)

### MatterSim

2. H. Yang et al., "MatterSim: A Deep Learning Atomistic Model Across Elements, Temperatures and Pressures," *arXiv* (2024).  
   [DOI: 10.48550/arXiv.2405.04967](https://doi.org/10.48550/arXiv.2405.04967)

### ALIGNN

3. K. Choudhary and B. DeCost, "Atomistic Line Graph Neural Network for improved materials property predictions," *npj Computational Materials*, **7**, 185 (2021).  
   [DOI: 10.1038/s41524-021-00650-1](https://doi.org/10.1038/s41524-021-00650-1)

### VASP

4. G. Kresse and J. Furthmüller, "Efficient iterative schemes for ab initio total-energy calculations using a plane-wave basis set," *Physical Review B*, **54**, 11169–11186 (1996).  
   [DOI: 10.1103/PhysRevB.54.11169](https://doi.org/10.1103/PhysRevB.54.11169)

5. G. Kresse and J. Furthmüller, "Efficiency of ab-initio total energy calculations for metals and semiconductors using a plane-wave basis set," *Computational Materials Science*, **6**, 15–50 (1996).  
   [DOI: 10.1016/0927-0256(96)00008-0](https://doi.org/10.1016/0927-0256(96)00008-0)

6. G. Kresse and D. Joubert, "From ultrasoft pseudopotentials to the projector augmented-wave method," *Physical Review B*, **59**, 1758–1775 (1999).  
   [DOI: 10.1103/PhysRevB.59.1758](https://doi.org/10.1103/PhysRevB.59.1758)

---

## License

The data and crystal structures provided in this repository are available for academic and research use.

If you use the data, structures, or results from this repository in your research, please cite the corresponding publication.

Citation information will be updated upon publication of the associated work.
