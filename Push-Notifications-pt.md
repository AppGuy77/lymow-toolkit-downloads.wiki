🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · **🇵🇹 Português** · [🇨🇳 简体中文](Push-Notifications-zh) · [🇵🇱 Polski](Push-Notifications-pl) · [🇭🇷 Hrvatski](Push-Notifications-hr) · [🇸🇮 Slovenščina](Push-Notifications-sl) · [🇳🇴 Norsk bokmål](Push-Notifications-nb) · [🇲🇾 Bahasa Melayu](Push-Notifications-ms) · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Notificações push 🔔

Notificações no ecrã de bloqueio do seu telemóvel — **Corte iniciado**, **Zona concluída: Relvado da Frente**, **A regressar à estação para carregar — trabalho pendente**,
**Erro: …** — **sem aplicação para instalar e sem Home Assistant**. Passam pelo próprio navegador do seu
telemóvel, que é gratuito. *(v2.7.0)*

O Toolkit envia cada mensagem para o serviço de push integrado no seu telemóvel (gerido pela Google no Android,
pela Apple no iPhone, pela Mozilla no Firefox), encriptada de forma que só o seu telemóvel a consegue ler. Não há
conta em lado nenhum nem qualquer serviço de terceiros nosso pelo meio.

## Ligar — a partir do telemóvel

Abra **Definições → Acesso pelo telemóvel e notificações** *no telemóvel* e desça até **Notificações push**. A página verifica quatro coisas e mostra um ✅ ou
um ❌ com o que fazer em cada uma:

1. **Endereço seguro (https).** Os navegadores só permitem push numa página https, por isso abra o Toolkit pela
   sua **ligação remota** (o endereço `mower-xxxx.lymowtk.cc` — consulte **[Acesso remoto e o seu telemóvel](Remote-Access-and-Phone-pt)**),
   não pelo endereço de casa `http://192.168…`. Uma VPN não muda isto: continua a colocá-lo em http.
2. **Aberto a partir do ícone no ecrã principal.** Os telemóveis têm de correr o Toolkit a partir do seu ícone.
   - **Android:** toque em **Instalar neste telemóvel** — um toque, o telemóvel pede para instalar.
   - **iPhone:** a Apple não tem botão de instalar. Toque em **Mostre-me como adicionar o ícone** para ver os dois toques
     (Partilhar ⬆️ → **Adicionar ao ecrã principal**) e depois abra o Toolkit a partir do novo ícone. O interruptor
     desbloqueia-se por si.
3. **Este navegador suporta push.** O iPhone precisa de iOS 16.4 ou mais recente.
4. **Não dentro do Home Assistant.** A partir do add-on, abra antes a ligação remota.

A página mostra apenas o que se aplica ao dispositivo em que está: um telemóvel vê o seu próprio cartão para ligar e a
lista de telemóveis; um computador vê o **QR para configurar um telemóvel**, o endereço e o seu próprio cartão **Este
computador**.

Quando as quatro estiverem ✅, toque em **Ligar para este telemóvel**. O telemóvel pergunta uma vez se o Toolkit pode
mostrar notificações; responda Permitir. Esse telemóvel passa a aparecer em **Telemóveis que recebem notificações**, e
o canal liga-se.

## O que recebe, e onde o escolher

As **mesmas mensagens curtas** do canal do Home Assistant, da mesma lista: **Que
notificações → Escolher…** abre todas as mensagens, cada uma com o seu interruptor e um botão **Testar**. **Enviar
teste** na página envia um teste a todos os telemóveis da lista e reporta o que cada um respondeu.

