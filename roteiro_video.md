# Roteiro do Vídeo: Como descentralizar a pesquisa no BraSNAM?

- **Duração alvo:** cerca de 5 minutos (aproximadamente 680 palavras faladas em ritmo natural de ~135 palavras/min)
- **Estrutura:** 12 slides cobrindo integralmente os 4 atos da especificação (Contexto, Tensão, Resolução com modelo supervisionado e Desfecho com ações e limitações)
- **Público / Persona:** Helena, coordenadora da próxima edição do BraSNAM (perfil não técnico em ciência de dados; tempo e orçamento limitados na comissão organizadora; precisa decidir onde investir esforços de divulgação, convites, bolsas e chamadas colaborativas para tornar o evento realmente nacional)
- **Visuais:** Todos os 8 gráficos limpos gerados em `notebooks/02_modelagem.ipynb` (célula 13) e salvos em `figures/`, combinados com slides curtos de apoio (sem código, sem tabelas cruas e sem nomes de autores individuais)
- **Áudio:** Apenas 1 narrador (câmera opcional no canto); música de fundo opcional somente livre de direitos (ex.: Biblioteca de Áudio do YouTube); legendas recomendadas.

---

## Slide 1: Abertura (`0:00 a 0:08`)

**Tela:** Slide de título limpo: *"Como descentralizar a pesquisa no BraSNAM?"* com subtítulo *"Evidências de 15 edições (2012 a 2026)"*.

**Narração:**
> Olá! Seja bem-vindo ao vídeo da nossa equipe sobre a distribuição regional da pesquisa no BraSNAM e como ajudar a tornar o evento mais nacional.

---

## Slide 2: O que é o BraSNAM? (`0:08 a 0:30`)

**Tela:** 3 tópicos curtos de contexto:
- Workshop Brasileiro de Análise e Mineração de Redes Sociais (SBC).
- 15 edições reunindo pesquisadores sobre política, saúde, desinformação, educação e ciência.
- Suposição natural: com "Brasil" no nome, o evento deveria estar cada vez mais espalhado pelo país.

**Narração:**
> Antes dos números, um pouco de contexto. O BraSNAM é o Workshop Brasileiro de Análise e Mineração de Redes Sociais, um evento anual da Sociedade Brasileira de Computação que há quinze edições reúne quem estuda redes sociais no país. A suposição natural é que, com "Brasil" no nome, ele estivesse ficando cada vez mais distribuído por todas as regiões.

---

## Slide 3: Quem Decide, Pergunta e Dados (`0:30 a 1:12`)

**Tela:** 4 blocos visuais curtos (sem texto corrido):
- **A Persona (Helena):** Coordenadora da próxima edição do BraSNAM. Tem tempo e orçamento limitados e quer atrair pesquisas de todo o país.
- **Pergunta Central:** Quais características de um artigo estão ligadas à participação de fora do Sudeste?
- **Dados Analisados:** 378 artigos válidos, 1.398 autorias, 118 instituições (2012 a 2026, SBC OpenLib).
- **O que está em jogo:** Decidir onde focar divulgação, convites, bolsas e incentivo a parcerias.

**Narração:**
> Pensamos nessa história para a Helena, coordenadora da próxima edição do BraSNAM. Ela quer que o evento seja de fato nacional, mas a comissão organizadora tem tempo e orçamento limitados. Helena precisa escolher bem onde investir energia: divulgação, convites, bolsas ou incentivo a parcerias. Para ajudar nessa decisão, fizemos uma pergunta direta: quais características de um artigo do BraSNAM estão ligadas à participação de fora do Sudeste? Analisamos 378 artigos válidos, 1.398 autorias e 118 instituições entre 2012 e 2026.

---

## Slide 4: Hipótese Inicial (`1:12 a 1:24`)

**Tela:** Cartão limpo com a hipótese:
- *"Com 15 edições e expansão das universidades no país, a participação fora do Sudeste deve ter crescido."*
- O que esperávamos: Sudeste menos dominante e outras regiões ganhando espaço.

**Narração:**
> Nossa hipótese inicial era simples: com o crescimento da computação no Brasil nesses quinze anos, esperávamos ver as outras regiões ganhando espaço e o Sudeste perdendo concentração.

---

## Slide 5: Primeira Descoberta (`1:24 a 1:46`)

**Tela:** `figures/fig01_concentracao_sudeste.png` (linha laranja do Sudeste subindo de 57% para 76%)

**Narração:**
> Quando montamos o primeiro gráfico, veio a surpresa: aconteceu o oposto. O BraSNAM ficou mais concentrado. As autorias do Sudeste saltaram de 57% nos primeiros cinco anos para 76% nas edições recentes, enquanto o Nordeste caiu pela metade, de 29% para 14%.

---

## Slide 6: Confirmando o Resultado (`1:46 a 2:12`)

**Tela:** `figures/fig02_desigualdade_regioes.png`

**Narração:**
> Por artigo, esse quadro se confirma. Sessenta e quatro por cento são feitos só no Sudeste, liderados por Minas Gerais, Rio de Janeiro e São Paulo. Apenas um em cada três, 33%, inclui algum autor de fora. Exclusivamente do Norte, Centro-Oeste e Sul ficam apenas 3% a 4% cada, e cinco estados nunca publicaram: Amapá, Rondônia, Roraima, Rio Grande do Norte e Sergipe.

---

## Slide 7: Primeira Pista: Parcerias entre Instituições (`2:12 a 2:42`)

**Tela:** `figures/fig03_colaboracao_instituicoes.png`

