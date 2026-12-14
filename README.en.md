# The Spin Hall Effect (SHE): Field-Free Current-Induced Transverse Spin Accumulation and Pure Spin Current

> **Date:** 2026-12-15 03:08 (Asia/Shanghai)
> **Field:** Physics (Condensed matter / spintronics)
> **Status:** Open - formal statement, NOT proved (open-proposition placeholder, not a proved theorem)
> **License:** Apache-2.0

## 1. Background

In the ordinary Hall effect, a longitudinal charge current is deflected transversely by an external Lorentz force (an applied magnetic field or the magnetization of a ferromagnet), accumulating net charge on the two sides of the sample and producing a directly measurable Hall voltage. The Spin Hall Effect (SHE) is the counterpart in the spin degree of freedom: in a non-magnetic conductor or semiconductor with no external magnetic field, an unpolarized longitudinal charge current, through the relativistic spin-orbit coupling, deflects spin-up and spin-down electrons toward the two opposite edges of the channel, producing out-of-plane non-equilibrium spin accumulation of opposite sign at the two edges, together with a transverse pure spin current. Unlike the ordinary Hall effect, the transverse SHE transport carries no net charge accumulation, so it could not be read out by a simple voltage measurement and had to be imaged by magneto-optical or electroluminescence means.

Physical origin: an electron moving through the lattice electric field sees, in its own rest frame, an effective magnetic field proportional to the cross product of its velocity and that field; this field acts on the electron spin through spin-orbit coupling. In the extrinsic picture, electrons are deflected from non-magnetic impurities by spin-dependent Mott scattering (skew scattering, side-jump), with opposite spins deflected in opposite directions. In the intrinsic picture, the transverse deflection comes directly from the Berry curvature of the band structure, independent of impurity-scattering details. The inverse process, the inverse spin Hall effect (iSHE), converts an injected transverse pure spin current back into a transverse charge current, enabling electrical detection. SHE and iSHE together provide a basis for electrically generating, manipulating, and detecting spin currents in non-magnetic materials and are a core mechanism of modern spintronics.

## 2. Milestones

1. **Theoretical prediction (1971):** M. I. Dyakonov and V. I. Perel, drawing on the anomalous Hall effect and spin-dependent Mott scattering, proposed in JETP Letters 13:467 (1971) that an unpolarized current should lead to transverse spin separation, and introduced the concept of spin current; the prediction lay dormant for nearly three decades.
2. **Naming and device detection scheme (1999):** Jorge E. Hirsch revived and named the spin Hall effect in Phys. Rev. Lett. 83:1834 (1999), designing a closed device in which SHE generates a spin current in a lower conductor and the iSHE converts it to a voltage in an upper layer; S.-C. Zhang proposed in 2000 an electrical scheme using an attached ferromagnetic probe to detect the edge spin accumulation.
3. **Intrinsic theory (2003-2005):**
   - Murakami, Nagaosa, and Zhang, Science 301:1348-1358 (2003, DOI 10.1126/science.1087128), proposed the dissipationless quantum spin current intrinsic SHE in p-type semiconductors (Luttinger hole model);
   - Sinova, Culcer, Niu, Sinitsyn, Jungwirth, MacDonald, Phys. Rev. Lett. 92:126601 (2005), proposed the universal intrinsic spin Hall effect in a Rashba two-dimensional electron gas, attributing the transverse response to the band Berry curvature and triggering the long extrinsic-versus-intrinsic debate.
4. **First experimental observation (2004, two parallel teams):**
   - Y. K. Kato, R. C. Myers, A. C. Gossard, D. D. Awschalom, Science 306:1910-1913 (2004-12-10, DOI 10.1126/science.1105514): magneto-optical Kerr rotation microscopy imaged opposite-sign out-of-plane spin accumulation at the two edges of an n-type unstrained GaAs and a strained InGaAs channel at zero magnetic field; the weak crystal-orientation dependence in the strained sample suggested an extrinsic mechanism;
   - J. Wunderlich, B. Kastner, J. Sinova, T. Jungwirth, Phys. Rev. Lett. 94:047204 (2005, preprint cond-mat/0410295, 2004-10): in a two-dimensional Rashba hole system of an (Al,Ga)As/GaAs p-n junction light-emitting diode, angle-resolved circularly polarized electroluminescence in a coplanar geometry detected opposite out-of-plane angular momentum at the two edges.
5. **Inverse spin Hall (2006):** E. Saitoh, M. Ueda, H. Miyajima, G. Tatara demonstrated room-temperature conversion of a spin current into a charge current (iSHE), closing the loop for electrical detection of pure spin currents.
6. **Metals and device integration:** a sizable spin Hall angle was later measured in heavy metals such as Pt, Ta, and W; SHE/iSHE were used to electrically generate and detect spin currents and developed into the basis of spin-orbit torque (SOT) writing of magnetic tunnel junctions and field-free magnetization switching for SOT-MRAM.

