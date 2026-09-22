🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · **🇵🇹 Português**

# Notificações push 🔔

Notificações no ecrã de bloqueio do seu telemóvel — **Trabalho iniciado**, **Relvado da Frente concluído**, **Na base, a carregar**,
**Erro: …** — **sem aplicação para instalar e sem Home Assistant**. Passam pelo próprio navegador do seu
telemóvel, que é gratuito. *(v2.7.0)*

O Toolkit envia cada mensagem para o serviço de push integrado no seu telemóvel (gerido pela Google no Android,
pela Apple no iPhone, pela Mozilla no Firefox), encriptada de forma que só o seu telemóvel a consegue ler. Não há
conta em lado nenhum nem qualquer serviço de terceiros nosso pelo meio.

## Ligar — a partir do telemóvel

Abra **Definições → Acesso pelo telemóvel e notificações** *no telemóvel* e desça até **Notificações push**. A página verifica quatro coisas e mostra um ✅ ou
um ❌ com o que fazer em cada uma:

1. **Um endereço seguro (https).** Os navegadores só permitem push numa página https, por isso abra o Toolkit pela
   sua **ligação remota** (o endereço `mower-xxxx.lymowtk.cc` — consulte **[Acesso remoto e o seu telemóvel](Remote-Access-and-Phone-pt)**),
   não pelo endereço de casa `http://192.168…`. Uma VPN não muda isto: continua a colocá-lo em http.
2. **Instalado no ecrã principal.** Os telemóveis têm de correr o Toolkit a partir do seu ícone.
   - **Android:** toque em **Instalar neste telemóvel** — um toque, o telemóvel pede para instalar.
   - **iPhone:** a Apple não tem botão de instalar. Toque em **Mostra-me como adicionar o ícone** para ver os dois toques
     (Partilhar ⬆️ → **Adicionar ao ecrã principal**) e depois abra o Toolkit a partir do novo ícone. O interruptor
     desbloqueia-se por si.
3. **Um navegador que suporte push.** O iPhone precisa de iOS 16.4 ou mais recente.
4. **Não dentro do Home Assistant.** A partir do add-on, abra antes a ligação remota.

A página mostra apenas o que se aplica ao dispositivo em que está: um telemóvel vê o seu próprio cartão para ligar e a
lista de telemóveis; um computador vê o **QR para configurar um telemóvel**, o endereço, o interruptor de computador e —
só enquanto os navegadores de computador estiverem permitidos — o seu próprio cartão **Este computador**.

Quando as quatro estiverem ✅, toque em **Ligar para este telemóvel**. O telemóvel pergunta uma vez se o Toolkit pode
mostrar notificações; responda Permitir. Esse telemóvel passa a aparecer em **Telemóveis que recebem notificações**, e
o canal liga-se.

## O que recebe, e onde o escolher

As **mesmas 31 mensagens curtas** do canal do Home Assistant, da mesma lista: **Que
notificações → Escolher…** abre todas as mensagens, cada uma com o seu interruptor e um botão **Testar**. **Enviar
teste** na página envia um teste a todos os telemóveis da lista e reporta o que cada um respondeu.

## As regras

- **Um canal de cada vez.** Ligar isto desliga as **notificações no telemóvel do Home Assistant**,
  e ligar essas desliga isto. A página diz qual está ativo.
- **Todos os telemóveis da lista recebem todas as mensagens** até premir **Remover** nesse telemóvel. A ideia são dois ou três
  telemóveis numa casa.
- **Um telemóvel que limpe os dados do navegador ou apague o ícone** é retirado da lista por si na
  primeira vez que uma mensagem não lhe chega, e a lista diz porquê. Volte a ligar a partir desse telemóvel.
- **Permitir navegadores de computador** deixa que o Chrome, o Edge ou o Firefox de um PC as recebam também,
  sem passo de instalação. Desligado por predefinição; os PCs que já estão na lista são ignorados enquanto
  estiver desligado. A partir da **v2.7.1** o interruptor faz efeito no momento em que o liga — ligue-o e
  depois **Ligar para este computador** — e um navegador que bloqueia push (o Brave, por exemplo) di-lo, com
  o que mudar, em vez de falhar em silêncio.
- **Endereço para os telemóveis.** A ligação remota, ou **O meu próprio endereço https** se corre o seu próprio https à
  frente do Toolkit (um proxy inverso com um certificado real). Um endereço http simples é recusado —
  o telemóvel também o recusaria.

## Resolução de problemas

- **O botão continua cinzento.** Leia a linha ❌ por cima dele: diz qual é a única coisa a corrigir.
- **«As notificações estão bloqueadas para este site».** Respondeu Não permitir uma vez. Permita-as nas
  definições do navegador do telemóvel para o endereço do Toolkit e depois volte.
- **Um telemóvel deixou de receber mensagens.** Veja a sua linha: uma mensagem que não pôde ser entregue mostra
  aí o motivo. Se a linha desapareceu, o telemóvel largou a sua subscrição — volte a ligar a partir desse
  telemóvel.
- **O iPhone não mostra nada.** Confirme que abriu o Toolkit a partir do ícone do ecrã principal e que o
  ícone foi adicionado a partir da ligação remota https (um ícone adicionado a partir do endereço de casa http não consegue receber
  push).
