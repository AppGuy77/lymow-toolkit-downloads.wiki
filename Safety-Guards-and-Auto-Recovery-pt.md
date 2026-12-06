🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · **🇵🇹 Português** · [🇨🇳 简体中文](Safety-Guards-and-Auto-Recovery-zh) · [🇵🇱 Polski](Safety-Guards-and-Auto-Recovery-pl) · [🇭🇷 Hrvatski](Safety-Guards-and-Auto-Recovery-hr) · [🇸🇮 Slovenščina](Safety-Guards-and-Auto-Recovery-sl) · [🇳🇴 Norsk bokmål](Safety-Guards-and-Auto-Recovery-nb) · [🇲🇾 Bahasa Melayu](Safety-Guards-and-Auto-Recovery-ms) · [🇮🇳 தமிழ்](Safety-Guards-and-Auto-Recovery-ta)

# Proteções de segurança e recuperação automática

🧰 **Apenas no Toolkit.** Isto corre em segundo plano, vigia tanto o **estado** do robô como os seus
**códigos de erro e de aviso**, e intervém automaticamente — pausando o corte quando as condições
pioram, e limpando falhas e retomando quando são os falsos alarmes do dia a dia.

Configure tudo em **[Definições](Settings-Tab-pt)**. Todas as opções têm um **?** que, ao passar o rato, as explica
em linguagem simples, e cada parte pode ser ligada ou desligada de forma independente. Com mais do que um robô,
**Mesmas definições para todos os robôs**, no topo de Avisos e erros *(v2.8.1)*, dá a todos os robôs um único conjunto
destas definições; desligado, escolhe numa lista os robôs que está a alterar, e cada gravação indica quais são.

> ### ⚠️ Leia isto antes de confiar em qualquer uma delas
> - **Só funciona enquanto o Toolkit estiver a correr.** É por isso que o serviço em segundo plano
>   sempre ativo é importante. Toolkit desligado = sem proteções.
> - **Não substitui a supervisão.** Nada aqui torna seguro deixar o robô sem vigilância
>   perto de pessoas, animais ou mãos. Consulte **[Segurança e isenção de responsabilidade](Safety-and-Disclaimer-pt)**.
> - **O próprio firmware do robô continua a ter a última palavra.** Recusa-se a mover-se enquanto
>   um perigo real — como estar levantado ou inclinado — persistir, independentemente do que o Toolkit peça. E é
>   exatamente como deve ser.

---

## Cada falha tem a sua própria definição de reinício

*(v1.46)* Em **Definições → Avisos e erros**, os erros e avisos que o robô pode comunicar estão
agrupados pela parte da máquina de onde vêm — **Lâminas e corte, Tração e rodas, Preso, patinagem e
obstáculos, Acoplamento, carregamento e bateria, Navegação e trajeto, RTK e posicionamento, Sensores e câmara, Paragens
internas e desconhecidas**, **Outras falhas** (todos os restantes códigos que o robô pode comunicar) e um grupo bloqueado **Crítico para a segurança (nunca reiniciado)**.
Abra uma categoria para ver o que cada falha significa e escolher duas coisas: se o Toolkit reinicia o
corte nesse caso, e **quantas vezes**.

Isso significa que um toque no para-choques pode tentar uma dúzia de vezes enquanto uma câmara avariada não tenta
de todo. Antes da v1.46, um único interruptor e uma única caixa de «máximo de tentativas de reinício» cobriam todas as falhas ao mesmo tempo.

**Uma falha que está DESLIGADA não é ignorada.** O robô continua a parar, continua a receber o alerta, e ainda
vai para o registo de eventos. O Toolkit simplesmente não a reinicia por si — que é exatamente como o
robô se comporta sem o Toolkit instalado.

### Ligadas por predefinição

