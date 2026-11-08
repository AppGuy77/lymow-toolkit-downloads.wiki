🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · **🇵🇹 Português**

# ⚙️ Separador Definições

Tudo o que configura. Cada controlo aqui tem ao lado um **?** que, ao passar o rato, explica em
linguagem simples exatamente o que faz — se um valor pode ser alterado, tem ajuda.

> **As definições aplicam-se à medida que as faz**, por isso a pré-visualização do mapa atualiza-se enquanto arrasta. Isso significa que
> não tem de procurar um botão Guardar — mas também significa que abrir uma janela só para ver poderia alterar
> coisas. Por isso, todas as janelas de definições têm um botão **Cancelar** que repõe tudo exatamente
> como o encontrou, incluindo as cores do mapa e os interruptores das sobreposições. **Concluído** mantém o que alterou.

A partir da **v1.44.0** as Definições estão divididas em **secções do lado esquerdo** em vez de uma única página longa —
clique numa secção para saltar diretamente para ela. No telemóvel, as secções transformam-se numa fila de
etiquetas no topo. O Toolkit lembra-se de qual foi a última em que esteve.

## 🚜 Copiar definições para outros robôs 🧰

Copia as definições do Toolkit deste robô para **outro robô ou para todos de uma vez** — para quem tem
várias máquinas no mesmo mapa, para configurar uma e copiar em vez de repetir o trabalho.

Marque o que é copiado:

| | |
|---|---|
| **Definições de zona e de corte** | limites de precisão por zona, modos da proteção da ligação e definições de corte (altura, velocidade de corte, lâminas, padrão, espaçamento, perímetro), mais as suas definições de corte globais |
| **Segurança, proteções, bandas de calor e frescura** | todo o painel Avisos e erros (incluindo o cancelamento de cortes não iniciados pelo Toolkit), mais os limiares das bandas do mapa de calor e os limiares de dias da frescura — a cinzento enquanto **Mesmas definições para todos os robôs** estiver ligado, porque todos os robôs já têm as mesmas |
| **Definições de deslocação nos corredores** | modo de obstáculos, altura da plataforma nos corredores, levantamento de roda |
| **Alinhamento da imagem de satélite** | o desvio da imagem que arrastou para o sítio |

**Ver o que será copiado** mostra o plano antes de confirmar. Nada é enviado para nenhum robô — um robô
que não esteja ligado recebe as definições da próxima vez que se ligar. A estação, a ligação remota, o início de sessão,
o histórico de cortes e a cobertura nunca são copiados, nem o calor registado ou a pintura de área cortada: esses são
o que cada máquina mediu de facto.

As definições de zona são associadas por zona, por isso os robôs têm de estar no mesmo mapa.

## 🩹 Avisos e erros 🧰

A secção mais importante, e a razão por que muita gente instala o Toolkit. Vigia em segundo plano o estado do robô
*e* os seus códigos de erro e intervém automaticamente — limpando erros, pausando
com GPS fraco, retomando quando as coisas recuperam. Nunca altera o que o robô *deteta*; decide
o que acontece a seguir.

*(v1.46)* **Cada erro tem o seu próprio interruptor e o seu próprio número de tentativas de reinício**, agrupados pela
parte da máquina de onde vem. Abra uma categoria para ver o que cada erro significa e escolher o que o
Toolkit faz em relação a ele. Um erro **desativado** não é ignorado — o robô continua a parar e você continua
a ser alertado; apenas não é reiniciado por si.

**Alguns erros precisam sempre de si** — levantado, inclinado, queda perigosa, fora dos limites. O Toolkit não envia
absolutamente nada ao robô enquanto um deles está ativo.

Só funciona enquanto o Toolkit está a correr, e é por isso que o serviço sempre ativo é importante.

É também aqui que vive **🛟 Levantar a plataforma para desprender** — num encravamento das lâminas, robô preso ou
roda a patinar, levanta a plataforma, retoma e volta à sua altura depois de uma passagem sem problemas, com um limite de tentativas.

