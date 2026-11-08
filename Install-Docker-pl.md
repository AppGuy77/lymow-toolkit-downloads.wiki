🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt) · [🇨🇳 简体中文](Install-Docker-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Install-Docker-hr) · [🇸🇮 Slovenščina](Install-Docker-sl) · [🇳🇴 Norsk bokmål](Install-Docker-nb) · [🇲🇾 Bahasa Melayu](Install-Docker-ms) · [🇮🇳 தமிழ்](Install-Docker-ta)

# Instalacja z Dockerem

Uruchamia Toolkit w kontenerze na Linuksie, serwerze NAS (Synology/QNAP), Raspberry Pi, macOS lub
Windows. Obraz buduje się **natywnie dla Twojego procesora** — Intel/AMD (amd64), ARM / Raspberry Pi /
NVIDIA Jetson (arm64, armv7) oraz Apple Silicon.

Masz Home Assistant OS? Użyj zamiast tego **[dodatku Home Assistant](Install-Home-Assistant-pl)**.

Nie masz komputera, który jest stale włączony? **[Uruchom Toolkit online (Northflank)](Install-Northflank-pl)** — za darmo, z gotowym szablonem.

## Jedyna rzecz, której nie wolno pomylić: który plik compose

Są **dwa** pliki compose, a wybór niewłaściwego to zdecydowanie najczęstszy problem
z Dockerem.

| Twój system | Polecenie |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Dlaczego:** domyślny `docker-compose.yml` używa `network_mode: host`, co jest niezawodną
konfiguracją na Linuksie/NAS/Pi — sieć mostkowa (bridge) Dockera często nie przekazuje tam opublikowanego portu do
reszty Twojej sieci LAN, co daje klasyczny objaw „działa na `localhost`, z telefonu odmowa połączenia”.
W Docker Desktop (Mac/Windows) tryb host działa tylko na localhost, dlatego tam używa się
`docker-compose.desktop.yml`, który publikuje pulpit na pierwszym wolnym porcie z zakresu 8787-8789, a obraz z kamery WiFi
dla innych komputerów w Twojej sieci na portach 18788-18799, UDP + TCP *(v2.9)*.

Wskazówka, żeby nie wpisywać `-f` za każdym razem:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Zainstaluj Dockera

- **Linux:** Docker Engine + wtyczka Compose — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (backend WSL 2) — https://docs.docker.com/desktop/install/windows-install/

> **Uprawnienia w Linuksie:** jeśli Twój użytkownik nie jest rootem i nie należy do grupy `docker`, poprzedzaj każde
> polecenie `docker` słowem `sudo`. Aby tego uniknąć: `sudo usermod -aG docker $USER`, potem wyloguj się
> i zaloguj ponownie.

## 2. Pobierz i rozpakuj

Z **[najnowszego wydania](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**
pobierz **`lymow-docker-vX.Y.Z.tar.gz`**, rozpakuj go i przejdź do folderu poleceniem `cd`.

## 3. Uruchom

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

Przy pierwszym uruchomieniu budowany jest obraz, co trwa kilka minut (na Pi dłużej). Potem
Toolkit startuje natychmiast.

## 4. Otwórz

**http://localhost:8787** na hoście albo **http://\<IP-hosta\>:8787** z telefonu lub innego
komputera w tej samej sieci. Następnie postępuj według strony **[Pierwsze uruchomienie i logowanie](First-Run-and-Sign-In-pl)**.

**Logowanie przez Google** działa tu bez dodatkowej konfiguracji: kontener zawiera Chromium, więc
przeglądarka logowania otwiera się bezpośrednio w pulpicie i sama kończy logowanie — bez kopiowania i wklejania.

## Twoje dane

Wszystko, co ważne — logowanie, kopie zapasowe map, ustawienia, historia — znajduje się w folderze **`./data`**
obok `docker-compose.yml` (zamontowanym w kontenerze jako `/app/data`). Przetrwa on
`docker compose down`, `up` i przebudowy obrazu.

## Polecenia na co dzień

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Na Macu/Windows dodaj do każdego `-f docker-compose.desktop.yml`.)

## Kontener działa, ale strona się nie ładuje

Sprawdzaj po kolei. `0B / 0B` w kolumnie NET I/O w `docker stats` to normalne i **nie**
oznacza, że kontener nie działa.

