🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · **🇵🇹 Português** · [🇨🇳 简体中文](Advanced-Data-Tab-zh) · [🇵🇱 Polski](Advanced-Data-Tab-pl) · [🇭🇷 Hrvatski](Advanced-Data-Tab-hr) · [🇸🇮 Slovenščina](Advanced-Data-Tab-sl) · [🇳🇴 Norsk bokmål](Advanced-Data-Tab-nb) · [🇲🇾 Bahasa Melayu](Advanced-Data-Tab-ms) · [🇮🇳 தமிழ்](Advanced-Data-Tab-ta)

# 📜 Separador Dados avançados

Tudo o que é avançado num só sítio, em secções que se podem recolher. Nada aqui é necessário para o
corte do dia a dia — mas é aqui que vai ver quando algo correu mal, e é o que faz
um bom relatório de erro.

## Histórico de cortes e totais acumulados 🧰

Os seus cortes concluídos e os totais acumulados: área cortada, tempo gasto, cortes concluídos.

**Transfira-o.** A secção Histórico de cortes tem um **Intervalo de exportação** — Hoje, Esta semana, Últimos 30 dias, Todos, ou um de/até personalizado — com **📋 Copiar · ⬇ CSV · ⬇ TXT**. O ficheiro está organizado em três partes: os seus **totais acumulados**, **cada corte** do intervalo (data, zonas, área, %, tempo e bateria usada) e uma **repartição por zona**. As definições por zona são as suas definições de mapa **atuais**, porque o robô guarda que zonas cada corte cortou e a sua área/tempo/%, mas não as definições que usou na altura. Uma exportação grande de **Todos** lê todo o histórico na nuvem, por isso pode demorar um momento — os botões mostram um indicador de progresso e ficam desativados até o ficheiro estar pronto, por isso basta um toque.

## Diagnóstico em direto 🧰

- **Estado do motor e das lâminas** — problemas de tração e de lâminas comunicados pelo robô, em linguagem simples:
  sobreaquecimento, encravamento/resistência, sobrecorrente, preso, elevação/inclinação. A temperatura do motor e o consumo
  de corrente também estão aqui; corrente elevada significa que o motor está a lutar contra algo.
- **Computador do Toolkit** — espaço livre no disco onde estão os dados do Toolkit, em direto. Fica vermelho
  abaixo de 2 GB: no Home Assistant é o ponto em que as atualizações de add-ons deixam de ser oferecidas e a base
  de dados pode falhar. Este painel abre mesmo quando a página Armazenamento do Home Assistant não abre.
  Também indica quando a unidade está **só de leitura** (o Linux faz isso após um erro de disco — a unidade pode
  estar a falhar): nada pode então ser guardado, e os comandos para o robô continuam a sair, mas avisam que não foi guardada nenhuma cópia de segurança.
- **RTK / GPS** — qualidade da posição (Sem posição / Flutuante / RTK fixo) como veredicto do Toolkit a partir do indicador de posicionamento do robô e da leitura recente do próprio recetor RTK (uma nota diz qual decidiu quando discordam), precisão horizontal em metros, satélites seguidos por banda, relação sinal/ruído e idade dos dados de correção da base (mais baixa = mais recente e melhor).
- **Rede / rede móvel** — em que ligação está o robô, nome e sinal do Wi-Fi, sinal LTE, estado do
  cartão SIM.
- **Tudo (todos os campos descodificados)** — todos os valores que o robô envia, em bruto. Útil quando alguém lhe pede para verificar
  algo em concreto.

Passe o rato sobre o **?** junto a qualquer valor para uma explicação simples do que significa.

## 🔋 Bateria e carregamento *(v1.46, reconstruído na v1.49)*

Uma bateria faz três coisas diferentes e, até à v1.49, este registo só conseguia ver uma delas. Sabia
se o robô estava a carregar, por isso **tudo o resto era registado como parado na estação** — incluindo
cortes concluídos. Um corte que gastou 63% da bateria em duas horas aparecia como *«Na estação, sem
carregar — 99% → 36%»*, e arrastava consigo o valor do consumo em repouso.

Cortar, recarregar e estar parado na estação são agora três coisas separadas.

