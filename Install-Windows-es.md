🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt) · [🇨🇳 简体中文](Install-Windows-zh) · [🇵🇱 Polski](Install-Windows-pl) · [🇭🇷 Hrvatski](Install-Windows-hr) · [🇸🇮 Slovenščina](Install-Windows-sl) · [🇳🇴 Norsk bokmål](Install-Windows-nb) · [🇲🇾 Bahasa Melayu](Install-Windows-ms) · [🇮🇳 தமிழ்](Install-Windows-ta)

# Instalar en Windows

Windows 10 u 11, 64 bits. Es la instalación más sencilla — un solo archivo, y se configura solo como
servicio en segundo plano siempre activo.

## 1. Descargar

De la **[última versión](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**,
descarga:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi`

El `.msi` es el instalador de Windows — el único que se publica. Windows Defender lo deja en paz.
El antiguo instalador `.exe` ya no se publica; una instalación existente con `.exe` pasa al `.msi` por sí
sola (consulta **Actualizar** más abajo).

## 2. Instalar

Haz doble clic en el `.msi` y sigue las indicaciones. Necesita permisos de administrador porque
instala un servicio de Windows.

Esto es lo que hace realmente:

| Elemento | Dónde |
|---|---|
| Archivos del programa | `C:\Program Files\Lymow Toolkit` |
| Tus datos (inicio de sesión, mapas, copias de seguridad, ajustes) | `C:\ProgramData\Lymow` |
| Registro del servicio | `C:\ProgramData\Lymow\logs\service.log` |
| Servicio de Windows | **`LymowToolkit`** — se inicia automáticamente al arrancar |
| Cortafuegos | Reglas de entrada para **TCP 8787-8789 y 8792-8799** (el panel: el 8787, o el siguiente puerto libre) y **UDP + TCP 18788-18799** (la imagen de la cámara por WiFi para los navegadores de otros PC de tu red), para que los móviles y otros PC de tu Wi-Fi puedan acceder *(v2.9)* |
| Accesos directos | Escritorio: **Lymow Toolkit** (abre el panel). Menú Inicio: **Lymow Toolkit** y **Lymow Toolkit — Read Me**. Carpeta de inicio: **Lymow Tray**, para que la bandeja se inicie cuando inicias sesión en Windows |

Incluye su propio Python, `go2rtc` (la cámara en directo) y `cloudflared` — no tienes que instalar nada más.

## 3. Abrirlo

Haz doble clic en el acceso directo **Lymow Toolkit** o abre en el navegador:

```
http://localhost:8787
```

Luego sigue **[Primer arranque e inicio de sesión](First-Run-and-Sign-In-es)**.

Desde tu **móvil u otro PC** en la misma WiFi, usa en su lugar la dirección LAN del ordenador —
ejecuta `ipconfig` en PowerShell y usa la **dirección IPv4**, p. ej. `http://192.168.1.50:8787`.
Consulta **[Acceso remoto y tu móvil](Remote-Access-and-Phone-es)**.

## El icono de la bandeja

**Lymow Tray** es un pequeño gestor en la bandeja del sistema — se inicia cuando inicias sesión en Windows y te permite iniciar,
detener y reiniciar el servicio, y abrir el panel, sin tocar la consola de Servicios.
Es solo un panel de control: **el Toolkit sigue funcionando esté o no abierta la bandeja**,
porque el trabajo real lo hace el servicio `LymowToolkit`.

## Mantenlo en marcha

Los cortes programados, las protecciones de seguridad y la captura del historial se ejecutan desde este ordenador. El
servicio se encarga de ello automáticamente — se inicia al arrancar y sigue funcionando **sin ninguna ventana
abierta ni ninguna pestaña del navegador abierta**. Simplemente no apagues el ordenador a una hora en la que hayas programado
un corte, y no lo pongas a suspender. (Una máquina suspendida no ejecutará ninguna programación).

## Gestionar el servicio a mano

Si alguna vez lo necesitas, en un PowerShell **con permisos elevados**:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Los registros están en `C:\ProgramData\Lymow\logs\service.log`.

## Actualizar

Descarga el `.msi` más reciente y ejecútalo — instálalo directamente encima, cualquier versión sobre cualquier
otra. Tu inicio de sesión, mapas y ajustes en `C:\ProgramData\Lymow` se conservan. Consulta
**[Actualizar](Updating-es)**.

> **¿Vienes de una versión antigua en `.exe`?** Simplemente ejecuta el `.msi` (o pulsa **Actualizar ahora**, que lo descarga).
> Se queda con el mismo servicio `LymowToolkit` y la misma carpeta de instalación, y elimina la entrada antigua del `.exe` de
> Agregar o quitar programas; tus datos se conservan. No hace falta desinstalar antes.

## Desinstalar

Configuración → Aplicaciones → **Lymow Toolkit** → Desinstalar. Consulta **[Desinstalar](Uninstalling-es)** —
incluido cómo eliminar tus datos guardados, que el desinstalador deja intactos a propósito.

## ¿Problemas?

- **La página no carga / «no se puede acceder a este sitio»** → puede que el servicio no esté en ejecución. Comprueba
  `Get-Service LymowToolkit` y consulta **[Solución de problemas](Troubleshooting-es)**.
- **Funciona en este PC pero no desde el móvil** → cortafuegos o dirección IP incorrecta.
  **[Solución de problemas](Troubleshooting-es)** repasa ambos casos.
