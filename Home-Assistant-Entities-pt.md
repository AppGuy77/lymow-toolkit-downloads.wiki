🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · **🇵🇹 Português** · [🇨🇳 简体中文](Home-Assistant-Entities-zh) · [🇵🇱 Polski](Home-Assistant-Entities-pl) · [🇭🇷 Hrvatski](Home-Assistant-Entities-hr) · [🇸🇮 Slovenščina](Home-Assistant-Entities-sl) · [🇳🇴 Norsk bokmål](Home-Assistant-Entities-nb) · [🇲🇾 Bahasa Melayu](Home-Assistant-Entities-ms) · [🇮🇳 தமிழ்](Home-Assistant-Entities-ta)

# O seu robô no Home Assistant

Duas coisas diferentes partilham aqui o nome «Home Assistant», e vale a pena saber qual delas
quer:

| | O que é |
|---|---|
| **[A aplicação (add-on)](Install-Home-Assistant-pt)** | Todo o painel do Toolkit, a correr na sua máquina Home Assistant. |
| **Esta página** | Publica o seu robô **dentro** do Home Assistant como um dispositivo com entidades sobre as quais pode criar automações. |

Funcionam em conjunto, e pode usar qualquer uma delas isoladamente. Esta página é sobre a segunda.

---

> **Sem Home Assistant?** As mesmas notificações chegam ao seu telemóvel sem aplicação e sem Home Assistant:
> **[Notificações push](Push-Notifications-pt)**. Um canal de cada vez — ligar um desliga o outro.

## O que obtém

Um dispositivo com cerca de **70 entidades**: bateria, estado e erros, posição RTK, precisão, satélites
e idade das correções, WiFi ou 4G com intensidade do sinal, altura de corte, velocidade das lâminas e de deslocação, área,
tempo e progresso da sessão, totais acumulados, inventário de mapas, firmware e números de série.

**RTK fix** é o veredicto do Toolkit, não o indicador em bruto: o indicador de posicionamento do robô, elevado pela leitura recente do próprio recetor RTK quando este diz Fixo ou Flutuante — o mesmo valor que a proteção de precisão avalia (v2.2.2). O indicador em bruto continua disponível como **Position quality**.

As duas mais úteis são **Current zone** e **Current channel**. O robô não comunica nenhuma delas — o
Toolkit calcula-as a partir da posição dele em relação ao seu mapa. Onde as zonas se sobrepõem, Current zone é a zona que está a ser cortada — a zona que o corte em curso selecionou e ainda não terminou — e não qualquer polígono que por acaso contenha o robô. **In dock channel** a ligar-se é um
gatilho limpo para o portão da garagem, muito melhor do que adivinhar só pelo estado.

Ligar **Permitir que o Home Assistant controle o robô** adiciona a entidade do robô (iniciar, pausar, acoplar), Estação (manter tarefa), Estação e cancelar tarefa, Cancelar tarefa, Limpar erro, Autoverificação e um interruptor das Luzes, para que as suas automações e os botões das notificações possam atuar sobre o robô. Ao ligá-lo, é perguntado se o robô deve ficar ligado à nuvem ou apenas responder a comandos *(v2.8.6)* — consulte **Manter sempre ligado** em **[Definições](Settings-Tab-pt)**. A condução remota não é uma entidade do Home Assistant: é a própria vista de comando do Toolkit no painel. **A reposição de fábrica nunca é exposta.**

> A partir da v1.50.2 não há entidade de câmara nem interruptor Camera separados — a câmara em direto vive no
> cartão de controlo remoto do painel (o próprio separador Comando do Toolkit, incorporado abaixo). Se tinha a antiga
> entidade de câmara, a atualização remove-a por si.

---

## Nomes das entidades