A maioria das falhas reinicia por predefinição — **desligue** as que prefere ver
você mesmo. Estas começam **desligadas**: **Parado, sem código de falha reportado**, **Um código que o Toolkit não
reconhece** *(v2.8.0)*, **Sobrecorrente das lâminas (E#78)**, **A inicialização falhou repetidamente (E#85)**, **Lâminas
presas em relva densa (E#89)**, **Sobreaquecimento das lâminas (E#90)**, e os códigos que o Toolkit passou a nomear na v2.8.6 — falhas de bateria, de atualização, de WiFi, de Bluetooth, de mapa, de corredor e de sensores em **Outras falhas** — que continuam a comportar-se como um código não reconhecido (por isso só são reiniciados se tiver ligado **Um código que o Toolkit não reconhece**). Cada linha mostra se está ligada.

**Um código que o Toolkit não reconhece** abrange qualquer código de falha a que o Toolkit não sabe dar nome. Ninguém sabe dizer se
reiniciar com um código destes é seguro — dois deles acabaram por significar «fora do mapa» e levaram um robô contra uma
porta de garagem vezes sem conta — por isso não se lhe mexe, a menos que ligue a linha.

### Falhas que precisam sempre de si

**Levantado, elevação bloqueada, desnível perigoso, inclinação excessiva, fora dos limites, fora do mapa (#86, #87) e o planeador
de percurso a perder a posição do robô (#88)** *(as três últimas a partir da v2.8.0)*. Enquanto uma destas estiver ativa,
o Toolkit não envia **absolutamente nada** ao robô — não limpa o erro e não o reinicia.
O firmware parou por um motivo, e um robô levantado a reiniciar significa lâminas a girar onde estão
mãos. Não aparecem nas categorias, porque não há nada para configurar.

### Como funciona um reinício

O Toolkit **limpa o erro**, aguarda a contagem decrescente de **Esperar antes de reiniciar**, envia **Retomar**, e
repete até à contagem própria dessa falha antes de desistir e o alertar. Os alertas nomeiam a falha real —
p. ex. *«Sinal da câmara perdido (#32)»*.

Um reinício não consegue afastar uma falha real. Se a causa continuar lá, o robô simplesmente volta a parar,
que é para isso que serve a contagem de tentativas.

**Um incidente, uma contagem** *(v2.8.0)*. A mesma falha a regressar até 10 minutos depois do seu último reinício
continua a contagem desse reinício em vez de começar uma nova, e a contagem só recomeça ao fim de 30
segundos de corte real. Antes, qualquer retoma que andasse 3 segundos a repunha a zero, por isso um robô podia ser mandado
de novo contra o mesmo obstáculo vezes sem conta.

**A retoma é confirmada, não presumida** (v1.45.0). Enviar o comando e comunicar sucesso não é
a mesma coisa que o robô mover-se — antes da v1.45.0 o Toolkit fazia o primeiro, e depois de
uma plataforma de corte elevada apenas cerca de um robô em quatro voltava mesmo a arrancar. Agora vigia o
estado do próprio robô e **continua a reenviar até que o robô esteja mesmo a trabalhar**, registando depois o
resultado no registo de eventos: **`resume_confirmed`** com o número de tentativas que precisou, ou
**`resume_not_confirmed`** com o estado em que o robô ficou preso. Se o seu robô não reiniciar,
é essa segunda entrada que deve procurar — e vale a pena incluí-la se a reportar.

### O que mudou na v1.46

Estas tinham as suas próprias caixas e são agora a definição na linha da sua própria falha. As suas escolhas
existentes foram mantidas.

| Era | Agora |
|---|---|
| Incluir avisos das lâminas na monitorização | As linhas W#11 / W#12 / W#13 / W#32 em **Lâminas e corte** |
| Limpar automaticamente o encravamento do para-choques (E44) + Máx. de limpezas E44 | A linha **Para-choques encravado (E#44)** em Obstáculos e para-choques |
| Máx. de tentativas de reinício (um limite para tudo) | A contagem própria de cada falha |
| Com bateria fraca (#31), regressar à estação | A linha **Bateria fraca (E#31)** — regressa para carregar, por isso não tem contagem de tentativas |

**Motor sobreaquecido (E#2)** e **Sobreaquecimento das lâminas (W#11)** ficavam à sua espera desde a v1.46; desde a v1.55.0
reiniciam por predefinição como as outras falhas com nome — desligue as respetivas linhas se preferir verificá-las você mesmo.

### Recuperação de falhas RTK

Os **erros** de RTK e posicionamento do próprio firmware são agora linhas normais na lista de falhas, em **RTK e posicionamento**, reiniciados a menos que os exclua — já não há um interruptor separado no separador Mapa *(v1.55.0)*. O que têm de especial não muda: um fix mau é uma **condição, não um evento**, portanto limpar um enquanto o fix ainda está mau apenas o volta a levantar. O Toolkit espera por isso que o fix volte e **fique** antes de cada tentativa, e uma tentativa retida não custa nada. É algo diferente das guardas de precisão e de ligação abaixo — essas vigiam a qualidade medida e esperam que **recupere**, sem contar.

## 🛟 Levantar a plataforma para desprender

Um robô atolado em relva densa costuma comunicar um **encravamento das lâminas**; um que ficou preso no terreno
comunica **preso** ou um **deslize das rodas**. Em ambos os casos, levantar a plataforma de corte é normalmente tudo o que é preciso
para o deixar sair.

Com isto ligado, a recuperação passa a ser: **limpar o erro → levantar a plataforma até à sua altura máxima → retomar**.
Depois volta à sua altura normal assim que o robô estiver a cortar **de forma limpa** durante o tempo que
definiu — qualquer nova falha reinicia esse relógio, por isso a plataforma nunca é baixada logo de volta para o sítio
que a encravou.

| Definição | |
|---|---|
| **Levantar a plataforma para desprender** | Ligado/desligado — **desligado por predefinição**, já que altera a altura de corte no seu relvado |
| **Tentativas de elevar a plataforma** | 1–5, predefinição **2** |
| **Voltar à altura normal após** | Segundos de corte limpo, predefinição **90** |

- Usado **apenas** para falhas de encravamento / preso / deslize. Uma falha de para-choques, bateria, GPS ou câmara nunca levanta a
  plataforma — uma plataforma mais alta não resolve nenhuma dessas.
- **Limitado de propósito.** Assim que as suas tentativas se esgotam, o Toolkit para, deixa o robô em pausa e
  alerta-o. Uma lâmina genuinamente encravada, ou um robô realmente preso mesmo à altura máxima, não
  pode ser reiniciado para sempre.
- A altura é **sempre reposta** — incluindo se o corte terminar, se cancelar, ou se o Toolkit reiniciar
  a meio de um resgate. Nunca fica deixada elevada.
- Cada elevação e regresso fica no **Registo de eventos** com as alturas e o número da tentativa.

## Resistência das lâminas — encravamento, preso, sobrecorrente, sobreaquecimento

Apanha uma lâmina em dificuldade ou parada **mesmo quando o robô ainda se reporta como «A cortar»**.
Pausa o robô e recupera com as mesmas definições de cima.

Esta é a que salva um motor das lâminas de se cozinhar a si próprio em relva molhada e densa.

## Para-choques encravado (E#44)

O **falso alarme** mais comum nestas máquinas. A sua linha é **Para-choques encravado (E#44)** em **Preso,
patinagem e obstáculos → Obstáculos e para-choques**, ligada por predefinição: o toolkit **limpa-o e retoma**, até ao
número de tentativas dessa linha (1–100; em branco usa as **Tentativas** globais).

Desde a v1.45.0, espera primeiro por **Esperar antes de reiniciar (segundos)**, como todas as outras falhas. Antes
limpava instantaneamente, fosse qual fosse o valor que aí tivesse definido, o que fazia a definição parecer avariada.

## Preso / resistência («A libertar-se»)

«Preso: a libertar-se» é a **manobra própria** do robô: bateu em algo, recua, vira e tenta de novo — normalmente livre em segundos. **Parar o robô quando encontra resistência** dá-lhe primeiro **30 segundos** para se libertar sozinho, como faz a app oficial, e só o pausa se continuar preso depois disso. Todas as versões anteriores à v2.2.3 pausavam-no no instante em que esse estado surgia. Um código de bloqueio da lâmina (lâmina encravada) continua a ser tratado de imediato. Reiniciar depois é decidido pela linha «Robô preso: a tentar libertar-se» em Preso, a deslizar e obstáculos.

O registo de eventos anota o momento em que começa: **O robô encontrou resistência — deixa-se libertar**. Se o vir várias vezes por dia no mesmo ponto, esse ponto tem um obstáculo ou um rebordo em que o robô fica sempre preso.

## 🛰 Proteção de precisão RTK — Pausa por perda de RTK

Pausa o corte quando o **RTK é perdido** — sem posição, ou só GPS simples — e retoma quando recupera, para que não esteja a cortar
sem ter a certeza de onde está.

*(v2.14.9)* O seu interruptor, **Pausa por perda de RTK** (Mapa → Precisão RTK), é o **mesmo interruptor que a Pausa por perda de RTK na
aplicação oficial Lymow**, guardado no robô: ligue-o ou desligue-o em qualquer um dos dois e o outro mostra o mesmo. Com ele ligado, o robô também
para sozinho se o RTK continuar perdido (primeiro navega pela câmara durante até 30 minutos), e o Toolkit pausa o corte
assim que o RTK é perdido e retoma-o quando o RTK volta a estar bom. A linha por baixo do interruptor diz o que o robô reporta.

A proteção funciona sozinha: nada nas Definições precisa de estar ligado. Pode acrescentar gatilhos *(v2.14.11)*:

- **Pausar também com precisão fraca** — desligado por predefinição — com o seu limite **Pausar se a precisão for pior do que**: pausa enquanto
  o robô ainda tem RTK mas a sua estimativa de precisão é pior do que o limite (um robô com RTK fixo pode reportar
  ±0,40 m debaixo de árvores). Continuou ligado para si se tinha alterado o limite antes da v2.14.11. Um limite guardado numa zona ou
  corredor aplica-se aí de qualquer forma.
- **Pausar também em RTK flutuante** (a leitura Float do robô, cerca de 40 cm)
- **Pausar também sem posição** (nenhuma posição por satélite, ou só GPS simples com precisão de metros). Avaliada com duas leituras: o indicador de posicionamento do robô e o estado do próprio recetor RTK, que a proteção pede a cada poucos segundos — uma leitura recente Fixo ou Flutuante do recetor conta como posição, porque o indicador sozinho mostra Só GPS durante 5 a 30 segundos após cada saída da base enquanto o recetor continua Fixo com precisão centimétrica (v2.2.2)

As duas regras extra ficam a cinzento até a própria proteção estar ligada — uma opção nunca é ativável sem o
interruptor de que precisa, e um toque numa opção a cinzento nomeia esse interruptor. A janela mostra em direto o que
a proteção vê e faria, cada pausa é confirmada pelo estado Em pausa do próprio robô, e uma pausa que a proteção reteve
(dentro do raio de exclusão da estação, durante o acoplamento) ou não conseguiu confirmar é escrita no registo de
eventos.

Os limites podem ser definidos **por zona ou corredor** — rigorosos junto a uma estrada, folgados em campo aberto. Consulte
**[Mapas de calor RTK e da ligação](RTK-and-Link-Heat-Maps-pt)**.

**Estações num barracão ou garagem** *(v2.14.11)*: a posição costuma ser fraca mesmo junto à estação, por isso a proteção nunca pausa no
**corredor de acoplamento** do mapa, nem na saída da estação até à primeira posição boa do corte — sem nenhuma definição
necessária. **Ignorar perto da estação** acrescenta uma distância à sua escolha (até 15 m). Um limite que guardou no corredor de acoplamento
continua a aplicar-se aí.

Cada pausa e retoma é **registada com a localização e a precisão** do momento.

**A última palavra é sempre sua** *(v2.8.1)*: quando prime **Cancelar**, **Pausa** ou **Estação** enquanto a proteção RTK ou a
proteção da ligação mantém uma pausa sua, a proteção larga-a — não voltará a pôr o robô a trabalhar mais tarde quando o sinal
regressar. O registo de eventos indica-o («Retoma automática da proteção abandonada»).

**O seu Retomar também vence** *(v2.14.11)*: retome o robô — a partir da aplicação oficial, de outro Toolkit ou deste — enquanto
a proteção RTK ou a da ligação mantém uma pausa ou a faria, e essa proteção **suspende-se** em vez de o voltar a pausar. Volta a
vigiar assim que o seu sinal estiver bom durante alguns segundos, ou o robô estiver de novo na estação. O registo de eventos indica «Proteção
suspensa» e «Proteção novamente ativa».

**O que vê no ecrã** *(v2.14.11)*: uma pausa que a proteção enviou e o robô aceitou nunca é mostrada como «Não foi possível enviar
um comando», mesmo quando a cloud demora a confirmá-la (por exemplo com a aplicação oficial aberta na mesma conta)
— a resposta é o próprio estado Em pausa do robô. Um alerta que se repete aparece uma vez, com uma contagem (×3). Cada alteração às
definições de uma proteção fica no registo de eventos com o valor antigo e o novo.

## 📡 Proteção da ligação RTK

Uma proteção **separada e independente** que pausa o corte no momento em que a **ligação rádio entre a
estação base RTK e o robô cai**.

Este é o modo de falha em que um robô deixa de receber correções e **deriva para fora dos limites**,
e é um problema diferente de uma má posição por satélite — que é por isso que é uma proteção diferente.

- Ela **pausa no local**, espera, e **retoma automaticamente** assim que a ligação estiver estavelmente de volta.
- Deliberadamente **não acopla automaticamente**, porque o acoplamento também precisa da ligação.
- Opcional: *pausar também quando a ligação está apenas fraca*, não só totalmente caída.
- **Por zona e por corredor:** os pontos mortos LoRa acompanham o terreno, e em muitos deles o robô
  orienta-se bem pela câmara — por isso cada zona ou corredor pode manter a sua definição global (sem substituição, a predefinição) ou ser definido para **Só em queda total (ignorar sinal fraco)** ou **Nunca pausar aqui**. O mais rigoroso vence onde se
  sobrepõem, e uma definição por zona só pode alguma vez ser mais folgada do que a sua global.
- **Ignorar perto da estação:** uma estação numa garagem ou barracão é um ponto morto permanente; pode dizer à
  proteção para deixar o robô em paz dentro de uma distância definida dela (até 15 m), para que deixe de ficar preso no
  único sítio de onde tem de conseguir sair.

Ambas se definem no 📡 **Calor da ligação ⚙️** do mapa — consulte
**[Mapas de calor RTK e da ligação](RTK-and-Link-Heat-Maps-pt)**.

Corra-a a par da proteção de precisão, sozinha, ou nenhuma delas — cooperam, por isso nunca
lutam uma com a outra sobre quando retomar. Cada pausa e retoma é registada com a localização e
os valores da ligação.

## Bateria fraca (#31) → regressar à estação

Um erro de bateria fraca envia o robô a **carregar e depois retomar automaticamente**, em vez de o deixar
preso algures no quintal.

---

## O próprio «regressar à estação num erro» do robô 🏠

O seu robô tem a sua **própria** definição que o manda para casa no momento em que embate em qualquer erro. É a mesma
definição da aplicação oficial Lymow, e o Toolkit agora mostra-a e define-a (**Definições → Avisos e erros**)
para que as duas nunca possam discordar.

**Sobrepõe-se à retoma automática, e vence sempre.** O robô age em segundos após um erro, enquanto
a retoma automática espera deliberadamente (15 segundos por predefinição) antes de limpar e retomar. Por isso, com isto
ligado, o resultado habitual é um robô encontrado **a carregar na estação com um corte por terminar** em vez de
um que se pôs a andar de novo por si.

- Deixe-a **ligada** se prefere que um robô em apuros se estacione a si próprio, em segurança, em casa.
- **Desligue-a** se quer que a retoma automática o ponha a andar de novo onde parou.

Como as duas não podem funcionar ao mesmo tempo, **ligar Ativar Pausa automática de segurança desliga isto no
robô** — envia mesmo a ordem, e mostra o interruptor bloqueado em desligado com o motivo. Antes da v1.45.0 o
Toolkit dizia que o tinha feito, mas nunca enviava nada, por isso o robô continuava a conduzir-se sozinho para casa enquanto
o ecrã dizia o contrário.

De qualquer forma, o Toolkit regista a passagem de controlo no registo de eventos.

**Se depois manda o robô sair de novo é decisão sua, não do Toolkit.** A partir da v1.46.2, um
corte por terminar só é retomado depois de carregar quando **Recarregar e retomar** está ligado
(**Definições → Recarregar e retomar**, guardado no robô) — sai ao **seu** nível de «Retomar após
carregar até» e, com **Não incomodar** ligado, só entre a Hora de início e a Hora de fim do robô, tal como o próprio robô.
Com essa definição desligada, o corte fica estacionado até que o retome você mesmo.

**Acoplar é uma instrução.** Se mandar o robô para casa com o botão Estação, ele fica em casa mesmo
com o Recarregar e retomar ligado — a partir da v2.7.4 também depois de o Toolkit reiniciar ou ser atualizado, e um código
de falha na estação nunca é «limpo e retomado» para o tirar de lá. Só **Retomar**, ou iniciar um novo corte, o manda sair
de novo. Quando outro Toolkit ou aplicação continua a usar a mesma conta Lymow, o Toolkit não reinicia nada por si próprio
até isso terminar (uma faixa de aviso indica-o). Antes da v1.46.2 o Toolkit podia mandá-lo sair por si próprio depois de carregar — incluindo
quando o tinha acoplado de propósito, para o pôr fora da chuva.

## 📡 Sinal RTK fraco (E#15)

Um sinal RTK fraco é uma **condição, não um evento pontual**. Limpar a falha enquanto o sinal ainda está
fraco simplesmente volta a levantá-la, por isso a partir da v1.46.2 a recuperação **espera que a posição volte e se mantenha**
antes de limpar. As tentativas retidas durante a espera **não contam para o seu limite de tentativas**, por isso um
robô que perde a posição debaixo de uma árvore durante alguns minutos não é dado como perdido ao fim de três tentativas.

Desde a v1.55.0, o seu interruptor e a contagem de tentativas são uma linha normal, **Sinal RTK fraco (E#15)**, em **RTK e posicionamento**
em **Definições → Avisos e erros**.

## 🚫 Cancelar cortes não iniciados pelo Toolkit *(v2.8.1)*

Desligado por predefinição, em Avisos e erros. Quando está ligado, um corte **novo** iniciado à mão na aplicação oficial, com
o botão do próprio robô ou por outro Toolkit da conta é terminado em segundos, e **Depois de cancelar**
decide o que o robô faz: **Enviá-lo para a estação** (o trabalho é abandonado, por isso Recarregar e retomar não o consegue
fazer sair de novo) ou **Deixá-lo onde parou**. O Toolkit fica a saber do início pela própria mensagem «corte iniciado» da Lymow,
mesmo enquanto está desligado para poupar tráfego na nuvem.

**Nunca** é cancelado quando:
- foi este Toolkit a iniciá-lo (botões, os seus próprios agendamentos, modo frota, multimapa, Home Assistant através deste Toolkit);
- o robô continua a trabalhar depois de uma carga (Recarregar e retomar) ou depois de uma pausa;
- foi um **agendamento feito na aplicação oficial** a iniciá-lo — o Toolkit lê esses agendamentos do robô e também
  está atento à mensagem «Corte agendado iniciado» da Lymow, volta a ler a lista de agendamentos antes de cancelar o que quer que seja,
  e não cancela de todo se não a conseguir ler.

O registo de eventos diz o que aconteceu («🚫 Corte cancelado — não foi o Toolkit a iniciá-lo», e depois se o robô
o confirmou), e a lista de notificações tem a sua própria linha **Corte cancelado**. Deixe-o desligado se inicia cortes à mão
a partir da aplicação oficial ou se partilha a conta com um segundo Toolkit ou com o add-on do Home Assistant.

**A recuperação automática nunca volta a pôr a trabalhar um robô que está na estação** *(v2.8.1)*: uma falha que o robô
comunica enquanto está na estação fica a seu cargo, mesmo com a bateria cheia. *(v2.8.6)* **Carregamento não detetado (#51)**
conta como estar na estação — o registo de eventos indica que deve verificar os contactos de carregamento — e uma falha
no regresso à estação é retomada com o regresso à estação, nunca voltando a sair para cortar; uma falha a meio do corte
continua a retomar o corte.

## O que fica registado

Cada pausa de segurança, retoma automática e nova tentativa vai para o **Registo de eventos** em
**[Dados avançados](Advanced-Data-Tab-pt)**, com a sua data e hora, a localização e as leituras que
a desencadearam — e cada início, pausa e retoma diz quem o provocou. **Registar eventos** desligado esconde apenas os
códigos de erro e aviso do robô; tudo o resto é **sempre** registado.

**O registo é mantido em disco.** Sobrevive a reinícios, atualizações e ao fechar do navegador — por isso «o que fez
o Toolkit às 3 da manhã?» é uma pergunta a que consegue mesmo responder na manhã seguinte.

O **⬇️ Transferir (.txt)** nesse registo é o que deve anexar a um relatório de erro.

## Configuração inicial sugerida

| Proteção | Sugerido |
|---|---|
| Linha **Para-choques encravado (E#44)** | **Ligado** (a predefinição) — é quase sempre um falso alarme |
| Reinícios de falha | Agora tudo reinicia por predefinição — desligue as falhas que prefere ver você mesmo, e mantenha as **Tentativas** globais modestas (um punhado, não dezenas) |
| Resistência das lâminas (**Parar o robô quando surge uma falha a meio do corte** / **…quando encontra resistência**) | **Ligado** |
| Proteção de precisão RTK | **Ligada**, folgada globalmente, rigorosa em zonas junto a estradas ou desníveis |
| Proteção da ligação RTK | **Ligada** se alguma vez teve o robô a ficar offline a meio de um corte — depois isente os pontos mortos específicos que confirmou no mapa de calor da ligação |
| Linha **Bateria fraca (E#31)** — regressar à estação | **Ligado** |
| Levantar a plataforma para desprender | **Ligado** se corta relva alta ou terreno irregular — 2 tentativas, regresso a 90 s |

Comece conservador e depois olhe para o **Registo de eventos** ao fim de uma semana. Se uma proteção está a
pausar constantemente, o problema não é a proteção — está a dizer-lhe algo de real sobre aquele sítio.

---

## ⚠️ Ajude a melhorar isto

A recuperação de falhas precisa de **feedback do mundo real** — há mais códigos de erro por aí do que
qualquer relvado alguma vez irá produzir. Se o seu robô lançar um código e o Toolkit o tratar bem, ou
o tratar mal, diga-o, por favor:

- **Qual o código** (o Registo de eventos nomeia-o)
- **O que aconteceu** — recuperou, entrou em ciclo, ou desistiu?
- **O que esperava**

Publique-o no [grupo do Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/) ou abra uma
[issue](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). É genuinamente
assim que a lógica de recuperação fica melhor.