**🏠 O robô regressa à estação em caso de erro** também está aqui. Essa é uma definição **do próprio robô** —
a mesma que a aplicação oficial Lymow tem — mostrada e definida aqui para que as duas aplicações estejam sempre de acordo. Na prática,
sobrepõe-se ao retomar automático: o robô vai para casa poucos segundos depois de um erro, muito antes de a espera do
retomar automático terminar. Desligue-a se preferir que o Toolkit ponha um robô parado a andar de novo onde está.

**🚫 Cancelar cortes não iniciados pelo Toolkit** *(v2.8.1, desligado por predefinição)* termina, em segundos, um corte novo
iniciado à mão na aplicação oficial, com o botão do robô ou por outro Toolkit, e **Depois de cancelar**
envia o robô para a estação ou deixa-o onde parou. Um corte que este Toolkit iniciou, uma retoma depois de uma carga
e um corte iniciado por um agendamento feito na aplicação oficial nunca são cancelados.

**⚙️ Mesmas definições para todos os robôs** *(v2.8.1)* fica no topo deste painel quando a sua conta tem mais do que um
robô. **Ligado:** um único conjunto de Avisos e erros para todos os robôs — tratamento de falhas, retoma automática, resgate pela
plataforma, cancelamento de cortes não iniciados pelo Toolkit, o regresso à estação em caso de erro do próprio robô, as proteções
RTK e da ligação e os mapas de calor (separador Mapa ⚙️), os registos de amostras RTK e de carregamento, Registar eventos e os dias
da Frescura — incluindo um robô adicionado mais tarde. Ligá-lo pede confirmação primeiro, e todos os robôs ficam com as definições
do robô que está no ecrã. **Desligado:** cada robô tem as suas; os robôs aparecem numa lista — toque nos que está a alterar, e
**Guardar** aplica o que está a ser mostrado a cada um deles (o painel indica quando os robôs escolhidos estão definidos de forma
diferente). Cada gravação indica para que robôs foi, e o registo de eventos de cada robô regista-a. Estas são as definições deste
Toolkit: outra instalação (o add-on do Home Assistant, outro computador) mantém as suas.

👉 Todos os detalhes, todas as opções e o que deliberadamente não faz:
**[Proteções de segurança e recuperação automática](Safety-Guards-and-Auto-Recovery-pt)**

## 💾 Mapas — cópia de segurança e restauro ✅

Faça uma cópia de segurança do mapa atual, **dê nome** às suas cópias, **restaure** um mapa guardado e **copie um mapa
entre dois robôs** que partilham a mesma base RTK. As cópias de segurança são pontos de restauro na nuvem, por isso pode
restaurá-las no mesmo robô ou noutro que possua.

👉 **[Mapas, zonas e cópias de segurança](Maps-Zones-and-Backups-pt)**

## 💾 Definições — cópia de segurança e restauro 🧰 *(v2.14.0)*

Mude o Toolkit para outro computador ou plataforma (Windows, Mac, Linux, Docker ou o add-on do Home Assistant) sem
o configurar de novo.

- **Transferir definições** guarda um único ficheiro com todas as definições que fez — preferências, Avisos e erros, agendamentos,
  definições de corte por zona, o desvio do ângulo de corte, definições dos corredores, localizações, nomes das bases RTK, o alinhamento
  das imagens de satélite e as suas opções do Home Assistant — e ainda o que o mapa mostra: a pintura da área cortada, o registo de frescura e os
  mapas de calor RTK e da ligação. O seu início de sessão, palavras-passe e tokens nunca estão incluídos.
- No novo Toolkit, **inicie sessão com o mesmo método de antes** (e-mail, Google ou Apple — o seu endereço fora de casa acompanha
  a sua conta) e depois use **Restaurar a partir de ficheiro**. O Toolkit mostra o que o ficheiro vai mudar e se os robôs dele estão
  nesta conta, guarda uma cópia das suas definições atuais, grava as definições do ficheiro e confirma cada valor no fim.
