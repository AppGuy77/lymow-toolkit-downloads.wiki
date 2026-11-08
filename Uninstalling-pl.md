🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt) · [🇨🇳 简体中文](Uninstalling-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Uninstalling-hr) · [🇸🇮 Slovenščina](Uninstalling-sl) · [🇳🇴 Norsk bokmål](Uninstalling-nb) · [🇲🇾 Bahasa Melayu](Uninstalling-ms) · [🇮🇳 தமிழ்](Uninstalling-ta)

# Odinstalowywanie

Na każdej platformie **usunięcie programu** jest oddzielone od **usunięcia Twoich danych** (logowanie, kopie zapasowe
map, ustawienia, historia). Usunięcie programu celowo zostawia dane w spokoju, więc ponowna instalacja podejmuje pracę
od miejsca, w którym ją przerwano. Usunięcie danych to świadomy, osobny krok — i jest
**nieodwracalne**.

> **Odinstalowanie Toolkita nie dotyka Twojej kosiarki.** Twoje mapy, strefy i własne ustawienia
> kosiarki są zapisane w kosiarce i na Twoim koncie Lymow. Harmonogramy utworzone *w Toolkicie*
> przestaną się uruchamiać, bo działają z Twojego komputera — ale żaden harmonogram utworzony w oficjalnej
> aplikacji Lymow nie jest naruszony.

## Windows

1. Ustawienia → **Aplikacje** → **Lymow Toolkit** → **Odinstaluj**.

To zatrzymuje i usuwa usługę `LymowToolkit`, pliki programu, skróty oraz
regułę zapory.

2. Aby usunąć także swoje dane — **nieodwracalnie**:

```
C:\ProgramData\Lymow
```

Usuń ten folder. Deinstalator celowo go zachowuje.

## macOS

Od **v1.44.0** macOS instaluje usługę działającą w tle i aplikację na Biurku, więc odinstalowanie wymaga
`sudo` — i trzeba je uruchomić z **prawdziwego folderu instalacji**, czyli `/usr/local/lymow-toolkit`, jeśli
instalator przeniósł się tam podczas instalacji.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Potem usuń sam folder instalacji.

Pominięcie `uninstall.sh` zostawia usługę w tle: jest ustawiona tak, by sama się restartowała, więc
uruchamiałaby się przy każdym starcie systemu z usuniętego folderu.

W **starszych wersjach** (przed v1.44.0) nie było usługi — wystarczało `bash uninstall.sh` bez `sudo`,
a potem wystarczyło usunąć folder `lymow-mac`.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Potem usuń folder `lymow-ubuntu`, jeśli chcesz pozbyć się go całkowicie.

## Docker

Zatrzymaj i usuń kontener oraz zbudowane przez niego obrazy:

```bash
docker compose down --rmi all
```

Twój folder **`./data`** pozostaje przy tym nietknięty. Aby usunąć także zapisane logowanie, mapy i
ustawienia — **nieodwracalnie**, a `docker compose down` celowo *nie* robi tego za Ciebie:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

Aby zacząć zupełnie od zera, wyczyść też zbuforowane warstwy kompilacji:

```bash
docker builder prune
```

## Home Assistant

Na stronie aplikacji Lymow Toolkit kliknij **Odinstaluj**. To usuwa aplikację razem z jej danymi.

Aby przestać też śledzić repozytorium: **Ustawienia → Aplikacje → Zainstaluj aplikację → ⋮ → Repozytoria** →
usuń `https://github.com/AppGuy77/lymow-toolkit-downloads`.

*(Home Assistant 2026.2 zmienił nazwę **Dodatki** na **Aplikacje**. W starszej wersji to menu to
**Ustawienia → Dodatki → Sklep z dodatkami → ⋮ → Repozytoria**.)*

## Najpierw kopia zapasowa

Jeśli jest choć szansa, że wrócisz, warto zachować przede wszystkim **kopie zapasowe map**. W
**[Ustawieniach](Settings-Tab-pl)** → Mapy użyj **Zrób kopię połączonej kosiarki**, aby zapisać w chmurze punkt przywracania
dla każdej mapy, zanim cokolwiek usuniesz — zostają na Twoim koncie i można je później przywrócić,
nawet w nowej instalacji. Zobacz **[Mapy, strefy i kopie zapasowe](Maps-Zones-and-Backups-pl)**.
