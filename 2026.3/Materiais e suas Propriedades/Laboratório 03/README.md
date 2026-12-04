# Laboratório 03 · Ensaios Mecânicos

Ensaios de tração de um aço SAE 1010 e de um polipropileno (PP) e ensaio de flexão em três pontos
de uma cerâmica, em máquina universal de ensaios.

**Disciplina:** [Materiais e suas Propriedades](..) · 2026.3 · grupo Monômeros

## Resultados

| Propriedade | Aço SAE 1010 | Polipropileno |
|---|---:|---:|
| Módulo de elasticidade aparente, E (GPa) | 31,4 | 0,72 |
| Limite de escoamento adotado, σ_y (MPa) | 348 (inferior) | 29,1 (pico) |
| Limite de resistência à tração, σ_u (MPa) | 458 | 29,1 |
| Deformação na fratura, ε_f (%) | 38,7 | 655 |
| Alongamento, %AL (%) | 37,8 | 653 |
| Módulo de resiliência, U_r (kJ/m³) | 293 | 588 |
| Módulo de tenacidade, U_t (MJ/m³) | 160 | 112 |

**Cerâmica (flexão em três pontos):** carga máxima de 979 N, resistência à flexão
**σ_fr = 46,2 MPa** e módulo de flexão aparente **E_f = 11,8 GPa**, com ruptura frágil.

- O módulo do aço ficou bem abaixo do esperado (207 GPa) porque a deformação foi medida pelo
  deslocamento da travessa, que inclui a flexibilidade da máquina e das garras.
- A cerâmica teve três quedas de carga antes da ruptura, sinal de trincas que pararam de
  crescer, compatível com uma cerâmica porosa.

![Comparação dos materiais](Resultados/Compara%C3%A7%C3%A3o%20dos%20materiais.png)

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [`Laboratório 03.ipynb`](Laborat%C3%B3rio%2003.ipynb) | Notebook com todo o processamento, comentado passo a passo |
| [`Laboratório 03.xlsx`](Laborat%C3%B3rio%2003.xlsx) | Planilha que replica os cálculos, com fórmulas ligadas aos dados brutos |
| [`Laboratório 03.docx`](Laborat%C3%B3rio%2003.docx) | Relatório |
| [`[Atividade 03] Ensaios Mecânicos.pdf`](%5BAtividade%2003%5D%20Ensaios%20Mec%C3%A2nicos.pdf) | Roteiro da atividade |
| [`Dados/bruno.perciani.is_tens.raw`](Dados/bruno.perciani.is_tens.raw) | Ensaio de tração do aço (arquivo da máquina) |
| [`Dados/bruno.perciani-polimero.is_tens.raw`](Dados/bruno.perciani-polimero.is_tens.raw) | Ensaio de tração do polipropileno |
| [`Dados/bruno.perciani.is_flex.raw`](Dados/bruno.perciani.is_flex.raw) | Ensaio de flexão da cerâmica |
| [`Resultados/Tração (Resultados).csv`](Resultados/Tra%C3%A7%C3%A3o%20%28Resultados%29.csv) | Propriedades do aço e do PP |
| [`Resultados/Flexão (Resultados).csv`](Resultados/Flex%C3%A3o%20%28Resultados%29.csv) | Propriedades da cerâmica |
| [`Resultados/`](Resultados) | Curvas bruta, de engenharia e verdadeira do aço, curvas do PP, curva de flexão da cerâmica e comparação dos materiais |

## Corpos de prova

| Material | Ensaio | Seção | Dimensões | Velocidade da travessa |
|---|---|---|---|---|
| Aço SAE 1010 | Tração | Circular | d₀ = 6,4 mm (A₀ = 32,17 mm²), L₀ = 76,84 mm | 15 mm/min |
| Polipropileno | Tração | Retangular | 13,10 × 3,5 mm (A₀ = 45,85 mm²), L₀ = 60 mm | 80 mm/min |
| Cerâmica | Flexão em 3 pontos | Retangular | b = 17,6 mm; h = 8,5 mm; vão de 40 mm | 1 mm/min |

[← Voltar à disciplina](..)
