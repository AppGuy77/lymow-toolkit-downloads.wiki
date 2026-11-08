🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt) · [🇨🇳 简体中文](Install-Windows-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Install-Windows-hr) · [🇸🇮 Slovenščina](Install-Windows-sl) · [🇳🇴 Norsk bokmål](Install-Windows-nb) · [🇲🇾 Bahasa Melayu](Install-Windows-ms) · [🇮🇳 தமிழ்](Install-Windows-ta)

# Instalacja na Windows

Windows 10 lub 11, 64-bit. To najłatwiejsza instalacja — jeden plik, który sam konfiguruje się jako
stale działająca usługa w tle.

## 1. Pobierz

Z **[najnowszego wydania](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**
pobierz:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi`

Plik `.msi` to instalator dla Windows — jedyny publikowany. Windows Defender go nie rusza.
Starszy instalator `.exe` nie jest już wydawany; istniejąca instalacja `.exe` sama przechodzi na `.msi`
(zobacz **Aktualizowanie** poniżej).

## 2. Zainstaluj

Kliknij dwukrotnie plik `.msi` i postępuj zgodnie z instrukcjami. Wymaga uprawnień administratora, bo
instaluje usługę Windows.

Oto, co faktycznie robi:

| Element | Lokalizacja |
|---|---|
| Pliki programu | `C:\Program Files\Lymow Toolkit` |
| Twoje dane (logowanie, mapy, kopie zapasowe, ustawienia) | `C:\ProgramData\Lymow` |
| Dziennik usługi | `C:\ProgramData\Lymow\logs\service.log` |
| Usługa Windows | **`LymowToolkit`** — uruchamia się automatycznie przy starcie systemu |
| Zapora | Reguły ruchu przychodzącego dla **TCP 8787-8789 i 8792-8799** (pulpit: 8787 lub następny wolny port) oraz **UDP + TCP 18788-18799** (obraz z kamery WiFi dla przeglądarek na innych komputerach w Twojej sieci), dzięki czemu telefony i inne komputery w Twojej sieci Wi-Fi mogą się z nim połączyć *(v2.9)* |
| Skróty | Pulpit: **Lymow Toolkit** (otwiera pulpit Toolkita). Menu Start: **Lymow Toolkit** i **Lymow Toolkit — Read Me**. Folder Autostart: **Lymow Tray**, więc ikona w zasobniku uruchamia się, gdy logujesz się do Windows |

Zawiera własnego Pythona, `go2rtc` (kamera na żywo) i `cloudflared` — nie musisz instalować niczego więcej.

## 3. Otwórz

Kliknij dwukrotnie skrót **Lymow Toolkit** albo otwórz w przeglądarce:

```
http://localhost:8787
```

Następnie postępuj według strony **[Pierwsze uruchomienie i logowanie](First-Run-and-Sign-In-pl)**.

Z **telefonu lub innego komputera** w tej samej sieci Wi-Fi użyj zamiast tego adresu LAN komputera —
uruchom `ipconfig` w PowerShellu i użyj wartości **Adres IPv4**, np. `http://192.168.1.50:8787`.
Zobacz **[Dostęp zdalny i Twój telefon](Remote-Access-and-Phone-pl)**.

## Ikona w zasobniku

**Lymow Tray** to mały menedżer w zasobniku systemowym — uruchamia się, gdy logujesz się do Windows, i pozwala uruchamiać,
zatrzymywać i restartować usługę oraz otwierać pulpit Toolkita bez zaglądania do konsoli Usługi.
To tylko panel sterowania: **Toolkit działa niezależnie od tego, czy zasobnik jest otwarty**,
bo właściwą pracę wykonuje usługa `LymowToolkit`.

## Nie wyłączaj go

Zaplanowane koszenia, zabezpieczenia i zapis historii działają z tego komputera. Usługa
zajmuje się tym automatycznie — startuje przy uruchomieniu systemu i działa **bez otwartego okna
i bez otwartej karty przeglądarki**. Po prostu nie wyłączaj komputera w porze zaplanowanego
koszenia i nie usypiaj go. (Uśpiony komputer nie uruchomi zaplanowanego koszenia.)

## Ręczne zarządzanie usługą

Jeśli kiedyś zajdzie taka potrzeba, w PowerShellu uruchomionym **jako administrator**:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Dzienniki znajdują się w `C:\ProgramData\Lymow\logs\service.log`.

## Aktualizacja

Pobierz nowszy plik `.msi` i uruchom go — instaluje się bezpośrednio na istniejącą wersję, dowolna wersja na dowolną
inną. Twoje logowanie, mapy i ustawienia w `C:\ProgramData\Lymow` zostają zachowane. Zobacz
**[Aktualizacja](Updating-pl)**.

> **Przechodzisz ze starej wersji `.exe`?** Po prostu uruchom `.msi` (albo naciśnij **Aktualizuj teraz**, co go pobierze). Instalator
> przejmuje tę samą usługę `LymowToolkit` i folder instalacji oraz usuwa stary wpis `.exe` z okna
> Dodaj/usuń programy; Twoje dane zostają zachowane. Nie trzeba najpierw odinstalowywać.

## Odinstalowywanie

Ustawienia → Aplikacje → **Lymow Toolkit** → Odinstaluj. Zobacz **[Odinstalowywanie](Uninstalling-pl)** —
w tym, jak usunąć zapisane dane, które deinstalator celowo zostawia.

## Problemy?

- **Strona się nie ładuje / „Nie można uzyskać dostępu do tej witryny”** → usługa może nie działać. Sprawdź
  `Get-Service LymowToolkit` i zajrzyj do **[Rozwiązywania problemów](Troubleshooting-pl)**.
- **Działa na tym komputerze, ale nie z telefonu** → zapora lub zły adres IP.
  **[Rozwiązywanie problemów](Troubleshooting-pl)** opisuje oba przypadki krok po kroku.
