# Laboratório 02 · Análise Microestrutural

Determinação do tamanho de grão de um aço SAE 1010 por microscopia óptica, com o método do
intercepto circular da norma ASTM E112.

**Disciplina:** [Materiais e suas Propriedades](..) · 2026.3 · grupo Monômeros

## Resultados

- Tamanho de grão médio **G = 8,65 ± 0,48** (cinco regiões), com intercepto linear médio de
  13 a 19 µm: grão fino.
- As seções **longitudinais** deram G maior (≈ 9,1) que as **transversais** (≈ 8,4) nos mesmos
  aumentos, o que indica grãos não equiaxiais, provavelmente pelo processamento mecânico da peça.
- A região em 200X deu o menor G (8,09): em aumento baixo, contornos finos são mais difíceis de ver.

| Região | Seção e aumento | N | G |
|---|---|---:|---:|
| 1 | Longitudinal, 500X | 59 | 9,17 |
| 2 | Transversal, 500X | 45 | 8,39 |
| 3 | Longitudinal, 1000X | 29 | 9,13 |
| 4 | Transversal, 1000X | 23 | 8,46 |
| 5 | Longitudinal, 200X | 81 | 8,09 |

![Tamanho de grão por região](Resultados/Tamanho%20de%20gr%C3%A3o%20por%20regi%C3%A3o.png)

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [`Laboratório 02.ipynb`](Laborat%C3%B3rio%2002.ipynb) | Notebook com todo o processamento, comentado passo a passo |
| [`Laboratório 02.docx`](Laborat%C3%B3rio%2002.docx) | Relatório |
| [`[Atividade 02] Análise Microestrutural.pdf`](%5BAtividade%2002%5D%20An%C3%A1lise%20Microestrutural.pdf) | Roteiro da atividade |
| [`Dados/Imagens do Microscópio/`](Dados/Imagens%20do%20Microsc%C3%B3pio) | Micrografias originais das cinco regiões (20X, 50X e 100X de objetiva) |
| [`Dados/Imagens processadas/`](Dados/Imagens%20processadas) | Micrografias com o círculo de teste (`Círculo`) e as tiras de contagem (`Faixas`) de cada região |
| [`Resultados/Tamanho de grão.csv`](Resultados/Tamanho%20de%20gr%C3%A3o.csv) | N, N_L, intercepto médio e G de cada região |
| [`Resultados/Contagem de intersecções por setor.csv`](Resultados/Contagem%20de%20intersec%C3%A7%C3%B5es%20por%20setor.csv) | Contagem de interseções em cada setor do círculo |
| [`Resultados/Tamanho de grão por região.png`](Resultados/Tamanho%20de%20gr%C3%A3o%20por%20regi%C3%A3o.png) | G de cada região com a média e ± um desvio padrão |

## Método

1. Calibração de cada micrografia pela barra de escala (µm por pixel).
2. Círculo de teste equivalente a D = 100 mm na foto em 200X, traçado no centro de cada imagem.
3. Contagem do número N de grãos interceptados pelo círculo.
4. N_L = N / (π D_real), intercepto médio l = 1 / N_L e G = −6,644 log(l) − 3,288 (l em mm).
5. Média e desvio padrão de G nas cinco regiões.

[← Voltar à disciplina](..)