- **Definições de antes do restauro** transfere essa cópia, por isso um restauro pode ser desfeito restaurando-a.
- O restauro aguarda enquanto um robô estiver a cortar ou estiver a decorrer um corte em várias passagens ou multi-mapa.
- Encerre primeiro o Toolkit antigo: dois Toolkits na mesma conta disputam o endereço fora de casa.

## 🛰 RTK múltiplo 🧰 *(v2.7.1)*

Para um jardim com **mais do que uma estação base RTK**. Dê um nome a cada base e atribua cada mapa guardado à
base em que foi levantado, para que restaurar um mapa vincule a base certa antes de o robô cortar e a sua
posição e os mapas de calor fiquem alinhados — sempre e só com o robô na sua estação *(v2.8.0)*. Cada base tem também
o seu próprio alinhamento das imagens de satélite: prima **Alinhar imagens** em cada base, uma vez por fornecedor de imagens
*(v2.8.0)*. Um jardim com uma só base nunca precisa disto.

👉 **[Mapas de calor de RTK e da ligação](RTK-and-Link-Heat-Maps-pt)**

## 📷 Câmara — níveis de sinal 🧰

Quando a câmara ao vivo perde a imagem reconecta sozinha, e o Auto muda entre WiFi e 4G por si. Os níveis que comandam ambos definem-se aqui, **por cortador**, e são guardados no próprio Toolkit, por isso todos os navegadores e dispositivos em que inicia sessão usam os mesmos níveis e uma atualização mantém-nos. As predefinições são exatamente o que o Toolkit fazia antes destes controlos.

- **Só WiFi — reconectar quando o sinal WiFi for pelo menos** (predefinição -70 dBm). Baixe-o para -95 dBm se o seu cortador trabalha com sinal fraco numa parte do jardim e a câmara nunca voltava sozinha aí.
- **Esperar por um sinal 4G mínimo antes de cada tentativa 4G** (desligado por predefinição: uma imagem 4G perdida é tentada de novo a cada 5 segundos). Ligue-o para que cada tentativa espere pelo nível 4G do cursor que aparece.
- **Auto — sair do WiFi para 4G com base em**: **Fotogramas perdidos** (predefinição, 5 por segundo face ao ritmo normal da imagem) ou **Sinal WiFi (dBm)**. Cada escolha mostra o seu próprio cursor. Uma imagem abaixo de 3 fotogramas por segundo é sempre motivo para mudar.
- **Auto — voltar ao WiFi quando o sinal WiFi for pelo menos** (predefinição -70 dBm). Fica sempre pelo menos 5 dBm acima do nível de saída, para o Auto não andar para trás e para a frente; o Toolkit avisa quando move um deles para manter a distância.

Uma linha ao vivo acima dos cursores mostra o sinal WiFi e 4G atual do cortador e, enquanto corre uma imagem WiFi do Auto, o seu ritmo de fotogramas e os perdidos, para escolher um nível com o número real à frente. **Repor predefinições** devolve um cortador ao comportamento anterior à 2.1.5. dBm é a intensidade do sinal: mais perto de 0 é mais forte, -65 dBm forte, -95 dBm muito fraco.

## 🌍 Conta ✅

Inicie sessão a partir de **qualquer região** — EUA, Europa, Sydney, Hong Kong, Singapura — e há um botão **Terminar sessão**
no cabeçalho: **Terminar sessão neste dispositivo** para mudar de região ou de conta, ou **Terminar sessão em todos os dispositivos**
*(v2.8.0)* para terminar de uma só vez todas as sessões da sua conta Lymow — a aplicação oficial em todos os telemóveis, todos os
Toolkits e add-ons do Home Assistant. Todos voltam depois a iniciar sessão com a sua palavra-passe. Se o seu robô não aparecer na lista, a
região é quase sempre o motivo. Consulte **[Primeira execução e início de sessão](First-Run-and-Sign-In-pt)**.

