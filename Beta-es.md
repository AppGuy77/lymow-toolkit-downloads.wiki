🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — cerrada

**La Beta v2 ha terminado.** La v2.7.0 es el Lymow Toolkit oficial para todo el mundo, publicado en el repositorio oficial:
https://github.com/AppGuy77/lymow-toolkit-downloads — con su propia wiki en
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. La v2.7.0 es la última versión del canal beta, que
cierra dos semanas después de su publicación; después de ella no se publica nada nuevo aquí.

## Qué hacer

- **Windows, Linux, macOS:** nada. En cuanto tu Toolkit haya instalado la actualización v2.7.0, sigue por sí solo las
  versiones oficiales. Si todavía estás en una beta anterior, instala la v2.7.0 desde
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — se instala encima de la beta y conserva tu
  sesión, ajustes, mapas e historial.
- **Complemento de Home Assistant:** un complemento vive en el repositorio desde el que se instaló, así que no puede cambiarse solo.
  Añade el repositorio oficial `https://github.com/AppGuy77/lymow-toolkit-downloads` en la tienda de aplicaciones, instala
  **Lymow Toolkit** desde él, inicia sesión una vez dentro y luego detén y desinstala el complemento beta. Ejecuta solo uno de los dos
  a la vez — ambos usan la red del host en el puerto 8787. Consulta [Instalar — Home Assistant](Install-Home-Assistant-es).
- **Docker:** apunta tu archivo compose a `ghcr.io/appguy77/lymow-toolkit:latest` (antes era
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`) y luego `docker compose pull && docker compose up -d`. Tu `./data` no se
  toca. Consulta [Actualizar](Updating-es).

Hasta que el complemento o el contenedor se ejecute desde el repositorio o la imagen oficial, el Toolkit muestra una
línea **Pasar al repositorio oficial** bajo su cabecera con el enlace; después desaparece por sí sola.

## Informar de un problema

Errores: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — o el
[grupo de Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/). Problemas de seguridad: consulta
[Informar de errores y seguridad](Reporting-Bugs-and-Security-es).
