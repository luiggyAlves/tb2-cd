# Dataset Card — Base BraSNAM (2012–2026)

## 1. Visão geral
- **Nome da base:** Anais do BraSNAM (Brazilian Workshop on Social Network Analysis and Mining) — edições 2012 a 2026.
- **Tema:** Produção científica brasileira em Análise de Redes Sociais e Mineração de Dados (artigos publicados, autoria, afiliação institucional, distribuição geográfica e textos completos).
- **Ampliação nesta fase:** Não houve ampliação externa da base. Foram utilizadas apenas variáveis derivadas dos textos integrais (`data/raw/txt/`) e das tabelas já coletadas na fase anterior.
- **Unidade de análise:** Artigo publicado (`artigos.csv`, 380 registros brutos; 378 artigos válidos após remoção de 2 itens de expediente/prefácio) e autoria individual (`autores.csv`, 1.402 registros brutos; 1.398 autorias válidas).

## 2. Arquivos em `data/raw/` e `data/processed/`
| Arquivo | Pasta | Registros | Descrição |
|---|---|---:|---|
| `artigos.csv` | `data/raw/` | 380 | Metadados dos trabalhos (`id_artigo`, `titulo`, `ano`). |
| `autores.csv` | `data/raw/` | 1.402 | Autores e afiliações (`id_artigo`, `ordem`, `posicao`, `autor`, `instituicao`, `regiao`, `municipio`, `uf`). |
| `txt/<ano>/<id>.txt` | `data/raw/` | 380 | Texto integral extraído dos PDFs dos anais (2012–2026). |
| `validacao_temas_manual.csv` | `data/raw/` | 150 | Amostras anotadas manualmente (`1_ajuste`, `2_ajuste`, `3_final`) para validar a classificação temática por regras. |
| `artigos_tratados.csv` | `data/processed/` | 378 | Artigos válidos com temas, colaboração, participação regional e variáveis textuais. |
| `autores_tratados.csv` | `data/processed/` | 1.398 | Autorias válidas com instituição padronizada e região consolidada. |
| `base_modelagem.csv` | `data/processed/` | 378 | Matriz pronta para modelagem supervisionada e agrupamento (`tem_fora_sudeste` + 16 features sem vazamento). |
| `instituicoes_padronizadas.csv` | `data/processed/` | 261 | Tabela de mapeamento de grafias brutas para siglas institucionais padronizadas. |

## 3. Variáveis-chave criadas no tratamento
- **Alvo (`tem_fora_sudeste`):** Variável binária (`1` = artigo possui ao menos um autor afiliado ao Norte, Nordeste, Centro-Oeste ou Sul; `0` = sem participação dessas regiões). Prevalência: 126 positivos (33,3%) e 252 negativos (66,7%).
- **Estrutura de colaboração e equipe:** `n_instituicoes` (instituições distintas padronizadas), `multi_instituicao` (`1` se >1 instituição), `n_autores` (tamanho da equipe), `autores_por_inst` (média de autores por instituição).
- **Características editoriais:** `ano`, `em_ingles` (idioma do título), `n_palavras_txt` (extensão do texto completo).
- **Temas de pesquisa:** 10 grandes temas atribuídos por regras léxicas sobre título e resumo (validados manualmente em amostra cega final de 50 artigos com 92% de acerto no tema principal).

## 4. Limitações conhecidas e ética
- **Apenas artigos aceitos:** Os anais não contêm artigos submetidos e rejeitados; portanto, a base não separa baixa submissão de menor taxa de aprovação por região.
- **Pequeno volume em regiões específicas:** Norte (24 artigos), Centro-Oeste (20) e Sul (14) possuem amostras pequenas; pequenas variações absolutas alteram percentuais.
- **Dados públicos acadêmicos:** Metadados e textos provêm de anais científicos públicos (SBC OpenLib / BraSNAM). Nomes de autores individuais não são expostos no vídeo ou em visualizações voltadas à persona.
