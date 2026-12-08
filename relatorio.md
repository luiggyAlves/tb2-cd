# Storytelling com dados — Grupo [XX]

## 1. Identificação
- **Membros:** Guilherme da Silva Pereira, Luiggy Augusto Lima Alves, Mariana Ramos André Simões, Vithor Júnior da Encarnação Vitório (matrícula 22551641)
- **Tema da base:** Anais do BraSNAM (2012–2026), produção científica brasileira em Análise de Redes Sociais: 378 artigos válidos, 1.398 autorias.
- **Houve ampliação da base?** Não. Usamos a base da Fase 1, derivando apenas extensão em palavras e idioma do título a partir dos próprios textos completos.
- **Link do vídeo (não listado):** [Inserir link do YouTube não listado após a gravação]

## 2. Pergunta, persona e Big Idea
- **Pergunta norteadora:** Quais características de um artigo do BraSNAM (colaboração entre instituições, tema, tamanho da equipe) estão associadas à participação de pesquisadores de fora do Sudeste?
- **Persona:** **Helena**, coordenadora do BraSNAM. Quer um evento realmente nacional e precisa decidir onde concentrar divulgação, convites e incentivos.
- **Big Idea:** Em 15 anos o BraSNAM ficou mais concentrado no Sudeste, e a colaboração entre instituições e temas como Educação e Sociedade são os sinais mais associados a outras regiões, o que mostra à Helena onde focar.
- **ABT:**
  - **E** em 15 edições (2012–2026) foram publicados 378 artigos sobre análise de redes sociais;
  - **MAS** o evento se concentrou: Sudeste de 56,9% para 76,3% das autorias, 5 estados sem publicações e só 1 em cada 3 artigos (33,3%) com autor de fora do Sudeste;
  - **PORTANTO** um modelo supervisionado que separa artigos com e sem participação fora do Sudeste, a partir de colaboração, equipe e tema, mostra à Helena onde agir.

## 3. Storyboard

| # | Tempo | Ato | O que é dito (resumo) | Gráfico | Origem |
|---|---|---|---|---|---|
| 1 | 0:00–0:30 | Abertura | Apresenta o BraSNAM e a suposição de que ele se espalhou pelo país. | Slides de título e contexto | `01_eda.ipynb` (seções 1–3) |
| 2 | 0:30–1:24 | Contexto | Apresenta Helena, a pergunta, os dados (378 artigos, 118 instituições) e a hipótese. | Slides de enquadramento | `01_eda.ipynb` (células 0, 3–8) |
| 3 | 1:24–1:46 | Tensão | Sudeste salta de 57% para 76% das autorias; Nordeste cai de 29% para 14%. | `fig01_concentracao_sudeste.png` | `01_eda.ipynb` (célula 13); `02_modelagem.ipynb` (célula 13) |
| 4 | 1:46–2:12 | Contexto | 64% dos artigos são só do Sudeste, 33% têm autor de fora e 5 estados (AP, RO, RR, RN, SE) nunca publicaram. | `fig02_desigualdade_regioes.png` | `01_eda.ipynb` (células 10, 16); `02_modelagem.ipynb` (célula 13) |
| 5 | 2:12–2:42 | Contexto / Ponte | Fora do Sudeste: 27% com 1 instituição, 44% com 2 e 63% com 3+; K-Means: 29% vs. 45%. | `fig03_colaboracao_instituicoes.png` | `01_eda.ipynb` (célula 23); `02_modelagem.ipynb` (células 3, 13) |
| 6 | 2:42–3:10 | Tensão (Temas) | No Sudeste, Política (13,5%) e Saúde (9,2%) pesam mais e Educação cai a 2,7%; fora dele, Sociedade (11,1%) e Educação (9,5%) sobem. | `fig04a_temas_brasnam.png`, `fig04b_temas_sudeste.png`, `fig04c_temas_fora_sudeste.png` | `01_eda.ipynb` (células 7, 19, 26); `02_modelagem.ipynb` (célula 13) |
| 7 | 3:10–3:50 | Resolução (Modelo) | Random Forest e Regressão Logística em dados não vistos, sem geografia: ROC-AUC 66,2%, precisão 52%, recall 48% (baseline 0%). | `fig05_comparacao_modelos.png` | `02_modelagem.ipynb` (células 6, 8, 13) |
| 8 | 3:50–4:16 | Resolução (Fatores e Erros) | Laboratório único e artigo longo puxam ao Sudeste; multi-instituição e Educação, para fora. Os erros fazem sentido. | `fig06_fatores_importancia.png` | `02_modelagem.ipynb` (células 8, 11, 13) |
| 9 | 4:16–5:05 | Desfecho | Três frentes para Helena (redes entre instituições, convites nos temas em alta, busca nos 5 estados ausentes), limitações e resumo. | Cartões de ações e resumo | `02_modelagem.ipynb` (seções 7 e 8) |

## 4. Resultado e limitações
- **Modelo que foi para o vídeo e por quê:** **Random Forest** (150 árvores, profundidade máxima 4, pesos balanceados), em validação cruzada estratificada (5 folds, `seed = 42`) dentro de um `Pipeline`, sem vazamento. Superou baseline e Regressão Logística: F1 = 0,502 e ROC-AUC = 0,662 (baseline: 0,000 e 0,496; Regressão Logística: 0,457 e 0,630). O K-Means (`k = 3`, silhueta = 0,399) complementa: consórcios, 45,1% fora do Sudeste; laboratórios únicos, 29,0%.
- **Resultado em linguagem leiga:** Sem olhar universidade ou estado, o modelo compara pares de artigos (um com autor de fora do Sudeste, outro sem) e acerta qual é qual em **2 de cada 3 pares (66,2%)**, contra 49,6% do acaso. Quando sinaliza um artigo, acerta **52,1%** e captura **48,4%** dos artigos de fora do Sudeste. Sinais mais fortes: concentração de autores em uma instituição (+3,5 p.p. na AUC) e extensão do artigo (+2,3 p.p.), ambos ligados ao Sudeste; colaboração multi-institucional (+1,1 p.p.), número de instituições (+1,0 p.p.) e tema Educação (+1,0 p.p.), ligados a fora do Sudeste.
- **Limitações:**
  1. **Associação não é causalidade:** importância no modelo não prova que incentivar parcerias aumentará a produção regional.
  2. **Poder preditivo moderado (ROC-AUC = 0,662):** financiamento, pós-graduação e cidade-sede não estão na base.
  3. **Apenas artigos aceitos:** não separa baixa submissão de menor aprovação.
  4. **Temas por regras e amostras pequenas:** 92% de acerto (46/50) na validação cega; Norte (24 artigos), Centro-Oeste (20) e Sul (14) são pequenos.

## 5. Contribuições individuais
Todos verificaram e limparam os dados e construíram juntos o storytelling.

| Membro | O que fez |
|---|---|
| Guilherme da Silva Pereira | Desenvolveu a análise exploratória (`01_eda.ipynb`). |
| Luiggy Augusto Lima Alves | Desenvolveu o `02_modelagem.ipynb` (baseline, dois modelos e agrupamento). Fez, com Mariana, slides, animações e artes do vídeo, e **narrou o vídeo**. |
| Mariana Ramos André Simões | Avaliou o pipeline e os resultados do `02_modelagem.ipynb`, com Vithor. Fez slides, animações e artes do vídeo, com Luiggy. |
| Vithor Júnior da Encarnação Vitório | Avaliou o pipeline e os resultados do `02_modelagem.ipynb`, com Mariana. Desenvolveu a documentação e o `relatorio.md`. |

**Narração do vídeo:** Luiggy Augusto Lima Alves