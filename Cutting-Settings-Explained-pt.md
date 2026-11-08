🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · **🇵🇹 Português** · [🇨🇳 简体中文](Cutting-Settings-Explained-zh) · [🇵🇱 Polski](Cutting-Settings-Explained-pl) · [🇭🇷 Hrvatski](Cutting-Settings-Explained-hr) · [🇸🇮 Slovenščina](Cutting-Settings-Explained-sl) · [🇳🇴 Norsk bokmål](Cutting-Settings-Explained-nb) · [🇲🇾 Bahasa Melayu](Cutting-Settings-Explained-ms) · [🇮🇳 தமிழ்](Cutting-Settings-Explained-ta)

# Definições de corte explicadas

Abra as **Definições de corte** a partir do mapa no **[separador Visão geral](Overview-Tab-pt)**. Está tudo em
comandos deslizantes (fácil no telemóvel), com uma **pré-visualização em direto do ângulo de corte** que desenha as faixas de corte nas
suas zonas à medida que arrasta.

Um só botão **Guardar** guarda o que alterou, e as suas escolhas ficam **memorizadas** —
não voltam aos valores antigos e sobrevivem a um navegador novo.

**Vista Tabela** *(v2.13)*: o comutador **Formulário / Tabela** no topo mostra cada zona como uma linha e cada definição como uma
coluna, com uma linha **Todas as zonas** no topo. Altere as células que quiser e prima Guardar — cada célula alterada vai para a sua
zona, uma alteração na linha Todas as zonas para todas as zonas. O valor próprio de uma zona fica marcado a verde, uma célula por guardar a laranja. Toque no
nome de uma coluna (num telemóvel, no nome de uma definição) para ordenar as zonas por ela, ou arraste uma zona pela sua pega **⇅** (uma ordem
de apresentação; não altera a ordem pela qual o robô corta). Passe o rato ou toque no nome de uma zona para ver as suas linhas de corte; acompanham
o ângulo enquanto o escreve *(v2.14.5)*.

> **Nada aqui altera um corte que já esteja a decorrer.** *(v1.47.1)* O robô guarda estas
> definições e usa-as a partir do **próximo** corte — é assim que a máquina funciona, não é uma limitação do
> Toolkit. Para experimentar uma definição diferente na relva que está a cortar agora: pare o corte, guarde e
> volte a iniciá-lo. As versões anteriores tinham um botão **Aplicar ao robô** que dava a entender o contrário; foi
> removido, juntamente com a divisão entre definições «em direto» e «de mapa».

---

## 🔑 A única regra que decide onde vai cada definição

> **Nada selecionado → as definições são GLOBAIS, para todas as zonas.**
> **Zonas selecionadas no mapa → apenas os valores que DIFEREM do global passam a ser as definições
> personalizadas dessas zonas.** Tudo o resto continua a seguir o global.

É a mesma regra que a aplicação oficial usa. Abrange a altura, a velocidade, o ângulo, o padrão, o corte cruzado,
o espaçamento, o perímetro e as definições de obstáculos.

**Várias zonas selecionadas — cada uma mantém as suas** *(v2.8.5)*: cada definição indica **Personalizado** (a definição própria
da zona, guardada no robô), **Global** (a zona segue o global) ou **Misto** (as zonas selecionadas diferem — cada uma mantém a sua até
alterar essa definição). **↺ Usar global** devolve uma definição das zonas selecionadas ao global; pergunta primeiro.

**Guardar pergunta uma só coisa** *(v2.10.3)*: com zonas selecionadas — **Zonas selecionadas** (só essas zonas recebem as definições) ou
**Todas as zonas** (cada zona recebe as definições que alterou, incluindo uma zona que tinha um valor próprio para alguma delas; as suas
outras definições próprias mantêm-se). Com nada selecionado, Guardar aplica-se a todas as zonas sem perguntar. Só as definições que alterou
são escritas, e a resposta do robô é lida de volta.

