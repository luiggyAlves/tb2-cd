# Roteiro do Vídeo — Como descentralizar a pesquisa no BraSNAM?

- **Duração alvo:** ~5 minutos (cerca de 680 palavras faladas em ritmo natural de ~135 palavras/min)
- **Público / Persona:** Helena, coordenadora do BraSNAM (linguagem clara, não técnica, sem código nem tabelas cruas na tela)
- **Visuais:** Todos os 6 gráficos gerados em código no `notebooks/02_modelagem.ipynb` e salvos em `figures/`
- **Áudio:** Apenas 1 narrador (câmera opcional); música de fundo opcional somente livre de direitos (ex.: Biblioteca de Áudio do YouTube); legendas recomendadas.

---

## Ato 1 — Gancho (`0:00 – 0:30`)

**Tela:** `figures/fig01_concentracao_sudeste.png` (zoom suave na linha vermelha do Sudeste subindo de 57% para 76%)

**Narração:**
> Helena, o BraSNAM carrega "Brasil" no nome e já soma quinze edições reunindo quem pesquisa redes sociais no país. Só que, quando olhamos os 378 artigos publicados entre 2012 e 2026, aparece um dado incômodo: em vez de se espalhar pelo país, o evento ficou mais concentrado. A fatia de autorias do Sudeste saltou de 57% nos primeiros cinco anos para 76% nas edições mais recentes. Se o objetivo da coordenação é tornar o BraSNAM de fato nacional, onde vale concentrar os esforços?

---

## Ato 2 — Contexto (`0:30 – 2:00`)

### Cena 2A — O retrato desigual das regiões (`0:30 – 1:20`)

**Tela:** `figures/fig02_desigualdade_regioes.png`

**Narração:**
> Para responder com evidências, analisamos todas as 1.398 autorias e padronizamos 118 instituições presentes nos anais. O retrato geral mostra o tamanho do desafio: quase dois em cada três artigos — 64% — são produzidos exclusivamente no Sudeste, liderados por Minas Gerais, Rio de Janeiro e São Paulo. Apenas um em cada três artigos, 33%, conta com pelo menos um pesquisador de fora do Sudeste. O Nordeste aparece em 20% dos trabalhos, mas caiu pela metade ao longo da última década; já Norte, Centro-Oeste e Sul ficam entre 4% e 6% cada. E cinco estados brasileiros — Amapá, Rondônia, Roraima, Rio Grande do Norte e Sergipe — nunca tiveram um único artigo publicado no evento.

### Cena 2B — O papel das parcerias entre instituições (`1:20 – 2:00`)

**Tela:** `figures/fig03_colaboracao_instituicoes.png`

**Narração:**
> Mas quando cruzamos esses dados com a forma como os artigos são feitos, surge uma pista muito forte. Setenta e um por cento dos artigos do BraSNAM nascem dentro de uma única instituição — e, nesse grupo, só 27% têm participação fora do Sudeste. Quando duas instituições colaboram, essa taxa sobe para 44%. E quando três ou mais instituições trabalham juntas, ela salta para 63% — mais que o dobro! Um agrupamento automático dos artigos confirmou esse mesmo padrão: enquanto trabalhos locais de laboratório único têm 29% de presença fora do Sudeste, os consórcios colaborativos chegam a 45%.

---

## Ato 3 — Tensão (`2:00 – 2:45`)

**Tela:** `figures/fig04_temas_e_concentracao.png`

**Narração:**
> Só que tem um segundo lado nessa história — e ele ajuda a explicar por que a concentração aumentou. Classificamos os artigos em dez grandes temas de pesquisa, conferindo a regra manualmente com 92% de acerto. O resultado surpreende: os temas que mais cresceram nos últimos anos no BraSNAM — Política e eleições, e Saúde — estão entre os mais concentrados no eixo Minas–Rio–São Paulo, com apenas 25% a 26% de participação fora do Sudeste. Já temas como Educação têm 67% de presença fora do Sudeste, mas perderam espaço nas edições recentes. Ou seja: a agenda do evento cresceu justamente onde as outras regiões estão menos presentes.

