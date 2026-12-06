🌐 [🇬🇧 English](Overview-Tab) · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · **🇵🇹 Português** · [🇨🇳 简体中文](Overview-Tab-zh) · [🇵🇱 Polski](Overview-Tab-pl) · [🇭🇷 Hrvatski](Overview-Tab-hr) · [🇸🇮 Slovenščina](Overview-Tab-sl) · [🇳🇴 Norsk bokmål](Overview-Tab-nb) · [🇲🇾 Bahasa Melayu](Overview-Tab-ms) · [🇮🇳 தமிழ்](Overview-Tab-ta)

# 📊 Separador Visão geral

O seu ecrã principal: estado em direto, o mapa e os controlos que fazem mesmo o robô mover-se.

> **Duas etiquetas usadas ao longo desta wiki**
> ✅ **Também na aplicação oficial** — altera uma definição real no robô ou na sua conta, por isso
> a aplicação oficial Lymow também a vê.
> 🧰 **Só no Toolkit** — a aplicação oficial não faz isto. Continua a atuar no seu robô real, mas
> apenas enquanto o Toolkit estiver a funcionar.

## Organizar a página 🧩 🧰 *(v2.9)*

**🔒 Disposição**, na extremidade direita da fila de separadores, desbloqueia a Visão geral (e, no seu próprio separador, o
Comando) para que a possa organizar. Cada carregamento da página começa bloqueado, para que nada se mova por engano, e sair
da página volta a bloqueá-la.

- Arraste uma secção pela sua pega **⠿**. O marcador indica onde vai ficar:
  - um **traço azul a atravessar a linha** — *Nova linha*: fica com uma linha só para si nesse ponto;
  - um **traço laranja numa secção** — *Mesma coluna*: empilha-se na coluna dessa secção, acima ou abaixo dela;
  - um **contorno laranja** com um traço de um dos lados — *Ao lado*: uma nova coluna junto dela, desse lado (até três
    colunas numa linha).
- Arraste o **limite entre duas colunas** para definir as larguras delas, e o **limite inferior** de uma secção para definir
  a sua altura (faça duplo clique nesse limite para anular).
- **Os itens da barra de estado** *(v2.9.2)*: enquanto a disposição está desbloqueada, a barra de estado do mapa mostra cada
  item como uma etiqueta — toque numa para a mostrar (✓) ou ocultar (+): GPS / RTK, Bateria, WiFi, 4G, Estado, Progresso do corte,
  Posição, Último corte concluído. O Comando mantém a sua própria escolha para as vistas de câmara; um telemóvel e um
  computador mantêm cada um a sua.
- A disposição é guardada no Toolkit, por isso todos os navegadores mostram a mesma página. Um telemóvel mostra uma só coluna,
  pela mesma ordem; rodado na horizontal, aproveita toda a sua largura.
- **Repor disposição** (visível enquanto está desbloqueada) devolve a página ao seu estado original.

**Num telemóvel** *(v2.9.2)*, na vertical ou na horizontal, o cabeçalho e os separadores ficam no menu **☰** no canto
superior direito — o seletor do robô e a sua ligação, os separadores, 🔒 Disposição, os botões de ajuda e de conta, e o
endereço desta rede — para que a página comece logo no topo.

## Barra de estado 🧰

Uma barra compacta no topo, que também aparece sobre a câmara em ecrã inteiro e sobre o mapa:

- **Marcador de precisão RTK** — verde = Fixo (precisão centimétrica), laranja = Flutuante (aproximada), vermelho = sem posição — com o valor em direto, p. ex. ±0,02 m. A cor é o veredicto do Toolkit a partir de duas leituras, o indicador de posicionamento do robô e o estado recente do próprio recetor RTK; quando discordam, o texto ao passar o rato pelo pino diz qual decidiu.
- **Bateria** — indicador e percentagem.
- **Estado** por palavras — A cortar, Em pausa, A regressar à estação, A carregar, Erro, e por aí adiante.
- Ícones de **WiFi** e **4G** — qual a ligação que o robô está realmente a usar.

- **% de progresso** do corte atual.
- **📡 débito da ligação** — bits por segundo em direto na ligação de rádio RTK.

## Painel 🧰