**O que você altera fica como definiu** *(v2.12.1)*: o painel atualiza-se com frequência — um novo relatório do robô, uma nova
seleção — e nunca pinta por cima de um controlo que você está a editar; os outros controlos continuam a seguir o robô. Só Guardar,
ou recarregar a página, larga a sua alteração. Uma gravação em **Todas as zonas** é confirmada com o robô zona a zona, e o painel
mostra o novo valor de imediato.

**Cortar com alterações que não guardou** *(v2.10.3)* pergunta **Cortar com alterações** (só este corte — as suas definições guardadas
voltam depois), **Cortar como guardado** (as suas alterações ficam por guardar), **Guardar nas zonas selecionadas e cortar** (só com zonas
selecionadas) ou **Guardar em todas as zonas e cortar**, e a última linha indica as zonas que vai cortar. Guardar nunca altera quais as
zonas cortadas: todas as zonas só são cortadas quando nenhuma está selecionada. Sem nada por guardar, Cortar limita-se a perguntar
**Iniciar o corte?** e cada zona corta com as suas definições guardadas.

**As definições de zona do robô são a verdade** *(v2.8.5)*. O Toolkit e a aplicação oficial leem e escrevem a mesma
configuração global e as mesmas configurações por zona no robô. Uma alteração feita na aplicação oficial aparece sozinha no Toolkit da
próxima vez que o robô enviar o seu mapa — já não há aviso de «desacordo». Uma alteração à espera de um robô ocupado fica guardada
até o robô a aceitar. A **Velocidade das lâminas** é guardada no robô para cada zona e não é alterada durante um corte.

Zonas com definições diferentes **cortam juntas numa só corrida** — cada zona leva as suas próprias definições
no robô, por isso a corrida não tem de ser dividida.

As definições por zona são ✅ **guardadas no robô**: espaçamento das passagens, padrão, ângulo do corte cruzado, ordem
de corte, voltas e sentido do perímetro, voltas às zonas proibidas, deteção de obstáculos, seguimento de bordadura, descarga
exterior, altura de corte, velocidade de corte e velocidade das lâminas — tudo é guardado na zona que selecionou. As zonas que
não personalizou seguem as suas definições globais e mudam com elas. **Analisar configuração do mapa (espaçamento, etc.)**
(Dados avançados → Análise de campos do firmware) lista, para cada zona, o que ela guarda por si própria e com que definições vai cortar.

---

## As definições de corte ✅

Estas são definições reais do robô, por isso a aplicação oficial Lymow também as vê. Todas elas são usadas a partir
do seu próximo corte.

| Definição | Notas |
|---|---|
| **Altura de corte** | A altura da plataforma de corte. |
| **Velocidade de corte** | A que velocidade se desloca enquanto corta. |
| **Espaçamento das passagens** | **25 / 30 / 35 cm** — os valores que o robô aceita. |
| **Velocidade das lâminas** | **Eco · Normal · Potente · Turbo**, mostrada como quatro botões com a sua definição destacada *(v1.47.1)* — ver abaixo. |

A **travessia de corredores** fica no fundo do painel, com o seu próprio cabeçalho: **Altura da plataforma nos corredores**,
**Deteção de obstáculos nos corredores** (predefinição **Inteligente**) e **Levantar as rodas omnidirecionais nos corredores**. Estas configuram
os próprios corredores, por isso aplicam-se a toda a máquina — valem quer tenha ou não zonas
selecionadas. São guardadas pelo Toolkit e **reaplicadas no início de cada corte**, para que não possam
voltar discretamente às predefinições do robô.

### A velocidade das lâminas é um nível, não uma RPM

O robô aceita **quatro níveis de lâmina** — **Eco**, **Normal**, **Potente** e **Turbo**. Desde
a v1.47.1 são quatro botões ao longo do painel com aquele em que está definido destacado, para que possa
ver a sua velocidade das lâminas sem abrir nada.

O Toolkit mostra apenas os nomes, de propósito. As versões anteriores ofereciam um número de RPM (3000–6000),
que o robô limitava ao seu máximo — o que significava que a lâmina funcionava em **Turbo o tempo todo**,
independentemente do que definisse. Isso está corrigido; se definiu uma RPM numa versão antiga, é migrada para
o nível correspondente.