---

## Ato 4 — Resolução (`2:45 – 4:15`)

### Cena 4A — O modelo supervisionado como resposta (`2:45 – 3:30`)

**Tela:** `figures/fig05_comparacao_modelos.png`

**Narração:**
> Até aqui vimos pistas isoladas. Para saber o que realmente pesa quando colocamos tudo junto — colaboração, tamanho da equipe, formato do artigo e temas —, treinamos dois modelos de aprendizado de máquina para prever se um artigo tem participação fora do Sudeste, **sem mostrar ao modelo nenhum dado geográfico**: nem estado, nem região, nem nome da universidade.
>
> Comparamos uma Regressão Logística e uma Floresta Aleatória — o Random Forest — contra um chute simples de referência que sempre aposta na maioria. Como apenas um terço dos artigos tem participação fora do Sudeste, esse chute até acerta 67% no geral, mas falha completamente em encontrar artigos de fora do Sudeste — nota zero no equilíbrio entre acerto e cobertura. Já o Random Forest superou tanto a referência quanto a Regressão Logística: ao comparar um artigo com presença fora do Sudeste e outro só do Sudeste, ele identifica corretamente qual é qual em **cerca de 2 a cada 3 pares (66,3%)**, acertando mais da metade dos artigos que sinaliza.

### Cena 4B — O que mais pesa no modelo (`3:30 – 4:15`)

**Tela:** `figures/fig06_fatores_importancia.png`

**Narração:**
> E o que o modelo revelou como mais decisivo? Em primeiro lugar, a estrutura da equipe: laboratórios grandes e artigos longos produzidos dentro de uma única instituição puxam fortemente para a concentração no Sudeste. Na direção oposta, o sinal positivo mais forte é a **colaboração entre múltiplas instituições**, seguida pelo tema **Educação** e por **Sociedade e cidades**. Também vimos onde o modelo erra — e os erros fazem sentido: ele se confunde principalmente quando duas universidades do próprio Sudeste publicam juntas, ou quando um grupo forte do Nordeste ou do Norte publica sozinho.

---

## Ato 5 — Desfecho: Ações para Helena e Limitações (`4:15 – 5:00`)

**Tela:** `figures/fig06_fatores_importancia.png` (ou cartão limpo final com os 3 tópicos de ação + aviso de cautela)

**Narração:**
> O que Helena pode fazer com isso na prática? Três frentes claras: primeiro, **estimular redes interinstitucionais** — como painéis de integração, desafios com bases compartilhadas ou trilhas que conectem grupos de diferentes regiões. Segundo, **levar convites e divulgação ativa para fora do Sudeste nos temas em alta**, como Política, Saúde e Desinformação, sem deixar temas como Educação e Sociedade perderem espaço. E terceiro, **mapear e convidar diretamente pesquisadores dos estados hoje ausentes**, apoiando a participação em editais e bolsas de viagem.
>
> Tudo isso com uma cautela essencial: **associação não é causalidade**. Nosso modelo explica parte relevante do padrão, mas não tudo — fatores fora da base, como financiamento, cidade-sede de cada edição e artigos que foram submetidos mas não aceitos, também importam. Ainda assim, os dados mostram um caminho claro: descentralizar o BraSNAM passa menos por esperar submissões isoladas e muito mais por construir pontes entre instituições e ampliar a diversidade temática do evento.

---

## Checklist rápido antes de subir no YouTube
- [ ] Conferir que **nenhum trecho de código ou tabela crua** aparece na tela.
- [ ] Usar apenas os gráficos limpos da pasta `figures/` (sem nomes de autores individuais).
- [ ] Revisar se a duração ficou próxima de 5 minutos (4:30 a 5:30).
- [ ] Publicar como **Não listado** no YouTube e colar o link na Seção 1 do `relatorio.md`.
- [ ] Ativar/revisar legendas em português.