1. **Czy host może się z nim połączyć?**
   ```bash
   curl -v http://localhost:8787
   ```
   Działa lokalnie, ale nie z innych urządzeń → zapora lub zły adres IP (kroki 3–4).
   Nie działa też lokalnie → krok 2.
2. **Czy uruchomił się bez błędów i na czym nasłuchuje?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Zapora** —
   - Linux: `sudo ufw status verbose`; jeśli port 8787 nie jest dozwolony,
     `sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload`
     (pulpit: 8787 lub następny wolny port; 18788-18799, UDP + TCP, przenosi obraz z kamery WiFi do przeglądarek na
     innych komputerach w Twojej sieci)
   - Windows: zezwól na ruch przychodzący TCP 8787-8789 i 8792-8799 oraz UDP + TCP 18788-18799 (zaakceptuj monity Dockera albo
     w PowerShellu uruchomionym jako administrator:
     `New-NetFirewallRule -DisplayName "Lymow Toolkit" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787-8789,8792-8799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 18788-18799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 18788-18799`)
   - macOS: zatwierdź monit albo Ustawienia systemowe → Sieć → Zapora.
4. **Właściwy adres IP?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows) albo Ustawienia systemowe →
   Wi-Fi → Szczegóły (macOS). Potem otwórz w przeglądarce `http://<that-IP>:8787`.
5. **Port jest już zajęty?** *(v2.9)* W Docker Desktop plik compose publikuje porty 8787-8789, a Docker bierze pierwszy
   wolny; Toolkit pokazuje link, przez który połączyła się Twoja przeglądarka. Aby użyć innego portu, zmień liczby po lewej, np.
   `- "8888:8787"`, a potem użyj `http://localhost:8888`.

## Automatyczne aktualizacje

Toolkit pokazuje ⚠️, gdy pojawi się nowa wersja, ale kontener nie może sam się podmienić — wymagałoby
to dostępu do gniazda Dockera, a to oznacza uprawnienia roota na hoście. Zaktualizuj go poleceniem:

```bash
docker compose pull
docker compose up -d
docker image prune -f      # removes the old versions' images nothing uses any more
```

Pliki compose ograniczają dziennik kontenera do 3 × 10 MB *(v2.8.3)*, więc nigdy nie rośnie bez końca.

Aby działo się to automatycznie, uruchom obok niego [Watchtower](https://containrrr.dev/watchtower/):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Twój folder `./data` — logowanie, ustawienia, kopie zapasowe map — pozostaje przy tym nietknięty.

## Odinstalowanie / czysty start

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
Twój folder `./data` pozostaje przy tym nietknięty.

Aby usunąć także zapisane logowanie, mapy i ustawienia — **nieodwracalnie**, a `docker compose
down` celowo tego *nie* robi:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
A żeby wyczyścić też zbuforowane warstwy budowania: `docker builder prune`.

## Sklepy z aplikacjami NAS: Unraid, UGREEN, Synology, QNAP

Od **v1.45.0** obraz jest publikowany także w Docker Hub, więc pojawia się, gdy go **wyszukasz**,
i nie trzeba wklejać ścieżki rejestru.

- **Unraid** — karta **Apps**, wyszukaj **lymow**, potem Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — w aplikacji Docker wyszukaj **lymow** w rejestrze albo pobierz
  `appguy77/lymow-toolkit` po nazwie.
- **Docker Desktop / wiersz poleceń**:

```bash
docker pull appguy77/lymow-toolkit
```

Jeśli wolisz, przypnij konkretną wersję: `appguy77/lymow-toolkit:1.45.1`.

**Ustaw tryb sieci na `host`** w każdym z nich, tak jak w domyślnym pliku compose — sieci mostkowe NAS
bardzo często nie przekazują opublikowanego portu do reszty Twojej sieci LAN, a wtedy Toolkit
wygląda na „uruchomiony, ale nieosiągalny”. Zobacz uwagę na początku tej strony.

`ghcr.io/appguy77/lymow-toolkit` nadal działa i to z niego korzystają plik compose i dodatek
Home Assistant — oba rejestry zawierają identyczny obraz, z tymi samymi skrótami (digest). Docker Hub istnieje wyłącznie
dlatego, że interfejsy NAS potrafią przeszukiwać tylko jego.

## Zaawansowane: jeden obraz dla wszystkich procesorów

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
Większość osób tego nie potrzebuje — zwykłe `docker compose up -d` już buduje obraz dla Twojego procesora.