Os cartões **por cima do mapa** mostram as mesmas coisas por extenso: **Bateria**, **Estado**, **GPS / RTK**,
**WiFi / 4G** (a linha do WiFi primeiro, a do 4G por baixo), **Posição**, **Progresso do corte** e **Último corte
concluído**. Ao lado do título Painel há três botões: a **luz** redonda 💡 — a mesma que está na
câmara (acesa = ligada, escura = desligada, tracejada = o robô ainda não reportou a sua luz); toque nela para mudar
a luz, e veja o **[separador Comando](Remote-Tab-pt)** para saber como o Toolkit a confirma com o robô — a
📷 **câmara**, que abre a janela da câmara em direto deste robô (também no modo frota: só este robô, nunca
a grelha), e 🎯 **centrar**, que salta com o mapa para este robô. No modo frota cada linha tem os seus próprios três.

- **▾ / ▸ expande ou recolhe** o painel. Expandido mostra todos os cartões; recolhido mostra apenas os
  cartões que manteve, numa única faixa compacta com uma contagem — ou só a linha do título quando não manteve nenhum.
- **Toque num cartão para o manter.** Com o painel expandido, um toque mantém o cartão na vista recolhida e dá-lhe um
  contorno verde; toque de novo para o largar. Sem caixas de seleção. Bateria, Estado e GPS / RTK começam por estar
  mantidos; largue-os todos e nada volta por si.
- **O que é lembrado e onde.** Aberto ou fechado é uma escolha de visualização, por isso fica guardada neste dispositivo —
  aberto num computador, recolhido num telemóvel até decidir o contrário. Os cartões mantidos são guardados para
  esse robô no servidor, por isso todos os navegadores e telemóveis mostram a mesma faixa.
- **No modo frota** o painel é uma árvore: uma linha por robô, cada uma com o seu próprio ▾ / ▸, cor de
  contorno, luz 💡 e cartões. O botão Painel recolhe a árvore inteira numa só linha (quantos
  robôs); o botão de uma linha recolhe esse robô aos seus cartões mantidos.
- **Os cartões preenchem a largura** *(v2.9)*, e um cartão com mais para dizer recebe mais espaço.
- **Minimalista** *(v2.9)*, o interruptor no cabeçalho do painel, mostra apenas o título e o valor de cada cartão, numa linha quando cabem; os
  detalhes de um cartão estão na sua dica. Os telemóveis começam em Minimalista, e um telemóvel e um computador guardam cada
  um a sua própria escolha.

Se a ligação à nuvem da Lymow não estiver bem, o cabeçalho di-lo com honestidade —
«a voltar a ligar…», ou «outra aplicação está a usar esta conta» quando algo mais ocupou a
única ligação que a sua conta permite (consulte **[Resolução de problemas](Troubleshooting-pt)**).

## O mapa 🧰

As suas zonas RTK reais, desenhadas sobre imagens de satélite ou de mapa de ruas.

- **Satélite** e **Mapa de ruas** alternam de forma independente. Desligue **os dois** para esconder
  totalmente o fundo e mostrar apenas as suas zonas — completamente offline e muito mais limpo numa
  ligação lenta. A mesma escolha aplica-se ao minimapa nas vistas de câmara.
- **🔓 Desbloquear imagens** / **🔒 Bloquear imagens** — as fotografias de satélite costumam estar desviadas cerca de um metro. Desbloqueie,
  **arraste a fotografia** até ficar alinhada com as suas zonas reais e volte a bloqueá-la. **As suas zonas
  nunca se movem — só a imagem de fundo**. O alinhamento é **uma única definição por local e
  fornecedor de imagens**: todos os robôs desse jardim, todos os navegadores, os minimapas da câmara e a ligação do telemóvel usam
  o mesmo (um robô sem local atribuído partilha um alinhamento para toda a conta). Com
  **duas ou mais bases RTK**, cada base tem o seu próprio alinhamento *(v2.8.0)* — consulte
  **[Múltiplas bases RTK](RTK-and-Link-Heat-Maps-pt)**; a etiqueta junto ao cadeado indica então para que base
  está alinhado.
- O robô, a estação e a estação base RTK são desenhados ao **tamanho real** (o robô tem 22 polegadas
  de largura) e mantêm as proporções corretas à medida que amplia. O robô desliza suavemente entre
  atualizações de GPS em vez de saltar.