## 💡 Luzes 🧰

A secção **Luzes** (chamada *Luzes noturnas* antes da v2.7.2) controla duas luzes distintas no
robô: o **farol** com que conduz à noite e os **LEDs indicadores** vermelho/verde no seu corpo.

### 🌙 Conduzir à noite

Este é o **Modo dos faróis** do próprio robô (a mesma definição que está na aplicação Lymow), definido a partir daqui.
O Toolkit escreve a janela horária **no robô**, verifica que o robô a aceitou, e o robô passa a
executá-la sozinho — com o Toolkit aberto ou não. *(v2.7)*

Escolha um **Modo**:

- **Horas fixas** — as horas De e Até que definir.
- **Do pôr ao nascer do sol** — calculado todos os dias a partir da posição do próprio robô (a origem do mapa
  ou a última posição GPS), porque o robô não tem sensor de luz do dia. A **Margem** acrescenta minutos de
  escuridão em cada lado: o período abre esse número de minutos antes do pôr do sol e fecha esse número de
  minutos depois do nascer do sol (20–30 cobre o anoitecer e o amanhecer). O painel mostra o pôr do sol, o
  nascer do sol e o período calculados para hoje.

Em qualquer dos casos, as luzes acendem **só enquanto o robô está mesmo a cortar ou a deslocar-se** dentro do
período — nunca enquanto espera, carrega ou está parado na estação. **O regresso à estação conta como
deslocação**: o robô acende a luz durante toda a viagem de regresso, porque é nessa altura que precisa de ver
o código QR da estação, e a luz apaga-se assim que chega.

O robô guarda o seu período no relógio UTC; o Toolkit converte a partir do **fuso horário** do seu Toolkit
(secção seguinte) no dia em que escreve, e reescreve quando a hora de verão o altera. A linha
**Guardado no robô** por baixo do agendamento mostra o que o robô realmente tem, na sua hora, e
indica quando uma escrita não foi confirmada. Desligar o agendamento apaga apenas um período que o Toolkit
escreveu; um período definido na aplicação Lymow fica intacto.

Marque **Incluir os LEDs indicadores** para que os LEDs do corpo (abaixo) se acendam durante estas mesmas horas de luz
noturna enquanto o robô está a trabalhar — é o Toolkit que faz isto, por isso tem de estar em execução.

Um toque **manual** no farol muda-o de imediato, na câmara ou na **[Visão geral](Overview-Tab-pt)**.

### 💡 LEDs indicadores *(v2.7.3)*

Os **LEDs de estado do corpo** vermelhos e verdes do robô — o que a aplicação Lymow chama **Vehicle LED**. O
interruptor **liga-os ou desliga-os**, e mostra sempre o estado que o próprio robô reporta, por isso uma alteração
aqui aparece também na aplicação oficial. Desligado mantém-nos apagados; ligado acende-os. Use **Incluir os LEDs
indicadores** em *Conduzir à noite* (acima) se quiser que fiquem acesos apenas durante as suas horas de luz noturna. No
**Modo Frota**, escolha o robô no seletor da secção — os LEDs de cada robô são só dele.

## 🕐 Fuso horário 🧰

**Defina-o cedo — afeta muito mais do que parece.** Um único fuso governa todas as horas que
o Toolkit lhe *mostra* e todas as horas em que *atua*:

- as datas/horas dos registos e dos eventos
- o **[calendário de cortes](Calendar-and-Scheduling-pt)** — incluindo em que dia cada corte cai
- as horas a que os seus **agendamentos** disparam
- o período De/Até da luz noturna acima
- a hora a que as **[atualizações](Updating-pt)** automáticas são instaladas

Defina-o para o fuso em que o seu **robô** está. Nem sempre é o fuso do telemóvel ou do computador
em que por acaso está a ver o Toolkit, e não é o fuso da máquina que o executa —
um NAS ou um servidor está muitas vezes configurado em UTC.

### Relógios dos robôs *(v2.14.9)* ✅