**Corte** — uma saída da estação, desde que a deixa até voltar, incluindo o regresso a casa
e qualquer condução por comando. Mostra o que essa saída custou: bateria gasta por hora e **quanto relvado
isso rendeu**, nas suas próprias unidades. Este último número é o que deve seguir ao longo de uma época — relvado cortado por percentagem
de bateria a diminuir é a forma como lâminas rombas, relva densa ou uma bateria envelhecida se revelam antes de o
apanharem de surpresa.

**Recarga** — um enchimento, desde a percentagem com que o robô acoplou até à carga completa, numa única linha. Um
Lymow acoplado não carrega até ao máximo e pára: desce uns pontos percentuais, volta a encher-se e
repete, muitas vezes dezenas de vezes por dia. Uma recarga real espalha-se por muitos desses ciclos, por isso são
voltados a juntar — intervalos incluídos, porque esse tempo faz parte do que demorou. Um pequeno reforço numa
bateria já cheia não conta como recarga.

**Na estação** — o consumo lento enquanto está estacionado, medido apenas a partir do tempo genuinamente passado estacionado.

Por baixo disso, o histórico completo de ligações e desligações é mantido exatamente como antes, porque é isso que
torna legível uma falha de carregamento: qualquer falha que o robô tenha comunicado nesse momento é mostrada na sua linha,
o que transforma *«erro 51 outra vez»* em *«erro 51 depois de ter estado a carregar durante quarenta minutos»*.

Abre com um resumo em linguagem simples do último dia, por exemplo:

> O corte gastou cerca de 27% da bateria por hora em 2 saídas. A recarga demorou cerca de 1,2 horas a
> repor 63%. Estacionado na estação perde cerca de 3% por hora. Uma falha foi comunicada duas vezes durante o carregamento:
> Carregamento não detetado.

As linhas registadas **antes da v1.49** ficam como estão e não contam para nenhum dos valores — não conseguem
dizer qual das duas coisas eram, e adivinhar voltaria a meter o corte no número da estação. Desligar e voltar a ligar
**Registar carregamento** inicia um registo limpo.

Uma linha por cada **mudança** do estado de carregamento, nunca uma por leitura, para que um robô estacionado durante uma semana não
encha o ficheiro. O registo está ligado por predefinição: lê dados que o robô já está a enviar, por isso não acrescenta
utilização da nuvem. Há um interruptor para parar novas linhas e um 🗑 para limpar o histórico.

## ☁️ Tráfego na nuvem 🧰 *(v2.8.1)*

Quanto o Toolkit comunica com este robô através da nuvem Lymow:

- **Mensagens enviadas na última hora.**
- **Modo** — o que está a fazer neste momento, numa só linha:
  - **A dormir** — desligado, nada é enviado, como a aplicação oficial quando está fechada; a próxima mensagem da Lymow acorda-o.
  - **Parado** — nada para recolher, nada enviado; adormece em menos de um minuto.
  - **A carregar** — a bateria é lida a cada 5 minutos para a sua notificação *Carga completa*.
  - **A cortar** — uma mensagem a cada 30 segundos (o robô envia a posição e o estado por si próprio); com um mapa
    de calor ligado, cada leitura RTK que o recetor do robô faz; só com uma proteção ligada, uma a cada 15 segundos.
  - **Esta página está aberta** — estado a cada 3 segundos, e a pintura da área cortada a cada 3 segundos enquanto corta.
  - **Sem resposta** — o robô não responde (desligado, sem sinal): uma mensagem por minuto; adormece após
    5 minutos, a menos que alguém esteja a ver.
- **Última resposta do robô** e **Ligação** — ligado, ou a dormir, e porque se mantém ligado («está previsto
  um agendamento do Toolkit», «uma proteção está à espera para retomar o corte», …).

Quando o robô está parado sem nada para recolher, o Toolkit desliga-se um minuto depois e volta a ligar-se no
momento em que a Lymow indica que o robô começou, retomou ou parou por erro, quando abre a página ou envia um comando,
antes de um agendamento do Toolkit e para a câmara. **Manter sempre ligado** (Definições → Conectividade)
mantém-no ligado, como antes. A dormir não conta como «offline» para o Home Assistant, que mantém os últimos valores.