## 3. Open Question

Can the transverse spin accumulation and pure spin current induced by a longitudinal charge current in a spin-orbit-coupled non-magnetic conductor be cleanly decomposed into extrinsic (skew/side-jump impurity scattering) and intrinsic (Berry-curvature band-structure) parts, yielding a material-independent, quantitatively separable spin Hall conductivity? The relative weights of extrinsic and intrinsic contributions across materials (semiconductor 2DEGs, heavy metals, antiferromagnets, organic conductors), their temperature and size dependence, still lack a unified framework; whether the spin current is conserved and how its transport should be defined in dissipative systems remain under theoretical discussion.

## 4. Expected Contribution and Applications

- Provides a physical basis for purely electrical, magnetic-field-free, ferromagnet-free generation and detection of spin currents in non-magnetic materials, reducing dependence on ferromagnetic injectors;
- Supports low-power spintronic devices such as spin-orbit-torque magnetic random-access memory (SOT-MRAM), spin logic, spin diodes, and pure-spin interconnects;
- Advances understanding of the relation between Berry curvature, topological bands, and non-equilibrium transport, extending to antiferromagnetic spintronics and two-dimensional spin control.

## 5. Limitations and Risks

- It is a topic-selection judgment based on public research visibility and influence; it is not a prize prediction and does not represent original research; no publicly verifiable formal nomination was found (nominations are sealed for 50 years).
- Dispersed credit: the SHE was completed jointly by the 1971 prediction, the 1999 naming, the 2003-2005 intrinsic theory, and the 2004 two experiments, involving Dyakonov, Perel, Hirsch, Murakami, Nagaosa, Zhang, Sinova, Jungwirth, Kato, Awschalom, Wunderlich and others; Nobel attribution and any split are highly uncertain; S.-C. Zhang died in 2018 and cannot be awarded posthumously.
- Unresolved mechanism: the relative size of extrinsic and intrinsic contributions depends on material, temperature, and scattering parameters; early semiconductor mechanism attributions are limited, and heavy-metal spin Hall angle measurements use dispersed conventions.
- Proof boundary: candidateStatement is a placeholder True and sorry is an uncompleted proof; the cloud runtime has no Lean toolchain or Mathlib cache, so lake build is not guaranteed.

## 6. References

- Kato Y. K., Myers R. C., Gossard A. C., Awschalom D. D., Observation of the Spin Hall Effect in Semiconductors, Science 306:1910-1913 (2004), DOI 10.1126/science.1105514 - https://www.science.org/doi/10.1126/science.1105514
- Wunderlich J., Kastner B., Sinova J., Jungwirth T., Experimental observation of the spin-Hall effect in a two dimensional spin-orbit coupled semiconductor system, Phys. Rev. Lett. 94:047204 (2005), arXiv:cond-mat/0410295 - https://arxiv.org/abs/cond-mat/0410295
- Murakami S., Nagaosa N., Zhang S.-C., Dissipationless quantum spin current at room temperature, Science 301:1348-1358 (2003), DOI 10.1126/science.1087128 - https://www.science.org/doi/10.1126/science.1087128
- Sinova J. et al., Universal intrinsic spin Hall effect, Phys. Rev. Lett. 92:126601 (2005)
- Jungwirth T., Wunderlich J., Olejnik K., Spin Hall effect devices, Nature Materials review, DOI 10.1038/nmat3279 - https://www.nature.com/articles/nmat3279.pdf
- Physics Today, Surprises from the spin Hall effect - https://physicstoday.aip.org/features/surprises-from-the-spin-hall-effect
- University of Chicago, David Awschalom profile - https://physics.uchicago.edu/people/profile/david-awschalom/
- Argonne National Laboratory, David Awschalom profile - https://www.anl.gov/profile/david-awschalom
- IUPAP C9 Magnetism Awards (2003 International Magnetism Prize and Néel Medal: Awschalom, Aeppli, Ohno; 2009 Young Scientist: Saitoh, Valenzuela) - https://archive2.iupap.org/commissions/c9-magnetism/c9-awards/

## 7. Repository Structure

```
doubao-nobel-spin-hall-effect-skill/
├── README.md          # Chinese summary (this file's counterpart)
├── README.en.md      # English summary, aligned section by section with the Chinese
├── Topic.lean        # Lean 4 open-proposition placeholder stub (namespace NobelDaily, sorry unproved)
├── lakefile.toml    # Lake build config (lean_lib name NobelDaily)
├── lean-toolchain   # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # Ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## 8. License

This repository is licensed under Apache-2.0. Third-party papers, journals, and institutions retain their own copyrights; this repository is a non-commercial academic archive.
