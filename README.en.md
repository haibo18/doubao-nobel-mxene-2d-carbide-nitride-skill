# MXenes: two-dimensional early-transition-metal carbides/nitrides — selective etching of MAX phases, surface-termination chemistry and compositional tuning

- Date: 2026-12-04 23:08 (Asia/Shanghai)
- Field: Chemistry (materials chemistry / 2D inorganic chemistry)
- Status: Open — formal statement, NOT proved

## Background

MXenes are a family of two-dimensional early-transition-metal carbides, carbonitrides and nitrides. Their precursors, MAX phases, are layered hexagonal solids with the general formula M(n+1)AX(n): M is an early transition metal, A is a main-group element (such as aluminum or silicon), and X is carbon or nitrogen. M(n+1)X(n) layers alternate with A-element layers, held together by a combination of metallic, ionic and covalent bonds.

In August 2010, doctoral student Michael Naguib, working with advisors Yury Gogotsi and Michel W. Barsoum at Drexel University in the United States, tried to use a MAX phase as a lithium-ion battery electrode. When the material would not take up lithium ions, he instead etched away the intermediate A layer with acid, unexpectedly yielding few-layer, graphene-like two-dimensional Ti3C2 nanosheets. The result was published in 2011: Naguib, Kurtoglu, Presser, Lu, Niu, Heon, Hultman, Gogotsi, Barsoum, "Two-Dimensional Nanocrystals Produced by Exfoliation of Ti3AlC2", Advanced Materials 2011, 23(37): 4248–4253, DOI 10.1002/adma.201102306. Because the A layer was removed from MAX to leave the MX layer, and the suffix "-ene" was added by analogy with graphene, the material family was named MXene.

The classic route selectively etches the aluminum layer of Ti3AlC2 with hydrofluoric acid (HF) at room temperature; the simplified reaction can be written as Ti3AlC2 + 3HF -> AlF3 + 3/2 H2 + Ti3C2. The exposed Ti3C2 surfaces are passivated by hydroxyl, oxygen or fluorine terminations, denoted Tx. MXenes combine the metallic conductivity of transition-metal carbides with the hydrophilicity of their terminated surfaces and have been described as "conductive clays"; the metal, carbon/nitrogen and termination combinations can be tuned over a wide range.

Public state of the art: since the 2011 discovery, hundreds of MXene compositions have been reported, spanning electrochemical energy storage (supercapacitor and battery electrodes), catalysis, electromagnetic shielding and absorption, sensing, biomedicine and composite fillers. Note that public records identify Yury Gogotsi as a Clarivate Citations Laureate in Physics; this repository found no record of the direction receiving a Lasker Award, Breakthrough Prize or Nobel prize, and no prize prediction is made on that basis.

## Proposition

The core open question is whether the etching and exfoliation path from a MAX phase, the thickness and defects of the 2D sheets, and the type and ratio of surface terminations (OH/O/F and others) can be controlled quantitatively at the atomic–molecular level, and whether a predictable relationship can be established between precursor composition, etching conditions, termination chemistry and macroscopic properties.

In plain language: given a MAX phase and a target MXene composition, termination and thickness, can one choose the etchant, temperature, time and post-treatment to reproduce the target 2D sheets reliably rather than relying on trial and error; and how the terminations determine conductivity, hydrophilicity, catalytic activity and stability in water and oxygen is still not captured by a unified, quantitatively predictive chemical model.

## Expected Contribution

If etching and termination control are mastered quantitatively, MXenes could provide a designable 2D materials platform for high-power electrochemical storage electrodes, electro- and photocatalysis, electromagnetic compatibility materials, sensors and biomedical interfaces. Their surface-termination chemistry could also offer a methodological reference for the exfoliation and functionalization of other layered inorganic solids.

## Limits and Risks

- Stability is a major bottleneck: MXenes tend to oxidize and degrade in aqueous, oxygen-containing environments, and their terminations and sheet structure are sensitive to storage and processing conditions.
- Preparation depends on etching processes: the classic HF route carries safety and environmental concerns, and the efficiency, termination purity and scalability of alternative etchants remain under comparison; low-cost large-scale synthesis is not settled.
- Composition–property mapping is incomplete: terminations, defects, interlayer water and stacking jointly affect performance, making single-factor attribution difficult.
- This repository does not present any device performance or application outlook as an established result; future data sets and characterization methods may revise the current understanding.

## References

- Naguib et al., 2011, Two-Dimensional Nanocrystals Produced by Exfoliation of Ti3AlC2, Advanced Materials 23(37): 4248–4253, DOI 10.1002/adma.201102306: https://advanced.onlinelibrary.wiley.com/doi/10.1002/adma.201102306
- Drexel University press release, MXene – A New Family of 2-D Transition Metal Carbides and Nitrides: https://research.coe.drexel.edu/mse/layeredsolids/wp-content/uploads/2011/08/Advanced_Materials_Press_release-final-web.pdf
- National Science Review interview, Discovering MXenes, the building blocks for future technology (Yury Gogotsi): https://academic.oup.com/nsr/article/12/12/nwaf431/8284977
- C&EN, Mighty MXenes are ready for launch (2024): https://cen.acs.org/articles/102/i9/Mighty-MXenes-ready-launch.html
- Naguib et al., 2014, 25th Anniversary Article: MXenes: A New Family of Two-Dimensional Materials, PubMed: https://pubmed.ncbi.nlm.nih.gov/24357390/
- ACS Nano, The Rise of MXenes: https://pubs.acs.org/doi/full/10.1021/acsnano.9b06394

## Repository Structure

- `README.md`: Chinese abstract (this repository's Chinese file).
- `README.en.md`: English version aligned section by section with the Chinese.
- `Topic.lean`: Lean 4 open-conjecture stub, `namespace NobelDaily`.
- `lakefile.toml`, `lean-toolchain`: Lean 4 project configuration (toolchain leanprover/lean4:v4.37.0-rc1, library name NobelDaily).
- `.gitignore`: ignores `.lake`, build artifacts and `lake-manifest.json`.
- `CHANGELOG.md`: changelog (bilingual Chinese/English).

## Honesty Note and License

- The Nobel-track framing here is a topic selection based only on public research visibility, impact and existing progress; it is not a prize prediction and does not represent original research conclusions.
- The cloud runtime has no Lean toolchain or Mathlib cache; `lake build` is not guaranteed to pass. The `sorry` in `Topic.lean` marks an open goal and does not represent a completed proof.
- This repository does not write or commit any credentials, tokens or passwords.
- Code and documentation are released under the Apache-2.0 license; reference materials remain the copyright of their original authors and publishers.
