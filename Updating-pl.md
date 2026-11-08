🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt) · [🇨🇳 简体中文](Updating-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Updating-hr) · [🇸🇮 Slovenščina](Updating-sl) · [🇳🇴 Norsk bokmål](Updating-nb) · [🇲🇾 Bahasa Melayu](Updating-ms) · [🇮🇳 தமிழ்](Updating-ta)

# Aktualizacja

Od **v1.44.0** Toolkit informuje Cię o nowej wersji, a na Windows, macOS i
Linux potrafi ją zainstalować za Ciebie. Docker i Home Assistant pokazują powiadomienie i są aktualizowane
tak jak zawsze.

**Twoje dane są zawsze zachowywane.** Logowanie, kopie zapasowe map, ustawienia, historia, mapy cieplne i
zamalowany skoszony obszar przetrwają każdą aktualizację na każdej platformie. Nigdy nie musisz logować się ponownie ani
odtwarzać harmonogramów.

Zobacz **[Historia wydań](Release-History)**, aby sprawdzić, co zmieniło się w każdej wersji.

## Przejście z v2 Beta

v2.7.0 to ostatnia kompilacja na kanale beta, który zostanie zamknięty dwa tygodnie po jej wydaniu. Instalacja na Windows, Linux lub macOS,
która przyjęła aktualizację v2.7.0, od tego momentu sama podąża za oficjalnymi wydaniami — nic nie musisz robić. Dodatek Home
Assistant i Docker nie mogą przełączyć się same: wiersz „Przejdź do oficjalnego repozytorium” pod
nagłówkiem pozostaje, dopóki instalacja nie działa z oficjalnego repozytorium lub obrazu. Dwa kroki opisuje strona [Beta](Beta-pl).
Twoje dane są zachowywane w obu przypadkach.

## Powiadomienie o aktualizacji

Migające **⚠️** pojawia się w nagłówku, za **☕ Wesprzyj**, gdy dostępna jest nowa wersja.
Kliknij je, aby zobaczyć, co się zmieniło, a potem **Aktualizuj teraz** (Windows, macOS, Linux).

Pokazuje się nawet wtedy, gdy kosiarka jest offline albo żadna kosiarka nie jest połączona *(v2.8.4)*: Toolkit sprawdza po otwarciu strony,
po ponownym połączeniu i gdy do niej wracasz (najwyżej raz na godzinę), oprócz harmonogramu wybranego na karcie
Aktualizacje. Samo pojawienie się powiadomienia niczego nie instaluje — decydujesz Ty albo automatyczne aktualizacje, jeśli je włączysz.

Zobaczysz, jak Toolkit się zatrzymuje, instaluje i wraca — strona przeładuje się sama, gdy skończy. Trwa to
około minuty.

**Nigdy nie aktualizuje się, gdy kosiarka pracuje.** Jeśli **którakolwiek** kosiarka na koncie kosi, jest wstrzymana,
dokuje lub wraca, aktualizacja czeka, aż wszystkie będą w stacji lub bezczynne — od v2.8.1 dotyczy to każdej kosiarki,
nie tylko tej na ekranie. Automatyczna aktualizacja, która wypadłaby w trakcie koszenia, zostaje odłożona, a nie
pominięta. Na Linux i macOS aktualizacja instaluje pakiety nowej wersji, zanim podmieni jakikolwiek plik
(v2.8.1); jeśli to się nie uda, zatrzymuje się z podaniem przyczyny, a stara wersja działa dalej.

## Karta Aktualizacje

Od **v2.7.1** Aktualizacje to **osobna karta** obok Przegląd, Pilot i Ustawienia, a nie
sekcja w Ustawieniach — dzięki temu łatwo ją znaleźć. Wszystko poniżej jest na tej karcie.