## Registo de eventos 🧰

**Guardar durante (dias)** *(v2.9.2)*: o Registo de eventos, o Histórico de telemetria, a Bateria e carregamento e o registo RTK têm cada um uma
caixa **Guardar durante** ao lado do respetivo interruptor. Cada um guarda os seus últimos 1–365 dias (30, a menos que altere o valor); as entradas mais antigas são
removidas de hora a hora.

Um histórico datado de tudo o que teve importância. Em modo frota, **Mostrar** escolhe **Robô deste separador** ou **Todos os robôs** — os
eventos de todos os robôs numa só lista por ordem cronológica, com cada linha a começar pelo nome do robô *(v2.15.0)*; um registo
transferido tem o nome do robô cujos eventos contém.

- Cada **mudança no que o robô está a fazer** — iniciou, retomou, pausou, a regressar à base, na base,
  a carregar, carga completa, em espera, controlo remoto, a atualizar — e **quem a provocou**: a parte do
  Toolkit que enviou o comando (que botão, regra ou proteção), ou **sem ordem do Toolkit** quando
  foi a aplicação oficial, outro Toolkit na mesma conta ou o próprio robô. Um início feito pelo
  agendamento do próprio robô é identificado como tal quando o robô o reporta. *(v2.8.0)*
- As linhas de início, retoma e fim **indicam as zonas** — «2 de 5 zonas», «todas as 5 zonas» ou «zonas ainda não
  reportadas», seguido de uma linha que as nomeia quando o robô o fizer — e marcadores coloridos tornam-nas fáceis de encontrar:
  🟢 iniciado, 🟡 em pausa, 🟣 retomado.
- Cada **pausa de segurança, retoma automática e nova tentativa** — com a localização e as leituras que
  a desencadearam.
- Cada **erro e aviso comunicado pelo robô, traduzido para linguagem simples** — «Sobrecorrente
  das lâminas», «Robô preso», «Sinal RTK fraco», e assim por diante.
- **Eventos de ligação** — quedas de ligação, religações e disputa da conta («Outra aplicação está
  a usar a ligação desta conta Lymow»).
- **Mudanças de base RTK**, com os últimos 4 caracteres de cada número de série e quem a trocou.
- *(v2.8.1)* **📤 Enviado ao robô** — cada comando que o Toolkit envia, com aquilo que o enviou, para que «sem ordem
  do Toolkit» possa ser confirmado com a lista. Cada mudança no que o robô está a fazer passa a ser registada no momento
  em que acontece (não apenas as que uma verificação periódica apanhava), conduzir o robô a partir do separador Comando é
  atribuído ao Toolkit, um corte iniciado pelo próprio agendamento do robô é identificado sempre, e um início que o robô
  anuncia um momento depois recebe uma linha de seguimento.
- *(v2.8.1)* Linhas **As próprias mensagens da Lymow** (📲 «O corte começou…»), **Avisos e erros guardados** e **Cancelar
  cortes não iniciados pelo Toolkit: ligado/desligado**, e linhas **😴 Desligado da nuvem até ser necessário / ⏰ Novamente ligado à nuvem** com o motivo.

Cada linha tem a sua **data**, além da hora.

**É guardado em disco**, por isso sobrevive a um reinício, a uma atualização ou simplesmente a fechar o navegador — o
registo que lê de manhã ainda tem a noite anterior.

**Registar eventos** liga ou desliga os códigos de erro e aviso do robô; **tudo o resto é sempre
registado** — inícios, paragens, acoplamentos, os próprios comandos do Toolkit e as ações de segurança. A v2.8.0 ligou-o
uma vez para todos.
Códigos transitórios que oscilam durante o arranque (como «Tempo esgotado ao iniciar o posicionamento») são registados
com moderação para não inundarem a lista.

**📋 Copiar** apanha o que está no ecrã; **⬇️ Transferir (.txt)** guarda todo o registo gravado num ficheiro de texto —
é a coisa mais útil que pode anexar a um [relatório de erro](Reporting-Bugs-and-Security-pt).