Por baixo do seletor de fuso, **Relógios dos robôs** lista todos os robôs ligados com o seu firmware e o fuso horário que cada um guarda para
os seus próprios agendamentos, luzes noturnas e horas de Recarregar e retomar. É **uma única definição partilhada com a aplicação oficial Lymow**:
escolha aqui um fuso (ou dê à Localização do robô o seu próprio fuso) e o Toolkit escreve-o no robô, para que a aplicação o mostre;
defina um fuso na aplicação e o robô fica com ele, para que o Toolkit o mostre e use. **Definir agora** escreve de imediato o fuso
escolhido aqui. O firmware do robô **v2.1.51.2 e mais recente** guarda o fuso pelo nome e ajusta-se sozinho à hora de verão;
o firmware mais antigo guarda um desvio fixo em relação ao UTC, que o Toolkit corrige a cada mudança da hora de verão. Os agendamentos criados
na aplicação oficial aparecem no [Calendário](Calendar-and-Scheduling-pt) à hora a que o robô realmente os executa.

**Ajustar à hora de verão** — deixe isto **ligado** e o relógio muda com as estações, tal como
a sua região faz, para que as 20:00 continuem a ser 20:00 no verão e no inverno. Ponha-o em **desligado** e o
Toolkit mantém um único desvio em relação ao UTC todo o ano: Nova Iorque fica em UTC−05:00 mesmo em julho. O
painel mostra o desvio em que está neste momento e avisa-o quando um desvio fixo se afastou uma hora
dos relógios da sua região.

## 🔋 Recarregar e retomar ✅

Dois interruptores, ambos definições reais do robô — a aplicação oficial também vê todas as alterações. O robô aplica as horas de
Não incomodar quer o Recarregar e retomar automático esteja ligado ou desligado (a aplicação oficial faz o mesmo), por isso cada
interruptor é independente *(v2.12.1)*.

- **Recarregar e retomar automático** (interruptor) — o interruptor Recarregar e retomar da aplicação oficial. Ligado: o robô vai à estação
  carregar ao seu nível de regresso e volta a sair para terminar o corte assim que atinge o seu nível de retoma, dentro das horas de
  Não incomodar. Desligado: corta até a bateria estar fraca e fica na estação, e o Toolkit também nunca o manda voltar a sair.
- **Não incomodar** (interruptor) — o Não incomodar da aplicação oficial. Ligado: os cortes só podem começar entre a **Hora de início** e a
  **Hora de fim** (na sua hora local; a aplicação mostra as mesmas horas ao contrário) — nenhum corte é iniciado fora delas,
  a partir do Toolkit, dos seus agendamentos ou da aplicação oficial, e o robô só volta a sair depois de uma carga dentro delas. As
  horas podem passar a meia-noite (06:00 às 23:00 deixa 23:00–06:00 em silêncio). Desligado: os cortes podem começar a qualquer hora — o Toolkit
  grava no robô a mesma Hora de início e Hora de fim que a aplicação oficial grava quando o Não incomodar está desligado.
- **Regressar à estação aos** / **Retomar após carregar até** — 5–95% em passos de 5%; a retoma fica sempre acima do regresso.
- **Horário** *(v2.12.0)* — **Horas fixas** = a Hora de início e a Hora de fim conforme as definir. **Sol e orvalho (automático)** = o
  Toolkit calcula o horário todos os dias a partir da posição do robô e grava-o no robô, por isso mantém-se com o
  Toolkit fechado. **Começar a cortar**: um número definido de **Minutos depois do nascer do sol**, ou **Quando o orvalho tiver secado** segundo a
  previsão meteorológica. **Parar de cortar**: **Ao pôr do sol** (menos os **Minutos antes do pôr do sol**), ou **Quando o orvalho se instala** segundo a
  previsão — o que, numa noite seca, pode ser bem depois de escurecer. Uma opção de previsão pede-lhe primeiro que concorde em partilhar a
  **área** do seu robô (a sua posição arredondada a cerca de 11 km, nunca o local exato) com o serviço meteorológico gratuito
  Open-Meteo; a previsão só é pedida depois de concordar, a cada 3 horas e todos os dias, e **Parar de partilhar** termina-a. Se
  não for possível obter a previsão nesse dia, o horário segue o nascer do sol + os seus minutos e o pôr do sol, e a linha de estado di-lo.
  A linha de estado mostra o horário de hoje, o nascer e o pôr do sol, quando o orvalho seca e se instala, e se o robô
  os confirmou.

