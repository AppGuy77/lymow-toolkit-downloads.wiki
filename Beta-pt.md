🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · **🇵🇹 Português** · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — encerrada

**A Beta v2 terminou.** A v2.7.0 é o Lymow Toolkit oficial para toda a gente, publicado no repositório oficial:
https://github.com/AppGuy77/lymow-toolkit-downloads — com a sua própria wiki em
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. A v2.7.0 é a última versão do canal beta, que
fecha duas semanas depois do seu lançamento; nada de novo é publicado aqui depois dela.

## O que fazer

- **Windows, Linux, macOS:** nada. Assim que o seu Toolkit tiver recebido a atualização v2.7.0, passa a seguir as
  versões oficiais por si. Se ainda estiver numa beta mais antiga, instale a v2.7.0 a partir de
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — instala-se por cima da beta e mantém o seu
  início de sessão, definições, mapas e histórico.
- **Add-on do Home Assistant:** um add-on vive no repositório a partir do qual foi instalado, por isso não consegue mudar sozinho.
  Adicione o repositório oficial `https://github.com/AppGuy77/lymow-toolkit-downloads` na loja de add-ons, instale
  **Lymow Toolkit** a partir dele, inicie sessão uma vez dentro dele e depois pare e desinstale o add-on beta. Execute só um dos dois
  de cada vez — ambos usam a rede do anfitrião na porta 8787. Consulte [Instalar — Home Assistant](Install-Home-Assistant-pt).
- **Docker:** aponte o seu ficheiro compose para `ghcr.io/appguy77/lymow-toolkit:latest` (era
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`) e depois `docker compose pull && docker compose up -d`. A sua pasta `./data` fica
  intacta. Consulte [Atualizar](Updating-pt).

Até o add-on ou o contentor correr a partir do repositório ou da imagem oficial, o Toolkit mostra uma linha
**Mudar para o repositório oficial** por baixo do cabeçalho, com a ligação; depois disso desaparece por si.

## Comunicar um problema

Erros: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — ou o
[grupo do Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/). Problemas de segurança: consulte
[Comunicar erros e problemas de segurança](Reporting-Bugs-and-Security-pt).