## Registos RTK 🧰

Para localizar problemas de rádio LoRa ou de navegação GPS.

- Uma leitura em direto de **bits por segundo** e de **precisão** no cabeçalho.
- Um **gravador** opcional que regista os dados GPS e LoRa em conjunto, **uma linha por batimento**. Continua
  a gravar **sem nenhum navegador aberto**.
- Desde a **v1.48.2**, enquanto a gravação está ligada o Toolkit interroga o robô **cerca de cada 2 segundos**
  em vez dos habituais 30 quando ninguém está a ver — tão depressa quanto o robô responde. Isso importa:
  antes, o registo mostrava com que frequência *o Toolkit* perguntava e não com que frequência *o seu robô*
  comunicava, por isso um robô que comunicava depressa parecia idêntico a um que comunicava devagar. **Usa
  bastante mais dados enquanto está ligado — desligue-o quando terminar a captura.**
- Ordene-o, filtre por GNSS ou LoRa, **📋 copie-o** ou **exporte para CSV ou TXT** — a transferência corresponde
  ao separador em que estiver.
- Cada linha começa com **Robô** — a máquina que a produziu, para que os registos de várias máquinas continuem
  identificáveis — seguido de **Estado**: o que esse robô estava a fazer nesse momento (A cortar, Em pausa,
  A acoplar, A carregar, Controlo remoto e assim por diante). O estado é o contexto de que o resto da linha precisa. Uma
  posição fraca enquanto o robô está na estação debaixo do beiral é normal; os mesmos números durante
  **A cortar** são a falha que anda a perseguir. Ambas as colunas estão também nas transferências CSV e TXT, com
  o estado escrito por extenso.
- Depois a hora da amostra e as leituras: a qualidade da posição como indicador próprio do robô (**Qual. pos.**) e como veredicto do Toolkit (**Posição** — o indicador elevado por uma leitura recente do recetor RTK, o valor que a proteção de precisão avalia) lado a lado, precisão, idade das correções, débito LoRa por canal, estado da base e taxa de erro, **total de satélites e contagem por banda (L1/L2/L5)**, **relação sinal/ruído por banda**, **interferência de rádio (CW)** e **ganho do recetor (PAG)** por canal, e posição.
- Os registos que gravou **antes da v1.41.1** mostram também ambas as colunas — o estado esteve sempre a ser
  gravado, só não era apresentado. Não é preciso gravar nada de novo.

> Não sabe o que significa uma coluna? O **📖 glossário** (junto à versão no cabeçalho) define cada
> uma delas, explica todas as abreviaturas e descreve os 113 códigos de erro e aviso do robô.

Se o seu robô perde a ligação RTK de forma aleatória e vagueia, ligue o gravador e deixe-o correr —
depois exporte o intervalo em torno do incidente. Veja também o **registo de quedas** automático em
**[Mapas de calor de RTK e da ligação](RTK-and-Link-Heat-Maps-pt)**, que captura as quedas por si só sem
que esteja a ver.

## Histórico de telemetria e analisadores de campos 🧰

Um histórico contínuo dos dados do robô, mais ferramentas de investigação que analisam os dados em direto à procura de campos novos ou
desconhecidos — é assim que o Toolkit continua a crescer à medida que o firmware do robô muda.
**📋 Copiar** apanha o resultado completo da análise.

São ferramentas de observação apenas de leitura. É seguro executá-las e não alteram nada no
robô.

## O que enviar com um relatório de erro

1. A sua **versão** (mostrada no cabeçalho).
2. O **Registo de eventos** — **⬇️ Transferir (.txt)** — cobrindo a hora em que correu mal.
3. O que esperava vs o que aconteceu, e a hora a que aconteceu.
4. Se estiver relacionado com RTK/ligação: uma **exportação do registo RTK**.

> ⚠️ **Antes de colar em qualquer sítio público:** estas exportações podem conter as suas **coordenadas GPS**,
> que são a localização da sua propriedade. Não cole dados em bruto de mapa ou de posição num
> problema público. Consulte **[Comunicar erros e problemas de segurança](Reporting-Bugs-and-Security-pt)**.