- **📷 Ícone da câmara** (canto superior direito) abre a vista em direto sem sair do mapa. A câmara já não é apenas para visualização: **Iniciar corte / Pausa / Retomar**, **Estação** (que passa a **⚠ Limpar falha** quando há um erro) e **Cancelar tarefa** ficam mesmo sobre a imagem, para que possa agir sobre o que vê — limpar um erro, enviar para a estação, cancelar — sem fechar a câmara. Um aviso indica-lhe se o robô parou devido a um erro. Um interruptor **Manter a câmara ligada** (na janela emergente e no seu ecrã inteiro) mantém a vista em direto a funcionar quando clica noutra janela ou a minimiza, em vez de parar para poupar dados — afeta apenas esta câmara, nunca o controlo remoto, e em 4G continua a usar dados móveis enquanto a janela está oculta.
- **🎯 Centrar no robô** (mesmo por baixo do ícone da câmara) salta com o mapa para o robô e amplia
  sobre ele — para quando se deslocou para ver toda a propriedade, ou está ampliado numa zona e não
  encontra a máquina. No modo frota, com vários robôs no mesmo mapa, abre um seletor para escolher em que robô centrar; um robô que ainda não comunicou uma posição em direto aparece, mas a cinzento. Só move o mapa: o robô não é tocado, e as suas sobreposições e o alinhamento das
  imagens ficam como estavam. Só amplia **para dentro**, por isso tocar quando já está perto volta a
  centrar sem o puxar para trás, e não continua a seguir depois disso.

### As definições do mapa recolhem-se

Todos os controlos do mapa ficam num único contentor **Definições do mapa** por cima do mapa — o fundo e as
imagens (Satélite, Mapa de ruas, fornecedor, bloqueio das imagens, mapas adicionais, recarregar) e as sobreposições
(Cortado, Calor de precisão, Calor da ligação, Frescura, Marcação no erro). Recolhe-se até à linha do título com o ▸
ao lado do nome. Recolher esconde os controlos, não a pintura: uma sobreposição que ligou continua no
mapa. *(v2.9.2)* O estado aberto ou fechado é guardado para todos os telemóveis ou para todos os computadores, por isso todos
os seus telemóveis mostram o mesmo; fechado num telemóvel para começar. Em ecrã inteiro, o mapa ocupa o ecrã todo e estes
botões ficam por baixo da barra de estado.

### Sobreposições do mapa

### O seletor de robô

O menu pendente no topo escolhe qual o robô que o Toolkit está a controlar — todos os separadores o seguem. A
palavra a seguir ao nome indica a disponibilidade desse robô. Desde a **v1.48.2** é reavaliada à medida que usa o
Toolkit e, enquanto está ligado, vem de dados que estão mesmo a chegar desse robô; antes disso era lida uma vez no
arranque e nunca mais, por isso um robô que estivesse a dormir nesse momento podia mostrar **(offline)** enquanto o
Toolkit estivesse em funcionamento, com os seus dados em direto no ecrã. Se o estado não puder ser confirmado, o
nome é mostrado sozinho em vez de uma palavra que não se possa garantir.

Uma fila de interruptores controla o que é pintado por cima. Cada um lembra-se de se o deixou ligado.

| Sobreposição | O que mostra |
|---|---|
| **Cortado** | A área realmente cortada, tal como o próprio robô a comunica — incluindo os pedaços por cortar |
| **🛰 Calor de precisão** | Quão boa é a posição de GPS/RTK em toda a sua propriedade |
| **📡 Calor da ligação** | Quão saudável é a ligação de rádio entre a estação base RTK ↔ robô em cada ponto |
| **Frescura** | Cada zona colorida consoante há quanto tempo foi totalmente cortada pela última vez |
| **📍 Marcação no erro** | Coloca um marcador onde um robô encontrou um código de falha que você escolheu — em toda a frota |

**Calor de precisão** e **Calor da ligação** têm a sua própria página:
**[Mapas de calor de RTK e da ligação](RTK-and-Link-Heat-Maps-pt)**. A **Frescura** é abordada em
**[Calendário e agendamento](Calendar-and-Scheduling-pt)**.

### A sobreposição Cortado em detalhe

É esta que lhe mostra **faixas por cortar e sobreposição**.

- Pinta **o terreno que o robô comunica ter cortado** — não é uma estimativa, nem um rasto fino de
  pontos amostrados. Usa o relato do próprio robô sobre a área cortada, o mesmo que a aplicação Lymow
  desenha, e isso inclui os **pedaços por cortar deixados dentro de uma zona**, que transparecem
  para que veja exatamente o que ficou por fazer.