O painel mostra o que o próprio robô comunica. **Guardar** espera até o robô ter comunicado a sua definição atual,
envia a definição completa e depois diz se o robô a confirmou. O Toolkit respeita o mesmo horário quando
manda o robô voltar a sair depois de uma carga. Se alguma vez as horas aparecerem a cinzento na aplicação Lymow, defina-as mais uma vez.

## 🌐 Idioma 🧰

**Mostrar o Toolkit em** um de 17 idiomas: inglês (EUA), inglês (Reino Unido), neerlandês, alemão, francês,
espanhol, dinamarquês, finlandês, sueco, checo, eslovaco, húngaro, estónio, letão, lituano, italiano
e português. Todos os separadores, ajudas, mensagens e ligações para a wiki acompanham-no, e as datas e horas são
escritas como o seu idioma as escreve.

A escolha é **guardada no servidor**, por isso é o padrão de toda a instalação — todos os
navegadores, telemóveis e painéis do Home Assistant que abrem o Toolkit mostram o mesmo idioma. Também
pode escolhê-lo no ecrã de início de sessão antes de iniciar sessão. Alterá-lo recarrega a página.

As traduções são revistas por proprietários da comunidade. Se uma frase soar mal, use **Sugira uma
formulação melhor** no painel Idioma — abre um relatório pré-preenchido com o texto em questão.

## 📏 Unidades ✅

**Imperial ou Métrico** para tudo o que é mostrado — precisão em jardas vs. metros, área, altura
de corte, e assim por diante.

## ⚙️ Opções de corte ✅

Definições reais do robô, cada uma a mostrar **o que o seu robô tem definido neste momento** para que possa
compará-las com a aplicação oficial.

| Definição | O que faz |
|---|---|
| **Cortar à chuva** | Se o robô corta à chuva. Quando está desligado e é detetada chuva, o robô regressa à estação e você recebe uma notificação — e um agendamento que dispare durante a chuva não inicia um corte. |
| **Travão de carregamento** | Um travão de estacionamento para a estação: **Ligado** bloqueia as rodas do robô enquanto está a carregar, para que não possa rolar nem ser empurrado para fora dos contactos de carregamento. **Desligado** deixa-as livres. *(Chamava-se «Bloqueio de carregamento» antes da v1.48.1.)* |
| **Caminho de regresso à estação** | A rota para casa. **Rota direta** volta em linha reta através do relvado; **Seguir o perímetro** contorna a bordadura da zona — mais longo, mas mantém-se junto ao limite. *(Novo na v1.48.1.)* |
| **Ignorar ervas daninhas e rebentos em deslocação** | O interruptor da aplicação oficial *(v2.12.0)*: com o desvio de obstáculos Inteligente ligado, **Ligado** deixa o robô passar por cima de ervas daninhas e rebentos finos em vez de os contornar; **Desligado** trata-os como obstáculos. Guardado no robô; só é mostrado enquanto o desvio de obstáculos estiver em Inteligente. |

As três são guardadas **no robô**, por isso aplicam-se aos cortes agendados e também aos cortes iniciados a partir da
aplicação oficial. Quando altera uma, o Toolkit lê-a de volta do robô e só a dá como
guardada depois de o robô a confirmar.

