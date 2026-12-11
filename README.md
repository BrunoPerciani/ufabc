# UFABC: Activities and Lab Reports

Code, data and results of the activities I developed during my undergraduate studies at the
**Federal University of ABC (UFABC)**. Each activity keeps its raw data, the notebook with the
full processing, the results it produces and the final report, so anyone can check or rerun it.

[🇧🇷 Versão em português](#versão-em-português) ·
[Contents](#contents) ·
[Folder structure](#folder-structure) ·
[Run the notebooks](#run-the-notebooks)

---

## Contents

### 2026.3 (3rd term of 2026)

**[Materiais e suas Propriedades (ESTO006-17)](2026.3/Materiais%20e%20suas%20Propriedades)**,
Profa. Dra. Mathilde Champeau · group *Monômeros*

| Lab | Topic | Main result |
|---|---|---|
| [Laboratório 01](2026.3/Materiais%20e%20suas%20Propriedades/Laborat%C3%B3rio%2001) | X-ray diffraction | FCC structure, a = 0.4950 nm: the sample is lead (Pb) |
| [Laboratório 02](2026.3/Materiais%20e%20suas%20Propriedades/Laborat%C3%B3rio%2002) | Microstructural analysis | ASTM grain size G = 8.65 ± 0.48 for SAE 1010 steel |
| [Laboratório 03](2026.3/Materiais%20e%20suas%20Propriedades/Laborat%C3%B3rio%2003) | Mechanical testing | Tensile tests of steel and PP, three-point bending of a ceramic |

**[Engenharia Econômica (ESTO013-17)](2026.3/Engenharia%20Econ%C3%B4mica)**

| Activity | Topic |
|---|---|
| [Estudos para a P2](2026.3/Engenharia%20Econ%C3%B4mica/Estudos%20para%20a%20P2) | Solved exercises for the 2nd exam: interest-factor tables and interpolation, depreciation, cash flows and IRR |

## Folder structure

Activities are organized by **term → course → activity**, and every activity follows the same layout:

```
<term>/                         e.g. 2026.3
└── <course>/                   e.g. Materiais e suas Propriedades
    ├── README.md               Course overview and list of activities
    └── <activity>/             e.g. Laboratório 01
        ├── README.md           What was done, results and files
        ├── Dados/              Raw data (as received or measured)
        ├── Resultados/         Tables and figures produced by the notebook
        ├── <activity>.ipynb    Full processing in Python, commented step by step
        ├── <activity>.docx     Final report
        └── [Atividade NN] ….pdf  Lab instructions
```

To add a new course, create its folder inside the term, copy this layout and add a line to the
table above.

## Run the notebooks

Requirements: Python 3.10 or newer.

```bash
git clone https://github.com/BrunoPerciani/ufabc.git
cd ufabc
pip install -r requirements.txt
jupyter notebook
```

Open the notebook of the activity and run all cells. The README of each activity says which
files it reads and writes.

---

## Versão em português

Este repositório reúne o código, os dados, os resultados e os relatórios das atividades da
graduação na **Universidade Federal do ABC (UFABC)**. As atividades estão organizadas por
**quadrimestre → disciplina → atividade**, e cada uma tem um README com o que foi feito, os
principais resultados e a descrição dos arquivos.

- **2026.3 · [Materiais e suas Propriedades](2026.3/Materiais%20e%20suas%20Propriedades)**:
  [Laboratório 01](2026.3/Materiais%20e%20suas%20Propriedades/Laborat%C3%B3rio%2001) (difração de raios X),
  [Laboratório 02](2026.3/Materiais%20e%20suas%20Propriedades/Laborat%C3%B3rio%2002) (análise microestrutural) e
  [Laboratório 03](2026.3/Materiais%20e%20suas%20Propriedades/Laborat%C3%B3rio%2003) (ensaios mecânicos).
- **2026.3 · [Engenharia Econômica](2026.3/Engenharia%20Econ%C3%B4mica)**:
  [Estudos para a P2](2026.3/Engenharia%20Econ%C3%B4mica/Estudos%20para%20a%20P2) (exercícios resolvidos para a prova).

## Author

**Bruno Zomignani Perciani**, undergraduate student at UFABC ·
[ORCID 0009-0009-4558-6301](https://orcid.org/0009-0009-4558-6301) ·
[bruno.perciani@aluno.ufabc.edu.br](mailto:bruno.perciani@aluno.ufabc.edu.br)
