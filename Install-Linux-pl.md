🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt) · [🇨🇳 简体中文](Install-Linux-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Install-Linux-hr) · [🇸🇮 Slovenščina](Install-Linux-sl) · [🇳🇴 Norsk bokmål](Install-Linux-nb) · [🇲🇾 Bahasa Melayu](Install-Linux-ms) · [🇮🇳 தமிழ்](Install-Linux-ta)

# Instalacja na Linuksie / Ubuntu / Raspberry Pi

Instaluje się jako **usługa w tle działająca 24/7** na Ubuntu, Debianie, Raspberry Pi OS i podobnych systemach.
Działa na komputerach Intel/AMD i ARM. To najlepsza konfiguracja do harmonogramów, bo taki
komputer zwykle jest stale włączony.

Wolisz kontener? Użyj zamiast tego **[Dockera](Install-Docker-pl)** — to ta sama aplikacja.

## 1. Pobierz i rozpakuj

Z **[najnowszego wydania](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Zainstaluj

```bash
sudo bash install.sh
```

To cała instalacja. Tworzy lokalne środowisko Pythona, instaluje mały pomocnik kamery **go2rtc** (potrzebny do
kamery Wi-Fi na żywo), instaluje usługę w tle, otwiera zaporę, opcjonalnie pobiera
pomocnika dostępu zdalnego, a na koniec wyświetla Twój **lokalny link i kod QR**.

Każdy krok informuje, co faktycznie się stało — jeśli czegoś nie udało się zainstalować, mówi o tym i
pokazuje prawdziwy błąd zamiast ogólnego komunikatu. Wyświetlany link jest sprawdzany, zanim zostanie
pokazany.

Pomocnik dostępu zdalnego pobiera się w tle, więc nigdy nie wstrzymuje instalacji, a przebieg
pobierania jest zapisywany w `vendor/cloudflared/install.log`. Jeśli to pobieranie się nie zakończy, Toolkit
sam zainstaluje pomocnika przy następnym uruchomieniu (v1.46.3 i nowsze) — nie musisz instalować ponownie.

Można go bezpiecznie uruchomić ponownie — jest idempotentny, a ponowne uruchomienie to właśnie sposób na aktualizację.

## 3. Otwórz

- Na tym komputerze: **http://127.0.0.1:8787**
- Z telefonu lub innego urządzenia w tej samej sieci Wi-Fi: link `http://<this-ip>:8787`, który
  wyświetlił `install.sh`.

Na telefonie użyj opcji **Dodaj do ekranu głównego**, aby mieć go pod ręką jak przycisk aplikacji. Następnie postępuj według strony
**[Pierwsze uruchomienie i logowanie](First-Run-and-Sign-In-pl)**.

## Logowanie przez Google — komputer z pulpitem *i* serwer bez monitora

Logowanie e-mailem i hasłem działa wszędzie tak samo, bez dodatkowych kroków. **„Zaloguj się przez
Google”** potrzebuje prawdziwej przeglądarki, by odebrać odpowiedź Google, a `install.sh` konfiguruje to
odpowiednio do Twojego przypadku:

- **Ubuntu z pulpitem** (ten komputer ma środowisko graficzne): rejestruje obsługę logowania,
  więc logowanie przez Google kończy się samo — klikasz, wybierasz konto i gotowe. Zobaczysz
  `[2b] Desktop detected — Google sign-in handler registered`.
  Otwieranie pulpitu Toolkita z **telefonu lub innego komputera** też działa: Toolkit zauważa, że
  oglądający nie siedzi przy tym komputerze, i pokazuje przeglądarkę logowania bezpośrednio w pulpicie.
- **Serwer bez monitora** (Ubuntu Server, Pi bez pulpitu): nie ma lokalnej przeglądarki, która
  odebrałaby odpowiedź, więc `install.sh` instaluje na serwerze małą przeglądarkę (Chromium), a „Zaloguj się
  przez Google” otwiera się **bezpośrednio w pulpicie** — logujesz się tam, a logowanie kończy się
  samo, nic nie trzeba kopiować ani wklejać. Zobaczysz
  `[2b] Headless server — Google sign-in opens an on-box browser…`.
  Jeśli nie da się zainstalować Chromium, pozostaje wklejenie zwróconego adresu — a
  **logowanie e-mailem i hasłem omija to wszystko** na serwerze.

## Usługa

Instalator tworzy usługę systemd, która startuje przy uruchomieniu systemu i restartuje się po awarii:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Zostaw ją uruchomioną.** Zaplanowane koszenia, zabezpieczenia i zapis historii działają z
tego komputera — karta przeglądarki nie musi być otwarta, ale usługa musi działać.

## Opcje

| Zmienna | Działanie |
|---|---|
| `LYMOW_PORT=8791` | Zmienia port, na którym nasłuchuje — reguła zapory, wyświetlany link i usługa dostosowują się do niego |
| `LYMOW_NO_REMOTE=1` | Pomija pobieranie pomocnika dostępu zdalnego podczas instalacji |

Na przykład: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Aktualizacja

Od **v1.44.0** Toolkit informuje Cię o nowej wersji i może ją zainstalować za Ciebie —
karta **Aktualizacje** lub ⚠️ w nagłówku. Aby zaktualizować ręcznie, pobierz nowsze
wydanie, rozpakuj je na stary folder lub obok niego i ponownie uruchom `sudo bash install.sh`. Używa ono
ponownie Twojego logowania i kopii zapasowych. Zobacz **[Aktualizacja](Updating-pl)**.

## Zatrzymywanie

Użyj przycisku **Wyłącz** w Toolkicie, obok przycisku Wyloguj. Najpierw pyta o potwierdzenie, bo gdy
Toolkit jest wyłączony, nic nie pilnuje kosiarki.

Na serwerze bez monitora pamiętaj, że do ponownego uruchomienia potrzebny będzie dostęp przez terminal lub SSH:

```bash
sudo systemctl start lymow
```

Ponowne uruchomienie komputera też go uruchamia — wyłączenie nie dezaktywuje usługi.

## Odinstalowywanie

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Zobacz **[Odinstalowywanie](Uninstalling-pl)**.

## Problemy?

- **Działa na `localhost`, ale inne urządzenia dostają odmowę połączenia** → zapora. Sprawdź
  `sudo ufw status verbose`; jeśli port 8787 nie jest dozwolony:
  ```bash
  sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload
  ```
  (*v2.9:* pulpit działa na porcie 8787 lub na następnym wolnym porcie, jeśli 8787 jest zajęty — 8790 i 8791 są zarezerwowane dla Lymow Remote;
  18788-18799, UDP + TCP, przenosi obraz z kamery WiFi do przeglądarek na innych komputerach w Twojej sieci. Instalator otwiera
  je za Ciebie.)
- **W ogóle niedostępny** → sprawdź `sudo systemctl status lymow` i
  `sudo journalctl -u lymow -n 50`.

Więcej w **[Rozwiązywaniu problemów](Troubleshooting-pl)**.
