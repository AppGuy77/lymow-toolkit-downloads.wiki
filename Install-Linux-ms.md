🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt) · [🇨🇳 简体中文](Install-Linux-zh) · [🇵🇱 Polski](Install-Linux-pl) · [🇭🇷 Hrvatski](Install-Linux-hr) · [🇸🇮 Slovenščina](Install-Linux-sl) · [🇳🇴 Norsk bokmål](Install-Linux-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Install-Linux-ta)

# Pasang pada Linux / Ubuntu / Raspberry Pi

Dipasang sebagai **perkhidmatan latar belakang 24/7** pada Ubuntu, Debian, Raspberry Pi OS dan yang serupa.
Berfungsi pada mesin Intel/AMD dan ARM. Ini persediaan terbaik untuk penjadualan, kerana
mesin itu biasanya sentiasa hidup.

Lebih suka bekas? Gunakan **[Docker](Install-Docker-ms)** sebagai ganti — aplikasi yang sama.

## 1. Muat turun dan nyahpek

Daripada **[keluaran terkini](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Pasang

```bash
sudo bash install.sh
```

Itu sahaja pemasangannya. Ia menyediakan persekitaran Python setempat, memasang pembantu kamera kecil **go2rtc** (diperlukan
untuk kamera Wi-Fi langsung), memasang perkhidmatan latar belakang, membuka tembok api, secara pilihan mengambil
pembantu akses jauh, dan kemudian mencetak **pautan setempat dan kod QR** anda.

Setiap langkah melaporkan apa yang sebenarnya berlaku — jika sesuatu tidak dapat dipasang ia menyatakannya, dan
menunjukkan ralat sebenar dan bukannya mesej umum. Pautan yang dicetaknya disemak sebelum ia
ditunjukkan.

Pembantu akses jauh dimuat turun di latar belakang supaya ia tidak sekali-kali melambatkan pemasangan, dan apa yang
dilakukannya ditulis ke `vendor/cloudflared/install.log`. Jika muat turun itu tidak selesai, Toolkit
memasang pembantu itu sendiri pada kali seterusnya ia bermula (v1.46.3 dan lebih baharu) — anda tidak perlu memasang semula.

Ia selamat dijalankan semula — ia idempoten, dan menjalankannya semula ialah cara anda mengemas kini.

## 3. Bukanya

- Pada mesin ini: **http://127.0.0.1:8787**
- Dari telefon atau peranti lain pada Wi-Fi yang sama: pautan `http://<this-ip>:8787` yang
  dicetak oleh `install.sh`.

Pada telefon anda, gunakan **Tambah ke Skrin Utama** untuk menyimpannya sebagai butang aplikasi. Kemudian ikuti
**[Permulaan Pertama dan Log Masuk](First-Run-and-Sign-In-ms)**.

## Log masuk dengan Google — desktop *dan* pelayan tanpa kepala (headless)

Log masuk dengan e-mel/kata laluan berfungsi sama di mana-mana, tanpa langkah tambahan. **“Log masuk dengan
Google”** memerlukan pelayar sebenar untuk menangkap balasan Google, dan `install.sh` menyediakan keadaan
yang berkenaan dengan anda:

- **Desktop Ubuntu** (mesin ini mempunyai desktop grafik): ia mendaftarkan pengendali log masuk,
  jadi log masuk Google selesai dengan sendirinya — klik, pilih akaun anda, siap. Anda akan melihat
  `[2b] Desktop detected — Google sign-in handler registered`.
  Membuka papan pemuka dari **telefon atau PC lain** juga berfungsi: Toolkit mengesan bahawa
  penonton tiada pada mesin ini dan menunjukkan pelayar log masuk terus di dalam papan pemuka.
- **Pelayan tanpa kepala** (Ubuntu Server, Pi tanpa desktop): tiada pelayar setempat untuk
  menangkap balasan, jadi `install.sh` memasang pelayar kecil pada mesin itu (Chromium) dan “Log masuk
  dengan Google” terbuka **terus di dalam papan pemuka** — anda log masuk di sana dan ia selesai dengan
  sendirinya, tiada apa-apa untuk disalin atau ditampal. Anda akan melihat
  `[2b] Headless server — Google sign-in opens an on-box browser…`.
  Jika Chromium tidak dapat dipasang, ia beralih kepada menampal alamat yang dikembalikan — dan
  **log masuk dengan e-mel/kata laluan mengelakkan semua ini** pada pelayan.

## Perkhidmatan

Pemasang mencipta perkhidmatan systemd yang bermula semasa but dan dimulakan semula apabila gagal:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Biarkan ia berjalan.** Pemotongan berjadual, pelindung keselamatan dan rakaman sejarah semuanya dijalankan dari
mesin ini — tab pelayar tidak perlu dibuka, tetapi perkhidmatan itu memang perlu berjalan.

## Pilihan

| Pemboleh ubah | Kesan |
|---|---|
| `LYMOW_PORT=8791` | Tukar port yang didengarinya — peraturan tembok api, pautan yang dicetak dan perkhidmatan semuanya mengikutinya |
| `LYMOW_NO_REMOTE=1` | Langkau muat turun pembantu akses jauh semasa pemasangan |

Contohnya: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Mengemas kini

Mulai **v1.44.0** Toolkit memberitahu anda apabila versi baharu dikeluarkan dan boleh memasangnya untuk anda —
tab **Kemas kini**, atau ⚠️ dalam pengepala. Untuk mengemas kini secara manual, muat turun keluaran
yang lebih baharu, nyahpek di atas/di sebelah folder lama, dan jalankan `sudo bash install.sh` sekali lagi. Ia menggunakan semula
log masuk dan sandaran anda. Lihat **[Mengemas kini](Updating-ms)**.

## Menghentikannya

Gunakan butang **Tutup sistem** dalam Toolkit, di sebelah Log keluar. Ia bertanya dahulu, kerana semasa
Toolkit dimatikan tiada apa-apa yang memerhati pemotong rumput.

Pada pelayan tanpa kepala, ingat bahawa anda memerlukan akses terminal atau SSH untuk memulakannya semula:

```bash
sudo systemctl start lymow
```

But semula mesin juga memulakannya semula — menutupnya tidak melumpuhkan perkhidmatan.

## Menyahpasang

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Lihat **[Menyahpasang](Uninstalling-ms)**.

## Ada masalah?

- **Boleh dicapai pada `localhost` tetapi ditolak dari peranti lain** → tembok api. Semak
  `sudo ufw status verbose`; jika 8787 tidak dibenarkan:
  ```bash
  sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload
  ```
  (*v2.9:* papan pemuka berada pada 8787, atau port bebas seterusnya jika 8787 sudah digunakan — 8790 dan 8791 dikhaskan untuk Lymow Remote;
  18788-18799, UDP + TCP, membawa gambar kamera WiFi ke pelayar pada PC lain dalam rangkaian anda. Pemasang membuka
  port ini untuk anda.)
- **Tidak boleh dicapai langsung** → semak `sudo systemctl status lymow` dan
  `sudo journalctl -u lymow -n 50`.

Lebih lanjut dalam **[Penyelesaian Masalah](Troubleshooting-ms)**.