> **Corrigido na v1.48.1:** qualquer destas definições cujo valor é um «zero» — **Cortar à chuva → Desligado**, o
> **Travão de carregamento** e **Seguir o perímetro** — estava a perder-se a caminho do robô, que
> ficava então com o que já tinha. Escolhê-las parecia funcionar e não alterava nada. Agora aplicam-se
> corretamente.

As listas pendentes já não mostram «Selecionar…» — cada uma começa na definição real do seu robô. Até o robô
ter comunicado uma, o controlo espera em vez de mostrar um valor que não confirmou.

## 📱 Acesso pelo telemóvel e notificações 🧰

Uma ligação segura e gratuita para aceder ao Toolkit a partir de qualquer lado — **sem conta para criar, sem configuração
do router, sem reencaminhamento de portas** — mais um **código QR** para o adicionar ao ecrã inicial do seu telemóvel como
uma aplicação.

O endereço é **permanente**: mantém-se igual depois de o robô ou o Toolkit reiniciarem, e
é **verificado que liga mesmo antes de o QR ser mostrado**, por isso nunca lê uma ligação morta.

👉 **[Acesso remoto e o seu telemóvel](Remote-Access-and-Phone-pt)** — incluindo o que significa para a
segurança e como o desligar.

As **Notificações push** vivem na mesma secção: notificações no ecrã de bloqueio sem aplicação e sem Home
Assistant, através do próprio navegador do telemóvel, gratuitas. Ligue-as a partir do telemóvel: abra o Toolkit pela sua
ligação remota https, adicione-o ao ecrã principal (um toque no Android; dois toques no iPhone, mostrados na página),
e prima **Ligar para este telemóvel**. As mesmas mensagens e a mesma lista **Que notificações** do canal do
Home Assistant; um canal de cada vez. Página completa: **[Notificações push](Push-Notifications-pt)**.

**Notificações da própria Lymow** *(v2.8.1)*: as mensagens que a aplicação oficial recebe (corte iniciado, chuva, falhas de
carregamento) chegam pelo mesmo canal, uma por evento. O **Nível de notificações** aí mostrado é a definição da própria aplicação
oficial, por robô; o Toolkit mantém-no em **Todos** e bloqueado, porque o Toolkit também acorda
e atua com base nessas mensagens. O que chega ao seu telemóvel continua a ser escolhido em **Que notificações**.

**Manter sempre ligado** *(v2.8.1, em Conectividade)*: um interruptor, desligado por predefinição. Quando o robô está
parado há um minuto sem nada para recolher, o Toolkit desliga-se da nuvem Lymow, como a aplicação oficial faz
quando está fechada, e volta a ligar-se no momento em que a Lymow indica que o robô começou, retomou ou parou por
erro, quando abre a página, envia um comando, antes de um agendamento do Toolkit e para a câmara. Ligado = ficar
ligado 24 horas por dia, como antes. Consulte **[Dados avançados](Advanced-Data-Tab-pt)** → Tráfego na nuvem.

**Prioridade de rede** *(v2.8.6, em Conectividade)*: a definição do próprio robô, a mesma que Definições → Rede →
Prioridade de rede na aplicação oficial, para cada robô. **WiFi preferencial**: o robô usa o Wi-Fi quando está disponível
e muda sozinho para 4G se o Wi-Fi cair. **4G preferencial**: usa sempre dados móveis quando o 4G está disponível —
podem aplicar-se custos de dados móveis. O Toolkit pede confirmação antes de mudar e indica quando o robô o confirmou.


## 🌱 Limiares de frescura 🧰

Quantos dias até uma zona ficar laranja, e quantos até ficar vermelha. Explicado em
**[Calendário e agendamento](Calendar-and-Scheduling-pt)**.

## 🛰 Precisão RTK e limites da ligação 🧰

Quão precisa tem de ser a posição GPS antes de o Toolkit pausar o robô, e o que acontece quando a ligação de rádio
cai — ambos definíveis **por zona ou por corredor**, não apenas globalmente, mais uma distância de «ignorar perto da estação»
para cada um. Estes controlos vivem nas definições **Calor de precisão (🛰)** e **Calor da ligação (📡)**
do mapa, onde pode ver e selecionar as zonas.