As entidades do robô têm o nome do robô: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`,
`lawn_mower.johnny_5_mower` (os espaços passam a sublinhados). As entidades novas recebem estes nomes automaticamente. As entidades que
já tinha mantêm os nomes antigos (como `sensor.device_3ee0c0ecf1e4_battery`) até as renomear em
**Definições → Home Assistant → Nomes das entidades**:

| | |
|---|---|
| **Pré-visualizar** | Mostra o nome antigo e o novo de cada entidade, as automações, scripts, cenas e painéis que seriam atualizados e tudo o que tem de ser alterado à mão. Não altera nada. |
| **Renomear agora** | Guarda uma cópia de segurança, renomeia as entidades (o histórico acompanha-as) e atualiza as automações, scripts, cenas e painéis que as usam. Os itens guardados em ficheiros YAML são listados com a alteração exata a fazer à mão. |
| **Transferir** | Guarda esses itens **tal como estão agora** ou **com os IDs baseados no nome do robô**, com uma lista de todos os nomes antigos e novos por baixo para localizar e substituir. |
| **Restaurar / Atualizar** | Volta a colocar no Home Assistant um ficheiro transferido (ou editado), depois de fazer uma cópia de segurança do que substitui. |

Desligar **Ativar Home Assistant e automações** guarda primeiro a mesma cópia de segurança; ligá-lo dá às
entidades o nome do robô e atualiza o que as usa.

## Ligar

**Definições → Home Assistant** tem dois contentores, cada um com o seu próprio interruptor. **Notificações no telemóvel** está em cima e
não precisa de mais nada. **Home Assistant e automações** está por baixo: um interruptor, **Ativar Home Assistant e automações**.

O Home Assistant comunica com dispositivos como este por MQTT, por isso precisa de um broker: o add-on **Mosquitto broker**.

- **No add-on do Home Assistant:** se o Mosquitto ainda não estiver instalado, um botão **Instalar o Mosquitto** fica por cima do
  interruptor e abre a página do add-on numa nova janela; o interruptor fica a cinzento até o Mosquitto estar a correr, e depois
  ativa-se por si, sem recarregar. Uma vez ligado, o add-on vai buscar o início de sessão do broker ao Supervisor do Home Assistant,
  adiciona a integração MQTT, a área Lawn e o painel por si. Sem endereço, sem palavra-passe, sem token de acesso.
  Se o Mosquitto parar mais tarde, a configuração diz para o iniciar (ou instalar) em Definições → Add-ons → Mosquitto broker — o
  Home Assistant não deixa um add-on iniciar outros add-ons *(v2.8.1)*.
- **No Windows, Docker, Linux ou macOS:** abra **Endereço do Home Assistant e token de acesso (necessários fora do add-on)** por cima do interruptor e introduza-os
  primeiro (o token vem do seu perfil do Home Assistant → Segurança → Tokens de acesso de longa duração). O interruptor
  configura então tudo, instalando e iniciando o Mosquitto através desse token quando o seu Home Assistant tem add-ons.

**Antes de ligar**, o Toolkit procura tudo o que possa entrar em conflito e pede-lhe confirmação: a integração
Lymow-HA (ela e o Toolkit partilham a única ligação à nuvem Lymow e expulsam-se mutuamente), automações que
já referem o Lymow, uma integração MQTT apontada para outro broker — e uma instalação anterior do Toolkit, cujos
dispositivos de robô, painéis e área Lawn são reutilizados no sítio e cujos antigos inícios de sessão no broker são removidos.

**Repara-se a si próprio.** Em cada arranque, assim que um robô está ativo, o Toolkit verifica que o Home Assistant responde, que o
broker aceita o início de sessão guardado e que as entidades do robô estão presentes, e volta a executar a configuração por si se
algo estiver errado. A única coisa que não consegue reparar é um token que o Home Assistant rejeita: o painel di-lo e pede um
novo. Nunca limpa dados nem recomeça do zero.

## O painel que ele constrói

Um painel por robô, com o nome do robô: uma linha de relance com bateria, estado e erros, e por baixo a
própria **vista de comando** do Toolkit — a câmara em direto e o joystick — incorporada a partir do Toolkit. Nada mais: a condução
remota não se faz através de entidades do Home Assistant, e não há botões de condução, nem cartões «Onde está» nem
«Controlos». Todas as entidades continuam na página do dispositivo do robô e na Visão geral, para as suas automações.

No Windows, Docker, Linux e macOS o painel está na barra lateral do Home Assistant com o ícone do robô. No add-on
a entrada da barra lateral é o próprio Toolkit, por isso chega-se ao painel a partir da Visão geral ou pelo seu endereço.

## Notificações no telemóvel

**Definições → Home Assistant → Notificações no telemóvel** — o seu próprio contentor com o seu próprio interruptor (v1.60.2). **Não**
precisa de Ativar Home Assistant e automações, de um broker nem de qualquer configuração: os pushes passam pelo próprio Home Assistant, para
todos os telemóveis que tenham a aplicação Home Assistant Companion. No add-on não há nada a configurar; no Windows,
Docker ou Linux usa o endereço do Home Assistant e o token de acesso do contentor Home Assistant e automações abaixo.

As mensagens são curtas de propósito — o telemóvel mostra o nome do robô como título, e o corpo diz o que ele está a fazer:

| Corte | Estação e carregamento | Problemas | Ações do Toolkit |
|---|---|---|---|
| Corte iniciado: Frente, Relvado das Traseiras | A regressar à estação para carregar — trabalho pendente | Erro: Motor das lâminas bloqueado | O agendamento Dias úteis falhou: … |
| A retomar o trabalho: Relvado das Traseiras | A regressar à estação para carregar — trabalho concluído | PARAGEM DE EMERGÊNCIA | Agendamento Dias úteis ignorado: … |
| Zona concluída: Relvado das Traseiras | Carga completa | Erro limpo | Toolkit atualizado para 1.60.2 |
| Trabalho concluído: 3 zonas, 412 m², 58 min (41%) | Parado no jardim | Preso em Relvado das Traseiras | A atualização do Toolkit falhou |
| Trabalho cancelado / Trabalho terminado em 41% — por concluir | | Levantado | Precisa de si: a retoma automática desistiu |
| Em pausa em Relvado das Traseiras / Em pausa: RTK fraco | | Offline / De novo em linha | PAUSA NÃO CONFIRMADA, ainda A cortar |
| | | Bloqueio de geovedação | Proteção Precisão RTK falhou |
| | | Falha de carregamento | Paragem de segurança: … |
| | | Mensagem do robô n.º 15 | Passagem 1 de 2 concluída / Corte em várias passagens interrompido: … |
| | | | Volte a iniciar sessão no Lymow |
| | | | Corte cancelado: não iniciado pelo Toolkit |

Causa e efeito são um único push: quando o Toolkit pausa o robô por precisão RTK ou por perda da ligação à estação base, a linha
Em pausa traz o motivo, e o Em pausa do próprio robô um instante depois não é repetido; uma retoma feita pelo Toolkit vai
na linha A retomar o trabalho («A retomar o trabalho: Relvado das Traseiras, RTK de volta»). **A retomar o trabalho** indica a primeira zona do trabalho que o
robô ainda não terminou — para onde se dirige, mesmo quando parte da estação. **Cada ida à estação é um único push** *(v2.8.5)*, enviado quando se conhece
o resultado: «A regressar à estação para carregar — trabalho pendente» (ou «trabalho pendente, não retoma sozinho» com Recarregar e retomar desligado, mais
«(chuva)» num regresso por causa da chuva), «— trabalho concluído», «— trabalho cancelado» ou «— trabalho terminado em 41%». Uma pausa para recarregar é esse push
e depois «A retomar o trabalho»; Carga completa não é enviado nesse caso. O regresso a casa provocado por um erro é anunciado pelo push do próprio erro.
A acoplar, Na base, Chuva e o regresso por bateria fraca continuam a disparar o evento do Home Assistant, mas não são enviados para o
telemóvel. «Erro» espera dez segundos pelo nome da falha.

**Cada notificação tem o seu próprio interruptor.** **Escolher notificações…** abre a lista completa das 31 mensagens — uma linha
por mensagem, cada uma com um interruptor, o texto exato que o telemóvel vai mostrar, e um botão **Testar** que envia essa única
mensagem para os seus telemóveis agora. Ligar todas / Desligar todas por grupo, Predefinições e uma caixa de pesquisa; a contagem ao lado do botão mostra
quantas estão ligadas. É uma lista única para toda a conta, guardada no Toolkit, por isso todos os navegadores veem o mesmo. Uma mensagem
só é enviada quando as Notificações push para a aplicação Home Assistant estão ligadas, o seu grupo está ligado e o seu próprio interruptor está ligado; a entidade de evento dispara
na mesma para todos os eventos. As mensagens e os seus botões chegam no idioma definido nas Definições. Os botões **Pausa, Retomar, Estação, Parar e voltar à estação, Cancelar
tarefa e Limpar erro** vão na notificação e usam o mesmo caminho de comandos dos botões do painel, por isso
precisam de **Permitir que o Home Assistant controle o robô**. Cada evento dispara também uma **entidade de evento** do Home Assistant por
robô, para as suas próprias automações e anúncios nas colunas.

As notificações não dependem do registo de eventos: são enviadas mesmo com «Registar eventos» desligado.

---

## Desligar

Desligue **Ativar Home Assistant e automações**. A publicação para e uma lista deixa-o escolher o que remover: os
dispositivos de robô e as suas entidades, e os painéis e a área Lawn (ambos marcados por predefinição). A integração MQTT,
o seu início de sessão e o broker Mosquitto só são propostos quando nada mais no Home Assistant usa MQTT, e vêm desmarcados
por predefinição — a ponte Zigbee ou os sensores de outra pessoa nunca vão com o Toolkit. No add-on, o próprio Mosquitto é
removido em Definições → Add-ons: o Home Assistant não deixa um add-on remover outros add-ons, e a lista indica-o
*(v2.8.1)*. As suas definições e o token são mantidos, por isso
voltar a ligar é um clique. Desligado fica desligado, também no add-on.

## Problemas?

**«Home Assistant already has an MQTT integration…»** — o Home Assistant permite apenas uma integração
MQTT, e nenhuma das entidades do seu robô chegou pela que ele tem, por isso ela aponta para um
broker diferente. Remova-a em **Settings → Devices & Services → MQTT**, depois desligue **Ativar Home Assistant e automações**
e volte a ligá-lo, com as remoções desmarcadas. Se acabou de ligar a publicação, espere alguns segundos e tente de novo primeiro.

**Nada aparece no Home Assistant** — confirme que **Ativar Home Assistant e automações** está ligado e que o painel
diz **Ligado.** com um número de entidades. O endereço do broker, o nome de utilizador e a palavra-passe são os suspeitos do costume.

**Faltam os botões e interruptores** — **Permitir que o Home Assistant controle o robô** está desligado.
Com isto desligado não são sequer publicados, por isso não há nada no Home Assistant para encontrar.

**«Home Assistant rejected the token»** — os tokens podem ser revogados e não sobrevivem a alguns restauros.
Crie um novo e cole-o de novo.

**«Este Toolkit não está a publicar: o broker não confirmou a ligação.»** — normalmente o início de sessão do broker foi
apagado no Home Assistant. Desligue **Ativar Home Assistant e automações** e volte a ligá-lo, com as remoções desmarcadas: ele repara que o início de sessão já não
funciona, cria um novo e volta a ligar. Um broker seu nunca é tocado.

Mais em **[Resolução de problemas](Troubleshooting-pt)**.