**Narração:**
> Fomos então investigar o que diferencia os artigos com presença fora do Sudeste. Setenta e um por cento nascem em uma única instituição, onde só 27% incluem outras regiões. Com duas instituições, sobe para 44%. Com três ou mais, chega a 63%, mais que o dobro. Um agrupamento automático confirmou a tendência: laboratórios únicos têm 29% fora do Sudeste, contra 45% em consórcios colaborativos.

---

## Slide 8: Segunda Pista: A Tensão dos Temas (`2:42 a 3:10`)

**Tela:** `figures/fig04a_temas_brasnam.png`, `figures/fig04b_temas_sudeste.png` e `figures/fig04c_temas_fora_sudeste.png` em sequência

**Narração:**
> Por fim, buscamos entender se o tema possui alguma relação com a autoria dos artigos. No BraSNAM como um todo, além de métodos sem tema aplicado, lideram Ciência, Política, Sociedade, Saúde e Cultura. Mas, quando separamos por região, o contraste aparece: no Sudeste, Política e Saúde ganham mais peso, enquanto Educação cai lá para baixo, com apenas 2,7%. Já fora do Sudeste acontece o oposto: Sociedade e Educação sobem ao topo, com Educação chegando a 9,5%, enquanto Saúde e Desinformação recuam. Ou seja, tanto a colaboração quanto o tema carregam pistas claras de onde vêm as pesquisas.

---

## Slide 9: Testando Tudo Junto com Modelos (`3:10 a 3:50`)

**Tela:** `figures/fig05_comparacao_modelos.png`

**Narração:**
> Para responder de forma rigorosa à pergunta de Helena, treinamos dois modelos de aprendizado de máquina juntando colaboração, equipe, formato e tema, sem mostrar nenhum dado geográfico: nada de estado, região ou universidade. Sempre testamos em artigos que o modelo não tinha visto antes, para poder confiar no resultado. Comparamos Regressão Logística e Random Forest contra um chute na maioria, que acerta 67% no geral mas zera ao buscar outras regiões. O Random Forest venceu: comparando pares de artigos, ele acerta qual tem presença fora do Sudeste em cerca de dois a cada três pares, 66,2%. Quando sinaliza um artigo, acerta pouco mais da metade, 52%, capturando quase metade de todos os trabalhos fora do Sudeste.

---

## Slide 10: O que Mais Pesa e Onde o Modelo Erra (`3:50 a 4:16`)

**Tela:** `figures/fig06_fatores_importancia.png`

**Narração:**
> E o que mais pesou? Puxando para o Sudeste, equipes grandes e artigos longos de um único laboratório. Na direção oposta, o maior sinal fora do Sudeste é a colaboração entre várias instituições, seguida por Educação e Sociedade e cidades. Até os erros fazem sentido: duas universidades do Sudeste publicando juntas, ou um grupo forte do Nordeste ou do Norte publicando sozinho.

---

## Slide 11: Por que Isso Importa? Ações para Helena (`4:16 a 4:40`)

**Tela:** 3 frentes práticas curtas para Helena:
1. **Estimular redes entre instituições** (painéis integrados, desafios com bases abertas, trilhas conjuntas).
2. **Convidar grupos fora do Sudeste nos temas em alta** (Política, Saúde e Desinformação), sem abandonar Educação e Sociedade.
3. **Buscar ativamente os 5 estados ausentes** (divulgação direta, editais e bolsas).

**Narração:**
> Com tempo e orçamento limitados, onde Helena deve focar primeiro? Em três frentes diretas. Primeiro, incentivar redes entre instituições, com painéis integrados e desafios com bases abertas. Segundo, levar convites ativos para fora do Sudeste nos temas em alta, como Política, Saúde e Desinformação, sem deixar Educação e Sociedade perderem espaço. E terceiro, buscar diretamente pesquisadores dos cinco estados ausentes com divulgação dirigida e bolsas.

---

## Slide 12: Limitações, Próximos Passos e Resumo Final (`4:40 a 5:05`)

**Tela:** Dois blocos limpos (Cautela/Próximos Passos + 3 pontos de Resumo Final):
- **Cautela e próximos passos:** associação não é causalidade; ampliar com cidade-sede, financiamento e artigos não aceitos.
- **Resumo final:**
  1. Em 15 anos, o BraSNAM ficou mais concentrado no Sudeste.
  2. Colaboração entre instituições e temas como Educação concentram o maior sinal fora do Sudeste.
  3. Nacionalizar o evento exige construir pontes ativas, não só esperar submissões isoladas.

**Narração:**
> Tudo com um cuidado importante: associação não é causalidade. Como próximos passos, vale incluir cidade-sede de cada edição, financiamento e artigos submetidos que não foram aceitos. Em resumo: em quinze anos o BraSNAM ficou mais concentrado no Sudeste, o modelo confirma sem ver geografia que colaboração e diversidade temática são os sinais mais fortes de descentralização, e o caminho para Helena é construir pontes ativas entre instituições. Obrigado por assistir e até a próxima!

---

## Checklist rápido antes de subir no YouTube
- [ ] Conferir que **nenhum trecho de código ou tabela crua** aparece na tela.
- [ ] Usar apenas os 8 gráficos limpos de `figures/` e slides com tópicos curtos (sem nomes de autores individuais).
- [ ] Revisar se a duração ficou próxima de 5 minutos (4:30 a 5:30).
- [ ] Publicar como **Não listado** no YouTube e colar o link na Seção 1 do `relatorio.md`.
- [ ] Ativar/revisar legendas em português.
