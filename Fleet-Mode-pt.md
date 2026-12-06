🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · **🇵🇹 Português** · [🇨🇳 简体中文](Fleet-Mode-zh) · [🇵🇱 Polski](Fleet-Mode-pl) · [🇭🇷 Hrvatski](Fleet-Mode-hr) · [🇸🇮 Slovenščina](Fleet-Mode-sl) · [🇳🇴 Norsk bokmål](Fleet-Mode-nb) · [🇲🇾 Bahasa Melayu](Fleet-Mode-ms) · [🇮🇳 தமிழ்](Fleet-Mode-ta)

# Modo frota

O modo frota opera **dois ou mais robôs como um só**. É a razão de existir da v2. Tudo aqui precisa do interruptor 🚜
no cabeçalho, que só aparece quando a sua conta Lymow tem mais do que um robô.

## O interruptor

🚜 no cabeçalho. **Ligado:** todos os robôs da localização selecionada aparecem num só mapa e os controlos de corte atuam sobre a
frota. **Desligado:** o Toolkit de um só robô exatamente como antes, com o seletor de robô no cabeçalho. A escolha é
guardada no servidor, por isso sobrevive a reinícios, outros navegadores e atualizações.

## Localizações

**Definições → Localizações.** Crie locais com nome ("Casa", "Arrendamento") e atribua cada robô a um deles. O seletor de robô
do cabeçalho torna-se um **seletor de localização** em modo frota: o mapa, as câmaras, os seletores de frota e todos os seletores
de robô mostram apenas os robôs dessa localização. "Todas as localizações" mostra todos os robôs. Um robô que não atribuiu é
mostrado apenas em "Todas as localizações".

**Definições → Fuso horário → Fusos horários das localizações:** cada localização pode manter o seu próprio fuso. Os cortes agendados, a luz
noturna e os agendamentos da app oficial dos robôs desse local seguem-no. Deixe uma localização em "Fuso horário do Toolkit"
para usar o fuso acima; sem localizações, esse único fuso cobre todos os robôs.

## O mapa da frota

As zonas de todos os robôs num só mapa, o contorno de cada robô na **sua própria cor**, mais a sua posição em direto enquanto corta ou
a sua base quando está parado. O mapa ajusta-se à localização quando o abre. As sobreposições que ativar — área cortada,
frescura, calor de precisão, calor de ligação — são desenhadas para todos os robôs. A área cortada e a frescura vêm do histórico na nuvem
de cada robô, por isso todas as instalações mostram a mesma imagem.

**Cores dos robôs:** o ponto ao lado do nome de um robô no resumo é um seletor de cor. Uma cor que outro robô já
usa é recusada. A cor é guardada no servidor e usada no mapa, na legenda, no calendário e na grelha
de câmaras.

**A pílula de estado** sobre o mapa conta a frota: "1 A cortar · 1 A carregar · 0 Em pausa", mais A aguardar, A regressar à base,
Falha ou Comando quando um robô está nesse estado.

## Controlos de corte em modo frota

A barra flutuante mantém-se. O que muda é para onde vai um comando:

- **Iniciar corte:** o botão Iniciar corte está sempre na barra, mesmo enquanto outro robô está fora ou em pausa, para que possa enviar os robôs um de cada vez. Escolha zonas no mapa da frota — de qualquer robô — e cada zona é enviada ao robô que a possui. Nada escolhido = escolhe quais robôs cortam todas as suas zonas. De qualquer forma, o seletor só apresenta os robôs que podem começar agora — um que já está a cortar, a dirigir-se para a estação ou com um corte por terminar à espera de ser retomado não aparece na lista.
- **Quem corta o quê** *(v2.15.0)*: quando as zonas escolhidas estão no mapa de mais de um robô, Iniciar corte abre
  **Iniciar corte — quem corta o quê**: uma linha por parte do relvado com o robô que a corta (o seu próprio robô quando está
  livre; não é possível escolher um robô ocupado) e **Depois**, uma **segunda passagem** opcional por outro robô sobre o mesmo
  terreno — por exemplo, primeiro um Lymow One e depois um Lymow One Plus. A segunda passagem começa no momento em que o
  primeiro robô indica que essa zona está concluída; aguarda enquanto esse robô estiver ocupado ou no seu horário Não
  incomodar, e é descartada, com uma linha no registo de eventos, se o primeiro corte terminar sem concluir a zona ou ao
  fim de um dia.
- **Pausa, Retomar, Regressar à base, Cancelar tarefa, Limpar falha:** abre-se um seletor que lista **apenas os robôs a que a ação se aplica
  neste momento** — robôs a cortar para Pausa, em pausa para Retomar, com falha para Limpar falha. Toque para escolher,
  confirme. Um robô em pausa tem sempre um botão **Retomar**, em todas as páginas, mesmo enquanto outro robô está a cortar.
