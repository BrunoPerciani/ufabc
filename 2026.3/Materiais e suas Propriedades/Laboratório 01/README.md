# Laboratório 01 · Difração de Raios X

Identificação de um metal desconhecido a partir do seu difratograma de raios X.

**Disciplina:** [Materiais e suas Propriedades](..) · 2026.3 · grupo Monômeros

## Resultados

- **14 picos** de difração entre 2θ = 31,3° e 160,1°.
- Só a sequência da **cúbica de faces centradas (CFC)** deu razão sen²θ/S constante (0,02426).
- Parâmetro de rede **a = (0,4950 ± 0,0001) nm** e raio atômico **R = 0,1750 nm**,
  que correspondem ao **chumbo (Pb)**.
- Os picos mais intensos são dos planos (111) e (200); o (111) é o de maior densidade planar da CFC.

![Difratograma normalizado](Resultados/Difratograma%20Normalizado.png)

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [`Laboratório 01.ipynb`](Laborat%C3%B3rio%2001.ipynb) | Notebook com todo o processamento, comentado passo a passo |
| [`Laboratório 01.docx`](Laborat%C3%B3rio%2001.docx) | Relatório |
| [`[Atividade 01] Difração de Raios X.pdf`](%5BAtividade%2001%5D%20Difra%C3%A7%C3%A3o%20de%20Raios%20X.pdf) | Roteiro da atividade |
| [`Dados/Dados.csv`](Dados/Dados.csv) | Difratograma fornecido pela docente: ângulo 2θ (°) e intensidade (contagens), radiação Cu Kα (λ = 0,1541838 nm), 2θ de 0,1° a 180°, passo de 0,1° |
| [`Resultados/Resultados.csv`](Resultados/Resultados.csv) | Tabela por pico: 2θ, intensidade relativa, d, sen²θ, S, (hkl), a e incerteza |
| [`Resultados/Difratograma.png`](Resultados/Difratograma.png) | Difratograma com as intensidades brutas |
| [`Resultados/Difratograma Normalizado.png`](Resultados/Difratograma%20Normalizado.png) | Difratograma normalizado pelo pico mais intenso |
| [`Resultados/Difratograma Indexado.png`](Resultados/Difratograma%20Indexado.png) | Difratograma com os índices de Miller de cada pico |
| [`Resultados/Estrutura CFC.png`](Resultados/Estrutura%20CFC.png) | Célula unitária CFC com os planos (111) e (200) |

## Método

1. Normalização das intensidades pelo pico mais intenso (2θ = 31,3°).
2. Distância interplanar de cada pico pela lei de Bragg: 2 d sen θ = n λ.
3. Teste das sequências de S = h² + k² + l² da cúbica simples, CCC e CFC: a estrutura certa é a
   que deixa sen²θ/S constante.
4. Parâmetro de rede a = d √S para cada pico, média e incerteza.
5. Raio atômico pela geometria da CFC, R = a √2 / 4, e comparação com a literatura.

[← Voltar à disciplina](..)