**O conjunto** *(v2.8.5)*: **Corte iniciado** (com as zonas que está a cortar), **Zona concluída** (com o nome da zona),
**uma mensagem por cada ida à estação**, assim que se conhece o resultado — *A regressar à estação para carregar — trabalho pendente* (uma
pausa para recarga; «não retoma sozinho» quando não volta a sair por si), *— trabalho concluído*, *— trabalho cancelado* ou
*— trabalho terminado em N%* —, **A retomar o trabalho**, erros e avisos, intervenção manual necessária e **Carga completa**.
**Trabalho concluído** só quando o trabalho está realmente concluído (o progresso do próprio robô chegou ao fim); caso contrário,
**Trabalho terminado em N% — por concluir**. As próprias mensagens da Lymow para os mesmos eventos não são repetidas. **Em pausa**,
**Parado no jardim**, **Erro limpo**, **Toolkit atualizado** e **Várias passagens** (passagem concluída) foram desligadas uma única vez na
v2.8.5 — volte a ligar qualquer uma delas em **Que notificações**.

## As próprias mensagens da Lymow *(v2.8.1)*

As mensagens que a aplicação oficial Lymow recebe — **corte iniciado**, **chuva**, **falhas de carregamento** e as restantes — também
chegam aqui, pelo canal que estiver ligado, com o nome do robô como título e nas próprias palavras da Lymow. Cada evento é
**uma** notificação: quando a Lymow envia uma mensagem sobre alguma coisa, a mensagem do próprio Toolkit para o mesmo evento
não é enviada também. Não há um interruptor separado — as notificações estão ligadas ou desligadas.

Para isso, o Toolkit mantém o **Nível de notificações** do seu robô em **Todos** (Definições → Acesso pelo telemóvel e
notificações → **Notificações da própria Lymow**). É a mesma definição da aplicação oficial, por isso ambas mostram sempre
o mesmo valor, e está aí bloqueada porque o Toolkit também usa estas mensagens para acordar e agir (consulte
**[Dados avançados](Advanced-Data-Tab-pt)** → Tráfego na nuvem). O que chega ao seu telemóvel continua a ser escolhido em **Que
notificações**.

## As regras

- **Um canal de cada vez.** Ligar isto desliga as **notificações no telemóvel do Home Assistant**,
  e ligar essas desliga isto. A página diz qual está ativo.
- **Todos os telemóveis da lista recebem todas as mensagens** até premir **Remover** nesse telemóvel. A ideia são dois ou três
  telemóveis numa casa.
- **Um telemóvel que limpe os dados do navegador ou apague o ícone** é retirado da lista por si na
  primeira vez que uma mensagem não lhe chega, e a lista diz porquê. Volte a ligar a partir desse telemóvel.
- **Também computadores.** O Chrome, o Edge ou o Firefox de um PC podem recebê-las sem passo de instalação: prima
  **Ligar para este computador** nesse computador. Desde a **v2.8.1** não há um interruptor separado para os
  navegadores de computador. Um navegador que bloqueia push (o Brave, por exemplo) di-lo, com o que mudar, em vez de
  falhar em silêncio.
- **Endereço para os telemóveis.** A ligação remota, ou **O meu próprio endereço https** se corre o seu próprio https à
  frente do Toolkit (um proxy inverso com um certificado real). Um endereço http simples é recusado —
  o telemóvel também o recusaria.

## Resolução de problemas

- **O botão continua cinzento.** Leia a linha ❌ por cima dele: diz qual é a única coisa a corrigir.
- **«As notificações estão bloqueadas para este site nas definições do navegador — permita-as e tente de novo».** Respondeu Não permitir uma vez. Permita-as nas
  definições do navegador do telemóvel para o endereço do Toolkit e depois volte.
- **Um telemóvel deixou de receber mensagens.** Veja a sua linha: uma mensagem que não pôde ser entregue mostra
  aí o motivo. Se o serviço de push recusou a subscrição do telemóvel (a Apple diz
  *VapidPkHashMismatch*), o telemóvel renova-a sozinho da próxima vez que abrir o Toolkit a partir do ícone
  *(v2.8.1)*. Se a linha desapareceu, o telemóvel largou a sua subscrição — volte a ligar a partir desse
  telemóvel.
- **O iPhone não mostra nada.** Confirme que abriu o Toolkit a partir do ícone do ecrã principal e que o
  ícone foi adicionado a partir da ligação remota https (um ícone adicionado a partir do endereço de casa http não consegue receber
  push).