(A RPM **medida** a que a lâmina está realmente a girar é uma leitura separada e real — está no
diagnóstico dos **[Dados avançados](Advanced-Data-Tab-pt)**.)

### Velocidade das lâminas por zona ✅

Pode definir um nível de lâmina **por zona**, que fica guardado no robô com as restantes definições dessa
zona, pronto para o próximo corte dessa zona.

---

## As definições de mapa ✅ *(guardadas no mapa quando não há zonas selecionadas)*

Estas são escritas no próprio mapa, da mesma forma cuidadosa com que a aplicação oficial o faz:

> **O robô tem de estar inativo**, e **só o que alterou é escrito** (ler-fundir-escrever) — por isso
> guardar uma definição não pode repor acidentalmente as outras.

| Definição | Opções |
|---|---|
| **Ângulo de corte** | **Otimizado**, ou um ângulo fixo de 0–180° — também com o corte cruzado ligado (v2.12.0) |
| **Ângulo do corte cruzado** | O ângulo de cruzamento usado pelo Xadrez, relativo à primeira passagem |
| **Cor da pintura do corte cruzado** | A cor com que o mapa pinta a passagem cruzada (v1.47) |
| **Opacidade da tinta** | Quão translúcida é essa cor (20–100%), para poder comparar as duas passagens (v1.47) |
| **Espaçamento das passagens** | **25 / 30 / 35 cm** (os valores que o robô aceita) |
| **Ordem de corte** | **Interior primeiro**, **Perímetro primeiro** ou **Apenas interior** |
| **Voltas de perímetro** | Quantas voltas de bordadura |
| **Sentido do perímetro** | **Sentido horário**, **Sentido anti-horário** ou **Aleatório** |
| **Voltas à borda das zonas proibidas** | Voltas em torno das zonas proibidas |
| **Desvio de obstáculos** | **Nenhuma**, **Só por toque**, **Inteligente** ou **Inteligente (evitar ervas daninhas em deslocação)** |
| **Deteção de obstáculos no perímetro** | **Nenhuma**, **Só por toque** ou **Inteligente** |
| **Seguimento preciso da bordadura** | Ligado/desligado |
| **Desativar descarga exterior** | Ligado/desligado |

**Cada uma destas é confirmada no robô depois de escrita** — incluindo as definições postas no seu
valor «desligado» ou zero. Isso é importante: antes eram descartadas silenciosamente a caminho do
robô, por isso escolher «Perímetro primeiro» (ou desligar algo) parecia guardar mas nunca
se aplicava de facto. Se uma gravação não confirmar, o Toolkit avisa-o em vez de afirmar que teve êxito.

---

## 🎨 Padrão de corte ✅

| Padrão | O que faz |
|---|---|
| **Ziguezague** | O vaivém padrão. |
| **Xadrez (corte cruzado)** | Corte cruzado / em xadrez — duas passagens que se cruzam, no ângulo de cruzamento que escolher. |
| **Ziguezague adaptativo** | Ziguezague que se adapta à forma da zona. |

O padrão em xadrez é enviado com a combinação exata de definições de que o robô precisa para traçar
corretamente as duas passagens cruzadas — verificado numa máquina real. Se o Xadrez nunca lhe pareceu
funcionar antes, é por isto.

### Ver o que a passagem cruzada cobriu *(v1.47)*

Um corte cruzado corta a mesma zona **duas vezes, em duas direções**. Antes ambas eram pintadas do mesmo
verde, por isso não havia forma de saber se a segunda passagem tinha falhado uma faixa.

A passagem cruzada é agora pintada com **a sua própria cor** — laranja por predefinição — por cima da primeira.
Onde ainda não chegou, continua a aparecer como cortado por baixo, para que uma falha se destaque enquanto
ainda vale a pena fazer alguma coisa a esse respeito.

