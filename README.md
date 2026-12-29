# In-Silico Drug-Likeness & Lipinski’s Rule of Five Screening Using RDKit

[![Open In Colab](https://google.com)](https://google.com)

**Author:** Kaushik Ojha | Chemistry Major Q20, UM-DAE CEBS  

## Overview
Using Python and **RDKit**, this project parses SMILES strings for 12 real medicines and bioactive natural compounds—including Indian phytochemicals (*Curcumin* and *Withaferin A*) alongside *Artemisinin* and bulky clinical drugs—to calculate key physicochemical descriptors and check whether they meet **Lipinski’s Rule of Five** for oral absorption:

* **Molecular Weight (MW):** ≤ 500 g/mol
* **Lipophilicity (LogP):** ≤ 5
* **Hydrogen Bond Donors (HBD):** ≤ 5
* **Hydrogen Bond Acceptors (HBA):** ≤ 10

## Key Findings
* **Passed (9/12):** *Aspirin, Caffeine, Paracetamol, Ibuprofen, Capsaicin, Curcumin, Withaferin A, Artemisinin,* and *Penicillin G* fall cleanly inside Lipinski's oral drug-likeness window.
* **Failed as Predicted (2/12):** *Remdesivir* (`MW = 602.6`, `HBA = 12`) and *Erythromycin* (`MW = 733.9`, `HBA = 14`) exceed passive membrane diffusion limits, explaining why *Remdesivir* requires intravenous (IV) delivery and *Erythromycin* has erratic oral absorption.
* **Clinical Exception (1/12):** *Atorvastatin* (`MW = 558.7`, `LogP = 6.31`) violates passive diffusion cutoffs on paper yet succeeds as an oral drug because active hepatic transport proteins (**OATP1B1**) carry it across cell membranes.

## Visual Outputs
### Chemical Space (MW vs. LogP)
![Lipinski Drug-Likeness Space](lipinski_drug_space.png)

### Screened 2D Chemical Structures
![Screened Molecules Grid](molecules_grid.png)

## How to Run
1. Click the **Open In Colab** badge at the top of this page, or open [`lipinski_drug_likeness_rdkit.ipynb`](lipinski_drug_likeness_rdkit.ipynb) in Jupyter Notebook.
2. Install RDKit (`pip install rdkit`) and run all cells.