- A um robô que está a carregar com um **corte por terminar** é oferecido **Retomar**, nunca Iniciar corte (Iniciar deitaria fora
  o resto do corte). Regressar à base fica oculto enquanto um robô está a regressar, a carregar ou carregado.
- **Várias passagens** em modo frota: escolha zonas, defina as passagens, Iniciar — cada robô corre as suas próprias passagens múltiplas com as suas
  zonas.

Cada comando que a frota envia é registado no registo de eventos desse robô: "🧹 Limpeza da falha enviada — por Seletor de frota".

## Separadores por robô

Em modo frota, **Comando**, **Dados avançados** e **Definições** ganham um seletor **Robô** no topo, que lista os
robôs da localização selecionada. Escolha um robô e tudo no separador recarrega para ele: o Comando volta a ligar o seu
socket e a câmara, os Dados avançados recarregam todos os registos e painéis, as Definições recarregam as suas secções por robô (Avisos e
erros, Recarregar e retomar, Opções de corte, Mapas). Mudar a localização no cabeçalho volta a listar os seletores e move cada separador
para um robô dessa localização.

## O Calendário

O Calendário lista as zonas de todos os robôs. Escolha zonas de qualquer robô — cada um corre as suas — ou agende "todas as
zonas" para todos os robôs da localização. O agendamento é guardado por robô (uma cópia cada, ligadas entre si), por isso
Ativar / desativar, ▶ Agora, Ignorar e Eliminar atuam sobre a cópia de cada robô. As escolhas multi-mapa também são agrupadas por robô.

## Câmaras

- **Seletor de câmara:** a câmara do mapa tem uma lista de robôs — aponte-a para qualquer robô.
- **Grelha de câmaras:** 📷 no mapa em modo frota abre a câmara de todos os robôs de uma vez. Toque numa imagem para ver apenas
  essa câmara em ecrã inteiro (os outros feeds param); ⊞ Grelha traz a grelha de volta e reinicia-os. Cada mosaico tem a sua
  própria ligação **Auto / WiFi / 4G** (uma definição por robô, partilhada com o separador Comando e a câmara da Visão geral, guardada no servidor), um **✕** vermelho para largar um feed, um interruptor **Manter ligada** (essa
  câmara continua em direto quando a página está em segundo plano; as outras param e reiniciam quando regressa), o botão
  da luz, a pílula de telemetria e os botões de tarefa do próprio robô.
- **Fora de casa** (a ligação de acesso remoto, o Nabu Casa) cada mosaico usa logo a retransmissão do Toolkit em vez de tentar uma
  ligação direta que não consegue atravessar o túnel (v2.1.8) — as imagens chegam em segundos, e não ao fim de meio minuto.
- **Telemóveis:** a grelha tem uma coluna na vertical e duas colunas na horizontal; deslize para ver o resto. O ecrã inteiro é
  **apenas horizontal**: toque em ⛶ na vertical e a imagem é apresentada de lado até rodar o telemóvel; ao voltar
  à vertical o ecrã inteiro termina.
- Os feeds 4G usam o plano de dados do próprio robô. Não há limite do lado do Toolkit — cada mosaico decide por si.

## Guardar e enviar as definições de corte

No modo frota, **Guardar** sem nada selecionado aplica-se a **todas as zonas de cada robô no mapa**; com zonas selecionadas
pergunta **Zonas selecionadas** ou **Todas as zonas**, e as definições de cada zona vão para o robô a que ela pertence *(v2.10.3)*.
**Definições → Enviar para outros robôs** envia as definições de corte mostradas na Visão geral para todas as zonas dos robôs que escolher
(todos os robôs começam selecionados) com um só botão, **Enviar para todas as zonas**. A escrita em cada robô é lida de volta e
confirmada no respetivo registo de eventos. **Iniciar corte** sem nada selecionado continua a perguntar primeiro quais os robôs, para poder cortar todas as zonas
de apenas um.

## Avisos e erros (por robô)

**Retomar automaticamente após uma paragem** funciona agora por si só. Uma falha para o robô, o Toolkit aguarda o seu atraso, limpa
a falha e envia Retomar, até **Tentativas** vezes. A lista de falhas é onde **desliga uma falha**
(o robô fica então à sua espera) ou dá a uma o seu próprio número de tentativas. **Ativar pausa automática de segurança** governa apenas
se o Toolkit para o robô por si quando uma falha ou resistência surge a meio do corte. Todas as falhas são registadas pelo
nome, digam os interruptores o que disserem, com o que o Toolkit fez a respeito.
