# Storytelling com dados — Grupo [XX]

## 1. Identificação
- **Membros:**
  * Guilherme da Silva Pereira
  * Luiggy Augusto Lima Alves
  * Mariana Ramos André Simões
  * Vithor Júnior da Encarnação Vitório
- **Tema da base:** Produção científica brasileira em Análise de Redes Sociais — Anais do BraSNAM (2012–2026, 378 artigos válidos e 1.398 autorias).
- **Houve ampliação da base?** Não. Utilizamos integralmente a base coletada na Fase 1 (`artigos.csv`, `autores.csv`, textos completos em `data/raw/txt/` e `validacao_temas_manual.csv`), derivando apenas variáveis internas dos próprios textos completos (extensão em palavras e idioma do título).
- **Link do vídeo (não listado):** [Inserir link do YouTube não listado após a gravação]

## 2. Pergunta, persona e Big Idea
- **Pergunta norteadora:** Quais características de um artigo do BraSNAM — como colaboração entre instituições, tema de pesquisa e tamanho da equipe — estão associadas à participação de pesquisadores de regiões menos representadas (fora do Sudeste)?
- **Persona:** **Helena**, coordenadora do BraSNAM. Ela quer que o evento seja de fato nacional, com pesquisas de todas as regiões do país, e precisa decidir onde concentrar os esforços da comissão organizadora: divulgação, convites, apoio a participantes e incentivo a colaborações.
- **Big Idea (uma frase):** Em 15 anos, o BraSNAM ficou mais concentrado no Sudeste, mas a colaboração entre instituições e a ampliação de temas como Educação e Sociedade — além de integrar equipes fora do eixo MG–RJ–SP nos temas em alta (Política e Saúde) — são os sinais mais fortemente associados à participação de outras regiões, indicando a Helena onde focar os esforços da coordenação.
- **ABT:**
  - **E** em 15 edições do BraSNAM (2012–2026), foram publicados 378 artigos de todas as regiões do país sobre análise de redes sociais e mineração de dados;
  - **MAS** em vez de se nacionalizar, o evento concentrou-se ainda mais — o Sudeste saltou de 56,9% para 76,3% das autorias, 5 estados nunca publicaram e apenas 1 em cada 3 artigos (33,3%) inclui pesquisadores de fora do Sudeste;
  - **PORTANTO** um modelo supervisionado que separa artigos com e sem participação fora do Sudeste a partir de colaboração, estrutura de equipe e temas mostra a Helena quais alavancas priorizar para descentralizar o evento.

## 3. Storyboard

| # | Tempo | Ato | O que é dito (resumo) | Gráfico | Origem |
|---|---|---|---|---|---|
| 1 | 0:00–0:30 | Gancho | Apresenta o dilema de Helena: o BraSNAM tem "Brasil" no nome, mas em 15 anos o Sudeste saltou de 57% para 76% das autorias. | `fig01_concentracao_sudeste.png` | `01_eda.ipynb` (célula 13) e `02_modelagem.ipynb` (célula 13) |
| 2 | 0:30–1:20 | Contexto | Mostra o retrato dos 378 artigos: apenas 1 em cada 3 (33,3%) tem autor de fora do Sudeste; 64% são exclusivos do Sudeste; 5 estados (AP, RO, RR, RN, SE) nunca publicaram. | `fig02_desigualdade_regioes.png` | `01_eda.ipynb` (células 10 e 16) e `02_modelagem.ipynb` (célula 13) |
| 3 | 1:20–2:00 | Contexto / Ponte | Contrasta artigos de instituição única (71% da base) com colaborações: com 3+ instituições, a presença fora do Sudeste mais que dobra (de 27% para 63%). | `fig03_colaboracao_instituicoes.png` | `01_eda.ipynb` (célula 23) e `02_modelagem.ipynb` (célula 13) |
| 4 | 2:00–2:45 | Tensão | Revela o "MAS" temático: os temas que mais cresceram recentemente (Política e Saúde) têm só 25%–26% de presença fora do Sudeste, enquanto Educação chega a 67%. | `fig04_temas_e_concentracao.png` | `01_eda.ipynb` (célula 26) e `02_modelagem.ipynb` (célula 13) |
| 5 | 2:45–3:30 | Resolução (Modelo) | Explica o teste com o modelo Random Forest sem usar nenhum dado geográfico: supera o chute de referência (ROC-AUC 66,3% vs. 49,6%; F1 50,4% vs. 0%). | `fig05_comparacao_modelos.png` | `02_modelagem.ipynb` (células 6, 8 e 13) |
| 6 | 3:30–4:15 | Resolução (Fatores) | Mostra o que mais pesa no modelo (e a direção): equipes grandes concentradas em 1 laboratório puxam para o Sudeste; colaboração multi-institucional e tema Educação puxam para fora. | `fig06_fatores_importancia.png` | `02_modelagem.ipynb` (células 11 e 13) |
| 7 | 4:15–5:00 | Desfecho | Traduz em 3 ações concretas para Helena (incentivo a coautorias interinstitucionais, chamadas/convites fora do Sudeste nos temas em alta e atenção aos 5 estados ausentes) e explicita as limitações (associação ≠ causa, base só de aceitos, fatores externos). | `fig06_fatores_importancia.png` (resumo) | `02_modelagem.ipynb` (seções 7 e 8) |