👉 **[Mapas de calor de RTK e da ligação](RTK-and-Link-Heat-Maps-pt)**

## 🔑 Palavra-passe do painel

A palavra-passe que protege a própria página web — separada da sua conta Lymow. É o que
impede qualquer outra pessoa na sua rede (ou na Internet, se ativou a ligação remota) de
conduzir o seu robô. Escolha uma forte.

## 🔔 Atualizações ✅

Novo na **v1.44.0**. Avisa-o quando sai uma nova versão e, no Windows, macOS e Linux, pode
instalá-la por si.

| Controlo | O que faz |
|---|---|
| **Procurar atualizações** | Verificar agora em vez de esperar pela próxima verificação agendada |
| **Com que frequência** | Horas, dias, semanalmente, mensalmente — ou nunca |
| **Instalar atualizações automaticamente** | Desligado por predefinição. Instala à hora que define abaixo |
| **Instalar às** | Hora do dia para as instalações automáticas — escolha uma em que o robô esteja normalmente acoplado |
| **Versão a reverter** | Voltar a uma versão anterior (apenas v1.44.0 e mais recentes) |

Ela **nunca instala enquanto um robô está a trabalhar** — se **algum** robô da conta estiver a cortar, em pausa,
a acoplar ou a regressar, a atualização espera até estarem todos acoplados ou inativos em vez de saltar o dia
(todos os robôs desde a v2.8.1, não apenas o que está no ecrã).

**A v2.8.1 liga as atualizações automáticas uma vez em todas as instalações** (à hora aqui definida, quando todos os
robôs estão inativos), com um aviso; desligue-as aqui e ficam desligadas. No Linux e no macOS, uma atualização instala
os pacotes da nova versão antes de substituir qualquer ficheiro.

**Instalar às** segue a secção **Fuso horário** acima, e não o
relógio da máquina que o aloja — um NAS ou um servidor está muitas vezes configurado em UTC. Corrigido na v1.45.0.

No **Docker** e no **Home Assistant** o Toolkit não se consegue substituir a si próprio, por isso os seus próprios controlos
de instalação automática ficam aí ocultos: o Docker atualiza-se com `docker compose pull` (o separador Atualizações tem, em
**Ativar atualizações automáticas**, instruções passo a passo com o Watchtower, v2.8.1), e no Home Assistant o Toolkit
liga o próprio **Auto update** e o **Watchdog** do Home Assistant para o add-on (v2.8.1) e mostra aqui os dois
interruptores.

Só são oferecidas versões oficiais; as versões de teste nunca são anunciadas. A verificação pergunta à página pública de
lançamentos do GitHub qual é a versão mais recente — nada sobre si ou sobre o seu robô é enviado, e pode
desligá-la por completo.

O Docker e o Home Assistant mostram o aviso, mas são atualizados à sua maneira — consulte
**[Atualizar](Updating-pt)**.

## Não encontra uma definição?

Algumas coisas ficam onde as usa e não nas Definições:

| Procura | Está aqui |
|---|---|
| Altura de corte, velocidade, padrão, ângulo, espaçamento, ordem de corte | **Definições de corte** no mapa — **[Definições de corte](Cutting-Settings-Explained-pt)** |
| Velocidade das lâminas por zona, limites RTK por zona | Definições das sobreposições do mapa — **[Mapas de calor RTK](RTK-and-Link-Heat-Maps-pt)** |
| Cor da pintura de área cortada e limpar | A fila de sobreposições no mapa — **[Visão geral](Overview-Tab-pt)** |
| Escolha Wi-Fi/4G da câmara | **[Separador Comando](Remote-Tab-pt)** |
| Níveis de sinal da câmara — nível de reconexão, 4G mínimo, quando o Auto sai e volta | Secção **Câmara** acima |
| Agendamentos | **[Calendário](Calendar-and-Scheduling-pt)** |
