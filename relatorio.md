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
| 1 | 0:00–0:30 | Abertura / Contexto | Apresenta o BraSNAM (15 edições da SBC sobre redes sociais) e a suposição natural de que o evento teria se espalhado pelo país. | Slides de título e contexto | `01_eda.ipynb` (seções 1–3) |
| 2 | 0:30–1:24 | Contexto (Persona e Hipótese) | Apresenta Helena (coordenadora com tempo/orçamento limitados), a pergunta central, os dados (378 artigos, 1.398 autorias, 118 instituições) e a hipótese inicial. | Slides de enquadramento e hipótese | `01_eda.ipynb` (células 0, 3–8) |
| 3 | 1:24–1:46 | Tensão (Quebra) | Revela a surpresa: em vez de descentralizar, o Sudeste saltou de 57% para 76% das autorias e o Nordeste caiu de 29% para 14%. | `fig01_concentracao_sudeste.png` | `01_eda.ipynb` (célula 13) e `02_modelagem.ipynb` (célula 13) |
| 4 | 1:46–2:12 | Contexto (Confirmação) | Confirma por artigo: 64% são exclusivos do Sudeste, apenas 1 em cada 3 (33%) tem autor de fora e 5 estados (AP, RO, RR, RN, SE) nunca publicaram. | `fig02_desigualdade_regioes.png` | `01_eda.ipynb` (células 10 e 16) e `02_modelagem.ipynb` (célula 13) |
| 5 | 2:12–2:42 | Contexto / Ponte | Contrasta instituição única (71% da base; 27% fora SE) com 2 (44%) e 3+ instituições (63%); reforça com agrupamento K-Means (29% vs. 45%). | `fig03_colaboracao_instituicoes.png` | `01_eda.ipynb` (célula 23) e `02_modelagem.ipynb` (células 3 e 13) |
| 6 | 2:42–3:10 | Tensão (Temas) | Contrasta os temas mais presentes no BraSNAM (Métodos 29,4%, Ciência 14,0%, Política 11,4%, Sociedade 9,8%, Saúde 8,5% e Cultura 8,2%), no Sudeste (Política 13,5% e Saúde 9,2% ganham peso, enquanto Educação cai à base com 2,7%) e fora do Sudeste (Sociedade 11,1% e Educação 9,5% sobem ao topo, enquanto Saúde 6,3% e Desinformação 1,6% recuam; validação manual 92%), fechando que colaboração e tema carregam pistas claras de onde vêm as pesquisas. | `fig04a_temas_brasnam.png`, `fig04b_temas_sudeste.png` e `fig04c_temas_fora_sudeste.png` | `01_eda.ipynb` (células 7, 19 e 26) e `02_modelagem.ipynb` (célula 13) |
| 7 | 3:10–3:50 | Resolução (Modelo) | Explica o teste com Random Forest e Regressão Logística em dados não vistos, sem nenhuma informação geográfica (ROC-AUC 66,2%, F1 50,2%, acerta 52% e captura 48% vs. 0% do baseline). | `fig05_comparacao_modelos.png` | `02_modelagem.ipynb` (células 6, 8 e 13) |
| 8 | 3:50–4:16 | Resolução (Fatores e Erros) | Mostra o que mais pesa e a direção (labs grandes/longos puxam ao Sudeste; multi-instituição e Educação puxam fora) e explica por que os erros fazem sentido. | `fig06_fatores_importancia.png` | `02_modelagem.ipynb` (células 8, 11 e 13) |
| 9 | 4:16–5:05 | Desfecho | Traduz em 3 frentes práticas para Helena (redes interinstitucionais, convites nos temas em alta sem abandonar Educação/Sociedade e busca ativa nos 5 estados ausentes), explicita limitações (associação ≠ causa, cidade-sede, financiamento, rejeitados) e fecha com o resumo da Big Idea. | Cartões limpos de ações e resumo | `02_modelagem.ipynb` (seções 7 e 8) |

## 4. Resultado e limitações
- **Modelo que foi para o vídeo e por quê:** **Random Forest (150 árvores, profundidade máxima 4, pesos balanceados)**, avaliado em validação cruzada estratificada (5 folds, `seed = 42`) dentro de um `Pipeline` sem vazamento. Ele superou tanto o baseline majoritário quanto a Regressão Logística nas métricas adequadas a classes desbalanceadas (**F1-score = 0,502** e **ROC-AUC = 0,662**, contra F1 = 0,000 / ROC-AUC = 0,496 do baseline e F1 = 0,457 / ROC-AUC = 0,630 da Regressão Logística). A Regressão Logística e o agrupamento K-Means (`k = 3`, silhueta = 0,399) complementam a interpretação mostrando a direção de cada efeito e confirmando que consórcios colaborativos têm 45,1% de presença fora do Sudeste (vs. 29,0% em laboratórios únicos em português).
- **Resultado em linguagem leiga (mesmos números do notebook):** Sem olhar o nome de nenhuma universidade ou estado, o Random Forest compara pares de artigos (um com autor fora do Sudeste e outro sem) e ordena corretamente cerca de **2 em cada 3 pares (66,2%)**, contra 49,6% do modelo de referência. Quando sinaliza um artigo como provável de ter participação fora do Sudeste, acerta **52,1%** (precisão) e captura **48,4%** de todos os artigos fora do Sudeste (recall), atingindo acurácia global de **68,0%**. Os sinais mais fortes são a concentração de autores em uma única instituição (+3,5 p.p. na AUC, associado ao Sudeste), extensão do artigo (+2,3 p.p., Sudeste), colaboração multi-institucional (+1,1 p.p., fora do Sudeste), número de instituições (+1,0 p.p., fora do Sudeste) e o tema Educação (+1,0 p.p., fora do Sudeste).
- **Limitações:**
  1. **Associação não é causalidade:** A importância no modelo não prova que incentivar parcerias sozinho aumentará a produção regional.
  2. **Poder preditivo moderado (ROC-AUC = 0,662):** Fatores ausentes na base — como financiamento, densidade de programas de pós-graduação e cidade-sede de cada edição do CSBC/BraSNAM — também pesam na participação regional.
  3. **Apenas artigos aceitos:** Os anais não contêm rejeitados, impedindo separar baixa submissão de menor taxa de aprovação.
  4. **Classificação temática por regras e amostras pequenas:** A regra temática acertou 92% (46/50) na validação cega final; Norte (24 artigos), Centro-Oeste (20) e Sul (14) possuem volumes pequenos.

## 5. Contribuições individuais

| Membro | O que fez |
|---|---|
| [Nome 1] | [Ex.: Padronização de instituições, tratamento da base, seções 1–5 do `01_eda.ipynb` e atualização do `dataset_card.md`] |
| [Nome 2] | [Ex.: Análise bivariada/tensão no `01_eda.ipynb`, agrupamento K-Means e implementação dos modelos supervisionados no `02_modelagem.ipynb`] |
| [Nome 3] | [Ex.: Análise de erros, importância por permutação, geração dos 8 gráficos do vídeo em `figures/`, redação do `relatorio.md` e roteiro/edição do vídeo] |

**Narração do vídeo:** [Nome do membro narrador]