- **Acompanha enquanto o corte ainda decorre**, por isso pode ver o relvado a preencher-se em vez de
  esperar que o corte termine.
- Apenas onde o robô corta mesmo (dentro das suas zonas), a **azul** quando atravessa um corredor, e
  **nunca** dentro de zonas proibidas ou em terreno aberto.
- **A pintura mostra apenas o que o seu robô comunicou ter cortado.** Até à v1.48.1, uma zona ficava
  preenchida por completo no momento em que o robô dizia tê-la terminado — o que cobria terreno onde o
  robô nunca chegou: à volta de obstáculos, faixas que saltou, cantos onde não conseguiu entrar. Desde
  a **v1.48.2** esse preenchimento da zona inteira desapareceu, por isso uma zona terminada pode
  mostrar falhas reais. Isto é propositado: uma falha no mapa é uma falha no relvado. Aplica-se tanto
  aos cortes normais como aos de corte cruzado.
- Mostra a **sessão de corte atual**, e sobrevive a pausas e a recargas a meio do corte.
- **Desde a v1.47, um novo corte limpa a pintura apenas das zonas que esse corte vai realmente
  cortar** — quer tenha partido do Toolkit, da aplicação oficial ou de um agendamento. Corte a frente
  e as traseiras ficam exatamente como as deixou. Antes da v1.47, qualquer corte limpava o mapa
  inteiro desse robô.
- **A passagem cruzada de um corte cruzado é pintada com a sua própria cor** (laranja por
  predefinição), por cima da primeira passagem, para que uma faixa a que ainda não chegou continue a
  aparecer como cortada por baixo e se destaque. A cor e a sua transparência definem-se ao lado da
  caixa **Corte cruzado** — consulte [Definições de corte](Cutting-Settings-Explained-pt). Ambas as
  cores permanecem no mapa depois do corte, incluindo após um cancelamento e um regresso à estação.
- A **amostra de cor** ao lado do interruptor é o quadrado que mostra a cor de pintura que escolheu;
  clique nela para a alterar. A sua escolha é guardada em todos os navegadores.
- O **botão 🗑️** apaga a pintura à mão. Essa eliminação é **permanente** — não volta a aparecer
  mais tarde, e sobrevive a reinícios — até voltar a cortar.
- Desligar o interruptor **apenas esconde** a pintura. O registo continua em segundo plano.
- Mantida **por robô**, e sobrevive a deslocações, ampliações, religações, reinícios da aplicação e
  troca de robôs.

**Cortes iniciados a partir da aplicação oficial Lymow.** Quando um corte é iniciado a partir da
aplicação oficial — ou por um agendamento definido dentro dela — o robô nunca diz ao Toolkit que
zonas esse corte vai cobrir; apenas comunica as zonas à medida que as termina. Os cortes iniciados a
partir do Toolkit não são afetados. Na prática: se um corte iniciado pela aplicação for cancelado a
meio, o Toolkit não consegue saber a que zona pertence essa pintura parcial, por isso é limpa quando
o corte seguinte começa em vez de ser mantida. As zonas que terminam são registadas corretamente em
qualquer dos casos.

### Marcação no erro em detalhe 🧰

O interruptor **📍 Marcação no erro** coloca um **marcador colorido e tocável no mapa no ponto exato onde um robô encontrou uma falha** — assim pode dirigir-se diretamente ao ponto problemático do seu relvado em vez de adivinhar onde ocorreu um erro.

