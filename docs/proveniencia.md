# Log de Proveniência — Base BraSNAM (2012–2026)

## 1. Origem da coleta (Fase 1)
- **Fonte primária:** Anais públicos do BraSNAM (Brazilian Workshop on Social Network Analysis and Mining), edições de 2012 a 2026, disponibilizados pela Sociedade Brasileira de Computação (SBC OpenLib).
- **Arquivos brutos preservados em `data/raw/`:**
  - `artigos.csv` (380 registros: `id_artigo`, `titulo`, `ano`).
  - `autores.csv` (1.402 registros de autoria com afiliação, município, UF e região).
  - `txt/2012..2026/*.txt` (380 arquivos de texto extraídos dos artigos completos).
  - `validacao_temas_manual.csv` (150 artigos anotados manualmente pelo grupo em 3 rodadas de validação: `1_ajuste`, `2_ajuste` e `3_final`).

## 2. Registro de ampliação (Fase 2 — Storytelling com dados)
- **Houve ampliação externa da base?** Não.
- **Enriquecimento interno (derivado dos dados brutos já coletados):**
  - Extração de extensão do artigo (`n_palavras_txt`) a partir dos arquivos `data/raw/txt/<ano>/<id>.txt`.
  - Detecção de idioma do título (`em_ingles`) por heurística léxica sobre `titulo`.
  - Construção da variável-alvo `tem_fora_sudeste` e das métricas de estrutura de equipe (`n_instituicoes`, `n_autores`, `autores_por_inst`) a partir de `autores.csv` padronizado.

## 3. Linhagem de processamento
1. `notebooks/01_eda.ipynb` lê exclusivamente `../data/raw/` (caminhos relativos).
2. Remove 2 registros que não são artigos científicos (`id_artigo` 6758 e 9885 — prefácio/expediente), resultando em 378 artigos e 1.398 autorias.
3. Padroniza nomes de instituições via regras explícitas + desambiguação por município/UF para Institutos Federais e consolida `regiao_ok`.
4. Extrai resumos dos `.txt`, classifica os 10 temas de pesquisa e confere a precisão contra `validacao_temas_manual.csv` (46/50 acertos na amostra final = 92%).
5. Grava `../data/processed/artigos_tratados.csv`, `../data/processed/autores_tratados.csv`, `../data/processed/base_modelagem.csv` e `../data/processed/instituicoes_padronizadas.csv`.
6. `notebooks/02_modelagem.ipynb` lê exclusivamente `../data/processed/base_modelagem.csv` e `../data/processed/artigos_tratados.csv` / `autores_tratados.csv`, executa agrupamento K-Means e modelagem supervisionada sem vazamento (validação cruzada estratificada 5-fold com `seed=42`) e salva os 6 gráficos redesenhados do vídeo em `../figures/`.