Tanto a cor como a **Opacidade da tinta** (quão translúcida é) ficam mesmo ao lado da caixa **Corte cruzado**, aqui e
no painel de várias passagens. É uma só definição: altere-a num dos sítios e o outro acompanha. Baixe
a **Opacidade da tinta** para ver a primeira passagem através da segunda e compará-las.

Ambas as cores permanecem no mapa depois do corte — num corte concluído, num cancelado e num regresso
à estação. Iniciar um novo corte limpa a pintura **apenas nas zonas que esse corte vai realmente cortar**;
tudo o resto fica como o deixou. O botão 🗑️ continua a limpar tudo para esse robô.

> **Corrigido na v1.47.1:** na v1.47.0 esta cor podia aparecer num corte que **não** era um corte cruzado —
> o mapa pintava a verde à medida que o robô cortava, e depois recoloria parte dele a laranja atrás da máquina. Estava
> a tratar uma fronteira de passagem normal (do interior para as voltas de perímetro, ou o avanço para a próxima
> zona) como o início de uma passagem cruzada. A cor de cruzamento é agora usada apenas onde a zona está
> mesmo definida para corte cruzado. Se tiver laranja por causa disto, limpa-se sozinho quando atualizar — a sua
> cobertura não é afetada.

---

## ⧉ Corte de várias passagens (recuperação) 🧰

Para relva alta ou crescida — corte as mesmas zonas várias vezes numa só corrida, baixando a relva
gradualmente em vez de a escalpelar. Detalhe completo na página do **[separador Visão geral](Overview-Tab-pt)**.

**Cada passagem leva as suas próprias três definições:**

| Por passagem | |
|---|---|
| **Altura de corte** | quão baixo vai essa passagem |
| **Velocidade de corte** | mais lento corta melhor em relva espessa e é mais suave para o motor das lâminas |
| **Velocidade das lâminas** | Eco / Normal / Potente / Turbo para essa passagem |
| **Espaçamento das passagens** | a que distância essa passagem traça as suas linhas (25/30/35 cm) — corra mais largo no início para limpar o grosso, mais apertado no acabamento |

Assim, uma corrida de duas passagens pode arrastar-se pela primeira passagem em Turbo e a 4", e depois terminar mais depressa e mais silenciosa
a 2". As suas definições normais são repostas automaticamente quando a corrida termina.

**Zonas maiores do que uma carga funcionam.** Se a bateria se esgotar a meio de uma passagem, o robô acopla,
recarrega e termina essa passagem sozinho (o seu comportamento de Recarregar e retomar) — a corrida mantém-se
e a passagem seguinte só é enviada quando a passagem atual termina genuinamente. A Visão geral mostra
«Várias passagens · Passagem 1/2 em espera» enquanto aguarda. Se o Recarregar e retomar estiver desligado no robô,
a corrida aguarda na estação até que retome você mesmo a passagem inacabada.

**O horário Não incomodar também é respeitado** *(v2.13)*. Se começar a meio de um corte, o robô para durante esse período com o corte
inacabado; o Toolkit deixa essa tarefa intocada, retém a passagem seguinte até o horário terminar e, se o robô não tiver
continuado sozinho alguns minutos depois de terminar, envia-o de volta para acabar. O Registo de eventos diz quando o horário
começou.

### Corte cruzado numa passagem

Defina-o **no próprio painel de várias passagens**, sob Perímetro (bordadura) — marque **Adicionar uma passagem
cruzada (xadrez)** e escolha:

- **Apenas na última passagem** — a escolha habitual. As passagens normais baixam a relva; a passagem de acabamento é
  em corte cruzado à sua altura final.
- **Apenas na primeira passagem**
- **Todas as passagens**

O ângulo de cruzamento também se define aí mesmo. Desde a v2.12.0 uma passagem de corte cruzado mantém o ângulo das faixas que
escolheu (Otimizado ou o seu próprio) — o ângulo de cruzamento é relativo a essa primeira passagem, tal como a aplicação oficial
3.0.10 o faz. O seu padrão normal é reposto quando a corrida termina.