- Abra o seu **⚙️** e escolha os **códigos de erro ou de aviso** que lhe interessam (por exemplo *E#44 — Para-choques encravado*). A lista é o mesmo catálogo de falhas que o robô comunica, por isso nunca se desvia. Prima **＋** para adicionar um código, **✕** para remover um e, depois, **Guardar**.
- Os códigos e a cor do marcador são **globais — aplicam-se a cada robô**. Isto é o modo frota: as falhas de cada robô aparecem **em direto** no único mapa partilhado, e cada marcador está **identificado com o robô** que a originou (passe o cursor sobre um marcador, ou toque-lhe, para ver qual é), de modo que marcadores sobrepostos nunca são ambíguos.
- Cada falha é marcada **onde o robô estava** quando aconteceu — a mesma posição do seu ícone no mapa *(v2.9)*. Quando
  esse momento não trazia posição, o marcador usa a **última posição conhecida** do robô e é assinalado como **aproximado**
  (um contorno tracejado e um `~` no rótulo). Nunca inventa uma posição.
- **Cada ocorrência é marcada** *(v2.9)*. O mesmo código no mesmo ponto junta-se num só marcador (**E16 ×3**, com todas as
  horas na sua janela emergente); outro ponto recebe o seu próprio marcador.
- As falhas são marcadas a partir do momento em que **ativa a sobreposição**; não há marcação retroativa de falhas mais
  antigas. Os marcadores **mantêm-se após recarregamentos e reinícios**, também para robôs que não estão ligados.
- No modo frota com duas ou mais bases RTK, os marcadores acompanham as zonas do seu robô. Um mapa sem posição GPS diz porque
  não consegue marcar, e se a leitura das falhas falhar, isso também é indicado.
- Uma única **cor de marcador** para todas as falhas, definida no ⚙️ como as restantes cores do mapa, e guardada entre navegadores. Toque num marcador para ver o robô, o código, a hora e a posição exata.

### O mapa lembra-se de onde o deixou *(v1.47)*

A sua deslocação e ampliação são guardadas **por robô**, por isso abrir o Toolkit coloca-o de volta
onde estava em vez de saltar para a vista de todo o terreno. O **botão 🔄️**, mesmo por baixo do
botão de ecrã inteiro, repõe a vista de novo em todo o terreno.

### Pré-visualização do ângulo de corte ✔️

Quando seleciona várias zonas ao mesmo tempo, as pré-visualizações do ângulo de corte e do corte
cruzado desenham **o ângulo próprio de cada zona** em vez de impor um único ângulo comum a todas — por
isso uma pré-visualização em xadrez com várias zonas é realmente exata.

### Selecionar zonas para cortar ✅

Toque nas zonas no mapa para as selecionar.

- **Sem limites artificiais.** O Toolkit deixa-o selecionar e cortar **qualquer** zona — incluindo
  zonas de mais do que um mapa e zonas que acabou de unir na aplicação oficial e que ainda não têm
  nome. Não escurece nem bloqueia zonas como «inalcançáveis». Uma zona é cortável sempre que o
  **robô** a tiver ativada, que é a mesma regra que a aplicação oficial usa. Se o robô realmente não
  conseguir chegar a algum sítio, é *ele* que comunica «Zona inacessível» — essa decisão pertence ao
  firmware da Lymow, não ao Toolkit.
- **Mudar o nome de uma zona — sem Bluetooth.** Selecione uma zona e prima **Mudar o nome da zona**. O novo
  nome vai para o robô através da nuvem (o mesmo canal que a aplicação oficial usa), e o Toolkit **lê o
  mapa de volta** para confirmar que foi aplicado antes de dar como concluído. Prático para dar nome a
  uma zona acabada de unir. A mudança de nome aparece também na aplicação oficial.

Mais: **[Mapas, zonas e cópias de segurança](Maps-Zones-and-Backups-pt)**.

## Barra de controlo flutuante 🧰 — isto move o robô real

Três botões grandes fixados na parte inferior do ecrã, para que fiquem no sítio enquanto desloca a página:

- **Iniciar corte / Pausa / Retomar** — um único botão que segue o estado do robô. Se um corte se
  **interrompeu a meio** — voltou para carregar, ou o seu próprio regresso por erro o levou para casa —
  aparece **Retomar**, e não Iniciar corte, porque a tarefa não está terminada. (Iniciar corte aí
  começaria um corte totalmente novo e deitaria fora o resto do corte.) Enquanto o robô está a
  **conduzir para a estação**, a única opção é **Pausa**.
- **🏠 Estação** — manda-o para casa, oferecendo *Estação — recarregar e retomar* ou *Estação e cancelar — regressar e abandonar*. Passa
  automaticamente a **⚠ Limpar falha** quando o robô tem um erro, para que o possa limpar a partir do
  mesmo sítio.
- **Cancelar tarefa** — para o corte onde está, sem acoplar. Mantém-se disponível para um corte por
  terminar que esteja parado na estação, para que o possa deitar fora em vez de o retomar.

Um corte por terminar aparece também como **Corte em espera** com o ponto a que chegou, em vez do resultado do corte anterior.

**Os alertas nesta página são apenas para erros** — erros e avisos do robô, e as tentativas do
Toolkit de os limpar e retomar. Os eventos de rotina (corte iniciado, acoplado, definições gravadas)
vão para o **[Registo de eventos](Advanced-Data-Tab-pt)** sem o interromper.

Todas as ações que importam (Iniciar, Cancelar, Estação) pedem primeiro uma confirmação rápida, e as
confirmações aparecem no **centro do ecrã** para que não se possam esconder atrás de nada.

## Definições do robô — ao lado do mapa ✂️

As quatro definições com que todos os cortes são feitos ficam na sua própria coluna **à direita do mapa** num
ecrã largo (por baixo dele num telemóvel): **Altura de corte**, **Velocidade das lâminas** (Eco / Normal / Potente / Turbo
em quatro botões), **Velocidade de corte** e **Espaçamento das passagens**. **Guardar** pergunta **Zonas selecionadas** ou **Todas as zonas**
quando há zonas selecionadas; sem nada selecionado guarda em todas as zonas *(v2.10.3)*. Lê os valores de volta do
robô antes de dizer que foram aplicados. Enquanto a vista **Tabela** das Definições de corte está visível *(v2.14.5)*, esta coluna
fica oculta — as suas quatro definições são as primeiras colunas da tabela — e o mapa e a tabela ocupam toda a largura; durante
um corte só fica **Só este corte**. Volta quando muda para Formulário ou fecha o painel.

### Só este corte *(v2.13.1)* ✅

Enquanto um corte está em curso, um painel **Só este corte** fica no topo das Definições do robô: **Altura de corte**, **Velocidade das lâminas**
e **Velocidade de corte** para o corte que está a decorrer — todas as zonas dele — sem tocar nas definições de zona que tem guardadas. São
as definições de «tarefa em curso» da aplicação oficial. Prima **Aplicar a este corte**: se o robô estiver a cortar, o Toolkit
**pausa-o, faz a alteração e retoma**; se já estiver em pausa, a alteração é aplicada e ele **fica em pausa** para que
o retome quando estiver pronto. O painel diz se o robô **aceitou ou recusou** a alteração — é o robô que decide,
o Toolkit nunca diz apenas «enviado». Um robô parado por uma falha tem de ser limpo primeiro.

## Definições de corte ✂️

A caixa **Corte e agendamento** — por baixo do mapa num ecrã largo, depois das definições do robô num telemóvel —
contém o botão **Parâmetros de corte**, **Agendar um corte**, **Várias passagens (recuperação)** e **Ajustar o desvio do ângulo
de corte**. Os parâmetros de corte abrem tudo o resto sobre *como* corta, em quatro grupos que se
abrem ou fecham com o ▸ junto aos nomes — **Padrão de corte** (padrão, ângulo,
ordem de corte, pré-visualização das faixas em direto), **Obstáculos**, **Perímetro** (voltas de bordo e direção) e
**Definições dos corredores**. Cada grupo lembra-se se o deixou aberto, neste dispositivo. Um só
botão **Guardar** mantém o que alterou, e o robô usa-o a partir do próximo corte.

**Formulário ou Tabela** *(v2.13)*: o comutador no topo das Definições de corte. **Formulário** é o painel descrito acima.
**Tabela** mostra cada zona como uma linha e cada definição de corte como uma coluna, com uma linha **Todas as zonas** no topo, para
poder comparar zonas e alterar várias de uma vez — prima Guardar e cada célula alterada vai para a sua zona, uma alteração na
linha Todas as zonas para todas as zonas. O valor próprio de uma zona fica marcado a verde, uma célula por guardar a laranja (um contador ao lado do
comutador diz quantas), e o ângulo do corte cruzado só aparece numa linha em Xadrez. Toque no nome de uma coluna (num telemóvel, no nome de uma
definição) para **ordenar** as zonas por ela, e toque de novo para inverter *(v2.14.5)*; ou arraste uma zona pela sua pega **⇅** para
a pôr onde quiser. A ordem é memorizada para todos os navegadores e telemóveis e não altera a ordem pela qual o robô
corta. Passe o rato ou toque no nome de uma zona para ver **as suas linhas de corte** no ângulo que a tabela mostra; enquanto altera o seu Ângulo
de corte, Padrão ou Ângulo do corte cruzado, a imagem fica ao lado da caixa e acompanha o que escreve — num telemóvel, acima do
teclado *(v2.14.5)*. Num telemóvel a grelha fica de lado com os nomes das definições fixos; em modo frota cada
robô tem a sua própria tabela. A escolha é memorizada.

Há uma regra que decide se uma definição é guardada em zonas específicas ou em tudo, e vale a pena
percebê-la antes de alterar seja o que for:

👉 **[Definições de corte explicadas](Cutting-Settings-Explained-pt)**

## Corte em várias passagens (recuperação) ⧉ 🧰

Para relva alta ou crescida: corte as zonas selecionadas **várias vezes numa só execução**, cada
passagem à sua **própria altura de corte**, para baixar a relva gradualmente em vez de a escalpelar.

- Ligue **⧉ Várias passagens (recuperação)** por baixo dos controlos do mapa.
- Arraste **Número de passagens** (1–9) — aparecem essas barras de altura de corte, uma por passagem.
- Opcionalmente, marque **Cortar cada passagem com um ângulo diferente** para um acabamento cruzado
  mais limpo.
- **Perímetro (bordadura)** controla quando a bordadura é cortada: **Todas as passagens (recomendado)** (predefinição),
  **Apenas na primeira passagem** ou **Apenas na última passagem**.
- Cada passagem pode também ter o seu próprio **espaçamento das passagens**, **velocidade de corte**,
  **velocidade das lâminas** e **padrão** — não apenas a altura. Cada passagem é configurada no robô e
  confirmada antes de começar a cortar e, se uma passagem não puder ser configurada, a execução
  **para e diz-lhe qual a definição que falhou** em vez de a cortar com as definições da passagem
  anterior.
- Prima **Iniciar corte**. Corre **no seu computador** — pode fechar a página. O cartão de progresso
  mostra **Passagem X/N** e a percentagem geral.
- **Não conduz para casa entre passagens.** O robô regressa normalmente à estação assim que um corte
  termina; entre passagens essa viagem não corta nada, por isso o Toolkit retoma a passagem seguinte a
  partir de onde o robô está. Se a bateria estiver mesmo fraca, é-lhe permitido ir carregar como de
  costume.
- A sua altura e ângulo de corte guardados são **repostos automaticamente** quando a execução termina
  ou é cancelada.
- **Horário Não incomodar** *(v2.13)*: se começar a meio de um corte, a própria tarefa do robô fica intocada (o robô para
  durante esse período), a passagem seguinte espera até ele terminar e, se o robô não tiver continuado sozinho alguns minutos
  depois de terminar, o Toolkit envia-o de volta para acabar. O Registo de eventos diz quando o horário começou.

## Usar vários mapas 🧩 🧰

Sobreponha as zonas de outro mapa guardado ao atual, toque em zonas de **ambos** os mapas pela ordem
que quiser e corte-as todas numa só execução. Ambos os mapas têm de usar a mesma estação e a mesma
estação base RTK para ficarem alinhados. A aplicação oficial não consegue cortar entre mapas de todo.
Consulte **[Mapas, zonas e cópias de segurança](Maps-Zones-and-Backups-pt)**.

## Segurança com vários robôs 🔒 🧰

Se tiver mais do que um robô, o mapa de cada robô é mantido isolado. Trocar de robô mostra **«A
carregar o mapa atual deste robô…»** até chegar o mapa em direto do próprio robô, para que um comando
nunca possa ser enviado contra o mapa de outro robô — o que poderia fazer um robô perder a sua
posição.

## Conclusão, histórico e notificações 🧰

- **Conclusão exata.** Quando um corte termina, o Toolkit lê o **relatório de fim de tarefa do próprio
  robô** — por isso obtém a percentagem exata de conclusão e se **Concluiu** ou foi **Cancelado**, e
  não uma estimativa. Cada corte terminado (percentagem, área, tempo de execução) é guardado no seu
  histórico.
- **Notificações** no momento em que o robô começa a cortar, faz uma pausa, retoma, regressa à
  estação ou começa a carregar — além dos alertas do próprio robô, como chuva detetada → a regressar à
  estação, problemas de carregamento e novo firmware disponível.

## Diagnóstico em direto 🧰

Por baixo do mapa: **estado do motor e das lâminas** (sobreaquecimento, encravamento/resistência,
sobrecorrente, preso, elevação/inclinação) em linguagem simples, além das leituras de **RTK/GPS** e de
**rede/rede móvel**. O conjunto completo está em **[Dados avançados](Advanced-Data-Tab-pt)**.