| Ustawienie | Co robi |
|---|---|
| **Sprawdź aktualizacje** (lista rozwijana) | Jak często sprawdzać: co 4 lub 12 godzin, codziennie, co tydzień, co miesiąc — albo nigdy |
| **Sprawdź aktualizacje** (przycisk) | Sprawdza od razu, zamiast czekać na następne zaplanowane sprawdzenie |
| **Instaluj aktualizacje automatycznie** | Instaluje o wybranej przez Ciebie godzinie. **v2.8.1 włącza to jednorazowo w każdej instalacji**, z powiadomieniem — wyłącz to tutaj, a pozostanie wyłączone |
| **Zainstaluj o** | Pora dnia automatycznych instalacji — wybierz taką, gdy kosiarka zwykle stoi w stacji |
| **Cofnij wersję** | Powrót do wcześniejszej wersji |

**„Zainstaluj o” używa Twojej [strefy czasowej Toolkita](Settings-Tab-pl), a nie zegara komputera, na którym
działa.** Przed v1.45.0 używało zegara hosta, więc „3:00” na NAS-ie lub serwerze ustawionym na UTC oznaczało
zupełnie inną godzinę. Najpierw ustaw strefę.

Proponowane są wyłącznie prawdziwe wydania. Kompilacje testowe (wersje `-inc`) nigdy nie są ogłaszane.

## Cofanie wersji

**Aktualizacje → Cofnij wersję** instaluje wcześniejszą wersję.

**Cofnąć można tylko do v1.44.0 lub nowszej.** Wcześniejsze wydania nie mają w sobie aktualizatora, więc
powrót do jednego z nich zostawiłby Cię bez możliwości ponownej aktualizacji inaczej niż przez ręczne pobranie.
Lista wyboru ich nie proponuje.

Lista jest pusta, dopóki nie masz wersji, do której można wrócić — to normalne w świeżej instalacji, a
strona mówi o tym wprost, zamiast ukrywać tę opcję.

Cofanie się jest bardziej ryzykowne niż aktualizacja do przodu: nowsza wersja potrafi odczytać starsze ustawienia, ale
starsza wersja nigdy nie widziała niczego nowszego. Wracaj tylko wtedy, gdy nowa wersja faktycznie sprawiła
Ci problem.

## Windows

Użyj **Aktualizuj teraz** albo pobierz nowszy plik **`.msi`** i uruchom go. Instaluje się bezpośrednio na
istniejącej wersji — dowolną wersję na dowolnej innej — i sam po sobie sprząta. Usługa uruchamia się ponownie sama,
a ikona w zasobniku wraca.

Przechodzisz ze starej instalacji **`.exe`**? Użyj **Aktualizuj teraz** albo uruchom `.msi` — przejmuje tę samą usługę i
folder instalacji oraz usuwa stary wpis `.exe` z okna Dodaj/usuń programy. Nie trzeba najpierw odinstalowywać.

**Miejsce na dysku.** Do v1.46.1 każdy komputer, który kiedykolwiek się aktualizował, przechowywał ostatnio użyty instalator —
około **143 MB** razem z dziennikiem instalacji — i nic go nigdy nie usuwało. Od v1.46.2 oba są
usuwane, gdy aktualizacja się zakończy, a wszystko, co już zostało na Twoim komputerze, jest sprzątane przy
następnym uruchomieniu. Nieudana aktualizacja zachowuje swój instalator i dziennik przez tydzień, aby awarię można było nadal
zdiagnozować. Rozmiar pokazywany w **Dodaj lub usuń programy** jest teraz również poprawny; wcześniej był podawany
znacznie powyżej tego, co faktycznie jest zainstalowane.

## macOS

Użyj **Aktualizuj teraz**. Aby zamiast tego zaktualizować ręcznie, pobierz nowsze wydanie `lymow-mac` i uruchom:

```bash
sudo bash install.sh
```

Od v1.44.0 wymagane jest `sudo` — dlaczego, wyjaśnia **[Instalacja na macOS](Install-macOS-pl)**.

## Linux / Ubuntu / Raspberry Pi

