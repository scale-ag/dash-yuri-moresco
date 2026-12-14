# Dr. Yuri Moresco | Agência Scale

Painel público em https://scale-ag.github.io/dash-yuri-moresco/ com histórico desde 01/09/2026. Repositório scale-ag/dash-yuri-moresco, branch main. Consulte o horário de cada fonte e trate hoje como parcial.

## Fontes e regras

- Visão geral, Captação WhatsApp e Seguidores usam somente a Meta 3108813446079323, BM 102601894775417. Em config/dashboard.json mantenha conta, fuso, atribuição do conjunto por impressão e fator de imposto opcional 1,1385 aplicado uma vez. Gastos originais em centavos.
- src/web/shared/model.js classifica por destino do conjunto. WHATSAPP usa onsite_conversion.messaging_conversation_started_7d. INSTAGRAM_PROFILE com indicação de seguidores no nome usa instagram_profile_follow. Cliques e visitas ao perfil têm outras definições. Destinos ambíguos ficam no geral para revisão. Exceções por ID em campaigns exigem expected_destination compatível.
- Google Ads em google.html usa config/google.json, conta Carol Moresco 9640292280, API v25, BRL e America/Sao_Paulo. As cinco campanhas com entrega conferidas até 12/12/2026 levavam a yurimoresco.com.br. Novas campanhas entram por conta. Monitorar domínio se a conta passar a ser compartilhada. Usar metrics.conversions, inclusive frações. A ação observada foi [Contato Whats]. CPA usa custo original dividido por conversões. Preservar inventário de palavras, presença, alvos e ações sem somá-los ao total de campanhas.

## Operação

Node 22 ou superior. Rode npm test, node scripts/build.mjs --preview e npm run preview para inspecionar a interface. Em produção, configure Pages via Actions e a variável PUBLIC_DATA_APPROVED=true depois de autorização. Em Settings → Secrets and variables → Actions, renovar META_ACCESS_TOKEN (usuário de sistema com leitura da conta) e GOOGLE_ADS_OAUTH (JSON de OAuth offline com client_id, client_secret e refresh_token). Nunca gravar valores em código, artefatos ou logs.

.github/workflows/deploy.yml executa a cada dez minutos e também sob demanda em Actions → Run workflow, main. A agenda pode atrasar. scripts/fetch-base.mjs resgata a publicação anterior, scripts/collect.mjs e scripts/collect-google.mjs reprocessam o mês corrente inteiro e no mínimo a janela de 28 dias desde a última cobertura com substituição atômica. Uma falha mantém o último arquivo válido da fonte. Sem base íntegra das duas fontes ou com ambas defasadas a publicação deve parar. Para recuperar, corrija o acesso ou reverta o commit defeituoso, execute o workflow e compare os horários de data/snapshot.json e data/google.json com os registros do Actions. Para carga completa, ignore a base incremental em execução controlada.

Interface em src/web/app.js, google.js, ui.js, charts.js e client.css. Conferir mês anterior, intervalo personalizado, imposto, hierarquia e quatro links em desktop e celular. Comparar com as duas plataformas em dias fechados.

A única origem permitida para Meta é a Marketing API com o token do usuário de sistema vinculado ao aplicativo e autorizado para a conta. Sem token, deixar a primeira coleta pendente. Não importar dados de conectores ou MCP, inclusive na prévia.

## Conferência independente

Com META_ACCESS_TOKEN disponível no ambiente protegido e a coleta já executada, rode node scripts/verify-meta.mjs. O relatório mostra por mês as diferenças entre a conta e a soma dos anúncios em dias fechados, na ordem gasto em centavos, impressões, cliques no link, seguidores e conversas. Os totais da conta consideram todos os destinos. A visão geral mostra os totais de todas as campanhas selecionadas, com a contribuição do funil ao lado. Cada custo por resultado, assim como cada aba dedicada, usa o funil correspondente.

Na revisão de 13/12/2026, o período de 01/09 a 12/12 ficou sem divergências nas cinco métricas. Entre 07 e 12/12, as duas campanhas de WhatsApp tiveram 156 conversas por R$ 774,23 brutos, a de seguidores teve 243 seguidores por R$ 120,46 e o Google registrou 72 cliques e 2 conversões por R$ 324,78. Valores históricos de conferência, sujeitos à atribuição.

## Link curto

Para compartilhar, use https://scale-ag.github.io/dryuri/ . O atalho em scale-ag/dryuri usa os módulos, estilos e dados publicados neste projeto. Se alterar a estrutura do HTML, mantenha os dois arquivos HTML do atalho compatíveis. A configuração de coleta e os segredos ficam somente no projeto principal. O módulo shared/address.js mantém os links anteriores e omite valores padrão da URL.