O **Ângulo de corte** permite que as passagens sem cruzamento usem um ângulo fixo mesmo enquanto está a
fazer corte cruzado, e **Cortar cada passagem com um ângulo diferente** abre as passagens em leque *a partir do* seu ângulo (não
de 0°). Essa caixa só fica indisponível quando não há nada a partir do qual rodar — um ângulo Otimizado sem
passagem de corte cruzado.

## 🔄 Ajustar o desvio do ângulo de corte — nunca traçar duas vezes as mesmas faixas 🧰

Ao lado de **Várias passagens**, no separador Mapa, está **Ajustar o desvio do ângulo de corte**. Ligue-o e o robô
**desloca ligeiramente o ângulo de corte após cada corte concluído**, para nunca cortar duas vezes seguidas na mesma
direção — o acabamento fica mais uniforme e há menos probabilidade de sulcos.

Funciona **por zona, exatamente como qualquer outra definição de corte**: **selecione zonas** no mapa para a definir
apenas nessas zonas, ou **não selecione nada** para definir a **predefinição para todas as outras zonas**. Uma zona que
tenha personalizado prevalece sempre sobre a predefinição.

- **Rodar cada corte em** — quantos graus rodar cada corte (**1–179°**). O ângulo dá a volta aos 180°.
- Uma zona definida como **Otimizado** roda a partir da direção que o robô escolheria, por isso até as zonas
  de ângulo automático variam.
- As zonas em **Xadrez** e **Ziguezague adaptativo** ficam intactas — esses padrões escolhem a sua própria
  direção.
- **Repor rotação** devolve cada zona afetada ao seu ângulo original; a rotação continua depois a partir daí.

É executado **em vez de** uma recuperação de várias passagens, não em conjunto. O **[agendador](Calendar-and-Scheduling-pt)**
tem a mesma ideia para os cortes recorrentes: **Rodar o ângulo de corte em cada corte** permite-lhe agora escolher a rotação
por corrida (1–179°) em vez de 30° fixos.

## Receitas práticas

**«A relva fugiu-me do controlo.»**
Várias passagens, 3 passagens, alturas a descer por degraus (por exemplo, alta → média → a sua altura normal), marque
*Cortar cada passagem com um ângulo diferente*, Perímetro = *Apenas na última passagem*.

**«Quero faixas que não desgastem um padrão no relvado.»**
Ligue **Ajustar o desvio do ângulo de corte** no separador Mapa e escolha quantos graus rodar cada corte; ou para os
cortes agendados, use no **[agendador](Calendar-and-Scheduling-pt)** a opção **Rodar o ângulo de corte em cada corte**
com a rotação que quiser.

**"Uma zona está descuidada e outra é uma montra."**
Selecione a zona descuidada → defina uma altura de corte maior, lâminas Potente, espaçamento mais largo → Guardar → **Zonas selecionadas**.
Selecione a outra zona → defina as suas definições habituais → Guardar → **Zonas selecionadas**. Ambas as zonas cortam numa só execução, cada uma com
as suas próprias definições.

**«Escalpela junto à bordadura.»**
Experimente desligar **Seguimento preciso da bordadura** e menos voltas de perímetro, e verifique a altura de corte nessa zona
especificamente.

**«O aspeto em xadrez não aparece.»**
**Padrão de corte** = **Xadrez (corte cruzado)**, e defina um **ângulo do corte cruzado** claramente diferente do ângulo de corte
principal (45–90° de diferença lê-se melhor).


## Aparece nas pré-visualizações um padrão que nunca selecionou?

O robô mantém as suas definições até que algo as reescreva — por isso um corte cruzado que configurou há muito
tempo (no Toolkit ou na aplicação oficial) pode continuar GUARDADO no robô, mesmo que nada
no Toolkit o selecione. Desde a v1.51.1, as pré-visualizações e a caixa de padrão mostram esse estado
guardado honestamente. Para o limpar: desselecione todas as zonas, abra os Parâmetros de corte, escolha **Ziguezague**,
**Guardar** — o robô é reescrito e todas as pré-visualizações ficam limpas, definitivamente.
