# S001  Dithia[7]helicenes and π-extended diindenoperylenes

Georg Berger, Jan Borstelmann, Frank Rominger and Milan Kivala. **Chiral π-extended diindenoperylenes featuring dithia[7]helicenes**. *Organic Chemistry Frontiers* **13** (6), 1761–1767 (2026). [DOI 10.1039/D5QO01701G](https://doi.org/10.1039/D5QO01701G)

[Reaction records](../../sheets/Steps.csv) · [Compound classes](../../sheets/Compounds.csv) · [Structure and identity data](identification.csv) · [Workbook](../../database/Organic_synthesis.xlsx)

## Choosing a route to DS

The order of coupling and sulfur oxidation determines which reported procedure applies. The two routes also start from materials of different stereochemical purity. Their final yields cannot be compared as if both delivered a single enantiomer from the same input.

```mermaid
flowchart TD
    A["rac-HT-Br₂"] -->|Chiral HPLC| B["P and M fractions"]
    A -->|"mCPBA · 49%"| C["rac-HS-Br₂"]
    C -->|"Ni(0) · 14%"| D["rac/meso-DS mixture"]
    B -->|"P fraction · Ni(0) · 76%"| E["(P,P)-DT"]
    B -->|"M fraction · Ni(0) · 81%"| F["(M,M)-DT"]
    E -->|"mCPBA · 35%"| G["(P,P)-DS"]
    F -->|"mCPBA · 23%"| H["(M,M)-DS"]
```

- **Resolved dimers, R011 and R012.** Couple each enantiomer of HT-Br₂ separately to form DT. Oxidize all four thiophenes to give the corresponding DS octaoxide. The reported 35% and 23% apply only to oxidation. HPLC recoveries are unknown.
- **Mixed dimers, R008.** Oxidize rac-HT-Br₂ to rac-HS-Br₂ before coupling. The 14% yield covers the combined racemic and meso products. The authors give no ratio in the procedure.
- **Resolved monomer sulfones, R009 and R010.** Oxidizing separated (P)- and (M)-HT-Br₂ gave (P)- and (M)-HS-Br₂ in 79% and 72%. The supplement gives no coupling procedure for these two pure sulfones.

## Reaction index

Step IDs refer to [Steps](../../sheets/Steps.csv). Pages refer to the printed supporting information. Yields apply to isolated material at the stage shown. Names of reaction classes are chemical interpretations of the reported transformations. The detailed records include charges, scale, workup and chromatography.

| Step | Conversion | Method and reagents | Conditions | Yield | Page |
| --- | --- | --- | --- | --- | --- |
| R001-01 | Methyl 2-(3,4-dihydroxyphenyl)acetate → S1 | Double Williamson etherification with n-PrBr and K₂CO₃ | DMF, N₂, 60 °C, 18 h | 82% | 7 |
| R001-02 | S1 → crude arylacetic acid | Saponification with 2 M NaOH, then HCl to pH 2–3 | Aqueous reflux 16 h, cool before acidification | Carried forward | 8 |
| R001-03 | Crude acid → S2 | DCC and DMAP, ketonic decarboxylation | CH₂Cl₂, N₂, room temperature, 16 h | 34% for Fig. S1b | 8 |
| R002-01 | 5,6-Dibromoacenaphthene → S3 | CrO₃, benzylic oxidation to a vicinal dione | Ac₂O, N₂, 110 °C addition for 35 min, 160 °C bath for 90 min | 66% | 16 |
| R003-01 | S2 + acenaphthoquinone → 5 | KOH, double aldol condensation | EtOH/toluene, 80 °C, 30 min | **70% disputed** | 9 |
| R006-01 | S2 + S3 → 6 | KOH, double aldol condensation | EtOH/toluene, 80 °C, 10 min addition and 10 min hold | 64% | 17 |
| R003-02 | 5 + 7 → 8 | Diels–Alder cycloaddition with CO extrusion | N₂, sealed, 200 °C, 18 h | 84% | 10 |
| R006-02 | 6 + 7 → 9 | Same annulation, bromides retained | N₂, sealed, 220 °C, 14 h | 85% | 18 |
| R003-03 | 8 → rac-HT | DDQ 2.20 equiv, TfOH, double Scholl closure | Dry CH₂Cl₂, N₂, 0 °C, 30 min | 55% | 12 |
| R006-03 | 9 → rac-HT-Br₂ | DDQ 2.15 equiv, TfOH, double Scholl closure | Dry CH₂Cl₂, N₂, 0 °C, 30 min | 34% | 20 |
| R005-01 | rac-HT → rac-HS | mCPBA 7.20 equiv, bis-sulfone formation | CH₂Cl₂, N₂, ice cooling, 24 h | 43% | 14 |
| R008-01 | rac-HT-Br₂ → rac-HS-Br₂ | mCPBA 7.20 equiv | CH₂Cl₂, N₂, 0 °C, 5 h | 49% | 22 |
| R009-01 / R010-01 | P / M HT-Br₂ → P / M HS-Br₂ | Analogous mCPBA oxidations on 11 mg each | Conditions by reference to the racemate | 79% / 72% | 22 |
| R008-02 | rac-HS-Br₂ → rac/meso-DS | Ni(COD)₂ 3.00 equiv, COD 3.00 equiv, DMAP 6.00 equiv | N₂-degassed THF, room temperature, 2 d | 14% combined | 26 |
| R011-01 / R012-01 | P / M HT-Br₂ → (P,P) / (M,M) DT | Twofold Yamamoto coupling, Ni(COD)₂ 2.20 equiv, COD 16.0 equiv, DMAP 4.52 / 5.59 equiv | Degassed THF, 60 °C for 2 h, then 20 h with heat off | 76% / 81% | 24 |
| R011-02 / R012-02 | (P,P) / (M,M) DT → corresponding DS | mCPBA 48.6 / 64.6 equiv, tetrasulfone formation | CH₂Cl₂, N₂, 0 °C, 7 h | 35% / 23% | 28 |

**Key reagents.** Alkyne 7 is 1,2-bis(benzo[b]thiophen-3-yl)ethyne as drawn. Its preparation is absent. DCC is N,N′-dicyclohexylcarbodiimide, DMAP is 4-dimethylaminopyridine and COD is 1,5-cyclooctadiene. Ni(COD)₂ is stoichiometric. DDQ is 2,3-dichloro-5,6-dicyano-1,4-benzoquinone and TfOH is triflic acid. mCPBA is meta-chloroperoxybenzoic acid, specified as 70% on pp. 14 and 22, with no assay stated on p. 28. No reaction solvent or microwave irradiation is specified for the sealed cycloadditions.

## Enantiomer separations

The preparative column was CHIRALPAK IA-5 (250 × 20 mm). The authors give 25 °C and 15–20 mL/min for heptane/CH₂Cl₂. The analytical traces on p. 37 use IA-3 (250 × 4.6 mm). They identify P first and M second under the illustrated conditions. No numerical ee or fraction recovery is specified.

| Step | Racemate | Preparative eluent | Analytical check |
| --- | --- | --- | --- |
| R004-01 | HT | n-Heptane/CH₂Cl₂ 5:1 | Same eluent, 493 nm, Fig. S14 |
| R007-01 | HT-Br₂ | n-Heptane/CH₂Cl₂ 5:4 or n-heptane/iPrOH 98:2 | n-Heptane/iPrOH 98:2, 412 nm, Fig. S13 |

## Checks before reuse

| Location | Interpretation |
| --- | --- |
| p. 8, S2 | The paper lists 113 mmol of crude acid after hydrolysis of 111 mmol of S1. The 34% belongs to the grouped sequence in Fig. S1b. Two acid molecules give one ketone. |
| p. 9, 5 | Both the scheme and the text give 70%. The isolated 888 mg corresponds to 1.51 mmol. With 4.30 mmol of limiting quinone and 1:1 stoichiometry, that gives **35.1%**. The database retains the reported 70% and flags the inconsistency. |
| p. 17, 6 | The detailed procedure specifies 10 min of addition and 10 min more heating, then 30 min cooling. The overview gives 30 min for both condensations. |
| pp. 18–20, 9 | The heading repeats the nonbrominated name of 8. The drawing, precursor 6 and HRMS support C₅₆H₄₈Br₂O₄S₂. The next procedure says “11” but its 233 mg and 231 µmol match 9, as does Fig. S1. |
| pp. 6 and 24, DT | The scheme labels the coupling inputs as HT but draws two bromines. Page 24 specifies resolved HT-Br₂. Two dibromides form one dimer. Include the 20 h of stirring after heating. |
| p. 28, (M,M)-DS | The drawing lacks four oxygen atoms on one half. The heading, paired structure and Fig. S1 support the octaoxide assignment. HRMS on p. 27 is for the rac/meso mixture. |

## Compound identification and provenance

The [identification table](identification.csv) links 28 entries to 19 distinct molecular connectivities. It lists molecular formulas, connectivity SMILES, stereochemical assignments, melting points, TLC, HRMS and spectral references where available. SMILES were derived from the structures and checked against formulas. **Use the compound ID and stereochemistry field to distinguish helicity.** Identical connectivity strings can describe different fractions. Blank measurement cells mean no separate value was captured for that form. The NMR references point to the spectra on pp. 58–70.

The crystallographic records on pp. 52–54 are CCDC 2516116 (rac-HT), 2516117 (rac-HT-Br₂) and 2516118 (rac-HS-Br₂). The source credits [Cheung, Xu and Miao](https://doi.org/10.1021/jacs.5b00403) for the procedures adapted for S1, S2 and 5 and [Bergner et al.](https://doi.org/10.1002/chem.202201554) for S3.

**Source S001** is the 73-page supplement `d5qo01701g1_suppl.pdf`. Figure S1 on p. 6 was also supplied separately and counted once. The article citation is S002. The original files are excluded from the repository. Source amounts take precedence over calculated equivalents, which are marked in the reaction records. No unreported overall yields were calculated.