## 4. Resultado e limitações
- **Modelo que foi para o vídeo e por quê:** **Random Forest (150 árvores, profundidade máxima 4, pesos balanceados)**, avaliado em validação cruzada estratificada (5 folds, `seed = 42`) dentro de um `Pipeline` sem vazamento. Ele superou tanto o baseline majoritário quanto a Regressão Logística nas métricas adequadas a classes desbalanceadas (**F1-score = 0,504** e **ROC-AUC = 0,663**, contra F1 = 0,000 / ROC-AUC = 0,496 do baseline e F1 = 0,452 / ROC-AUC = 0,633 da Regressão Logística). A Regressão Logística e o agrupamento K-Means (`k = 3`, silhueta = 0,401) complementam a interpretação mostrando a direção de cada efeito e confirmando que consórcios colaborativos têm 45,1% de presença fora do Sudeste (vs. 29,0% em laboratórios únicos em português).
- **Resultado em linguagem leiga (mesmos números do notebook):** Sem olhar o nome de nenhuma universidade ou estado, o Random Forest compara pares de artigos (um com autor fora do Sudeste e outro sem) e ordena corretamente cerca de **2 em cada 3 pares (66,3%)**, contra 49,6% do modelo de referência. Quando sinaliza um artigo como provável de ter participação fora do Sudeste, acerta **52,6%** (precisão) e captura **48,4%** de todos os artigos fora do Sudeste (recall), atingindo acurácia global de **68,3%**. Os sinais mais fortes são a concentração de autores em uma única instituição (+3,4 p.p. na AUC, associado ao Sudeste), extensão do artigo (+2,3 p.p., Sudeste), colaboração multi-institucional (+2,1 p.p., fora do Sudeste), número de instituições (+0,8 p.p., fora do Sudeste) e o tema Educação (+0,8 p.p., fora do Sudeste).
- **Limitações:**
  1. **Associação não é causalidade:** A importância no modelo não prova que incentivar parcerias sozinho aumentará a produção regional.
  2. **Poder preditivo moderado (ROC-AUC = 0,663):** Fatores ausentes na base — como financiamento, densidade de programas de pós-graduação e cidade-sede de cada edição do CSBC/BraSNAM — também pesam na participação regional.
  3. **Apenas artigos aceitos:** Os anais não contêm rejeitados, impedindo separar baixa submissão de menor taxa de aprovação.
  4. **Classificação temática por regras e amostras pequenas:** A regra temática acertou 92% (46/50) na validação cega final; Norte (24 artigos), Centro-Oeste (20) e Sul (14) possuem volumes pequenos.

## 5. Contribuições individuais

| Membro | O que fez |
|---|---|
| [Nome 1] | [Ex.: Padronização de instituições, tratamento da base, seções 1–5 do `01_eda.ipynb` e atualização do `dataset_card.md`] |
| [Nome 2] | [Ex.: Análise bivariada/tensão no `01_eda.ipynb`, agrupamento K-Means e implementação dos modelos supervisionados no `02_modelagem.ipynb`] |
| [Nome 3] | [Ex.: Análise de erros, importância por permutação, geração dos 6 gráficos do vídeo em `figures/`, redação do `relatorio.md` e roteiro/edição do vídeo] |

**Narração do vídeo:** [Nome do membro narrador]