Użyj **Aktualizuj teraz** albo pobierz nowsze wydanie `lymow-ubuntu`, rozpakuj je i uruchom ponownie:

```bash
sudo bash install.sh
```

Można to robić wielokrotnie bez skutków ubocznych — skrypt używa ponownie Twojego logowania i kopii zapasowych, aktualizuje aplikację i uruchamia usługę ponownie.

## Docker

Toolkit pokazuje powiadomienie, ale kontener nie może sam się podmienić — wymagałoby to dostępu do
gniazda Dockera, co na hoście oznacza uprawnienia roota. **Do automatycznych aktualizacji** karta Aktualizacje ma
**Włącz automatyczne aktualizacje** z ponumerowanymi krokami i przyciskami Kopiuj *(v2.8.1)*: blok compose dla
utrzymywanego forka Watchtower (`nickfedor/watchtower`), który aktualizuje tylko kontener `lymow-toolkit` o 3:00
w Twojej strefie czasowej. W przeciwnym razie aktualizuj go w zwykły sposób:

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

`docker image prune -f` usuwa obrazy starych wersji, których nic już nie używa — wiele konfiguracji Dockera w przeciwnym razie przechowuje każdą
starą wersję. Dziennik samego kontenera jest ograniczony przez pliki compose do 3 × 10 MB *(v2.8.3)*.

### Aktualizacja z wersji starszej niż v1.44.0 — zrób to raz

Starsze instalacje **budują obraz na Twoim własnym komputerze** zamiast pobierać gotowy, więc
`docker compose pull` nic dla nich nie robi, a każda aktualizacja buduje wszystko od zera.

Zastąp swój `docker-compose.yml` plikiem z nowego pobrania `lymow-docker` albo zmień
wiersz build samodzielnie:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit:latest    # was:  build: .
```

Potem `docker compose pull && docker compose up -d`. Od tej chwili aktualizacje to zwykłe pobranie.
Twój folder `./data` — logowanie, ustawienia, kopie zapasowe map — pozostaje nietknięty.

**Aby aktualizować automatycznie**, uruchom obok niego [Watchtower](https://hub.docker.com/r/nickfedor/watchtower) (utrzymywany fork, którego używa karta Aktualizacje):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nickfedor/watchtower --cleanup lymow-toolkit
```

Twój folder `./data` pozostaje nietknięty przez to wszystko.

## Home Assistant

Home Assistant pokazuje przycisk **Aktualizuj** na stronie dodatku, gdy jest dostępna nowa wersja. Kliknij
go — to cały proces.

**Aby aktualizować automatycznie**, włącz **Automatyczna aktualizacja** na tej samej stronie dodatku. **Watchdog**
obok niej uruchamia dodatek ponownie, jeśli kiedykolwiek się zatrzyma — warto go mieć włączonego, gdy kosiarka jest monitorowana.
**v2.8.1 włącza oba jednorazowo** dla dodatku (Home Assistant to potwierdza), a karta Aktualizacje w Toolkicie
pokazuje oba przełączniki.

Aktualizacje dodatków należą do Supervisora, który już wie, jak przeprowadzać je bezpiecznie, więc Toolkit
nie próbuje robić tego sam.

## Jak sprawdzić, której wersji używam?

Jest pokazana w nagłówku pulpitu. Jeśli kiedykolwiek widać tam **0.0.0**, coś poszło nie tak z
instalacją — napisz o tym w [zgłoszeniu błędu](Reporting-Bugs-and-Security-pl).

## Czy warto aktualizować?

Tak, zasadniczo — większość wydań to poprawki błędów, na które ludzie trafili w praktyce, a
[lista zmian](Release-History) jest napisana prostym językiem, więc możesz sprawdzić, czy dana poprawka dotyczy
Ciebie. Zgłoszenia błędów i poprawki bezpieczeństwa obsługiwane są tylko dla najnowszej wersji.
