🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt) · [🇨🇳 简体中文](Install-macOS-zh) · [🇵🇱 Polski](Install-macOS-pl) · [🇭🇷 Hrvatski](Install-macOS-hr) · [🇸🇮 Slovenščina](Install-macOS-sl) · [🇳🇴 Norsk bokmål](Install-macOS-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Install-macOS-ta)

# Pasang pada macOS

Berfungsi pada Mac **Apple Silicon** (siri M / siri A) dan **Intel**.

## 1. Muat turun dan nyahpek

Daripada **[keluaran terkini](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**,
muat turun **`lymow-mac-vX.Y.Z.tar.gz`** dan nyahpeknya (klik dua kali, atau gunakan `tar xzf`). Anda akan
mendapat folder `lymow-mac`.

## 2. Pasang

Buka **Terminal**, `cd` ke dalam folder itu, dan jalankan:

```bash
sudo bash install.sh
```

### Mengapa ini memerlukan `sudo`

Tiada sesiapa patut memberikan hak pentadbir tanpa sebab, jadi inilah sebab yang tepat.

macOS mempunyai ciri privasi yang dipanggil **Akses Rangkaian Setempat** yang menghalang aplikasi daripada berhubung dengan
peranti lain pada rangkaian anda sendiri melainkan anda meluluskannya. Kamera langsung pemotong rumput anda betul-betul begitu:
sambungan terus dari Mac ini ke pemotong rumput pada Wi-Fi anda.

macOS hanya *meminta* kelulusan itu untuk jenis sambungan tertentu, dan kamera bukan salah
satunya. Jika dipasang sebagai aplikasi latar belakang biasa, sambungan Toolkit ke pemotong rumput
ditolak oleh sistem sebelum ia keluar dari Mac — dilaporkan sebagai **"No route to host"** — dan tiada
apa-apa dalam Seting Sistem untuk dihidupkan. Kamera kemudian gagal selama-lamanya pada rangkaian yang
berfungsi dengan sempurna.

Perkhidmatan latar belakang yang dipasang dengan `sudo` tidak tertakluk kepada sekatan itu. Itulah satu-satunya
sebabnya.

`sudo` digunakan **hanya** untuk memasang Toolkit dan perkhidmatan latar belakangnya (dalam `/Library/LaunchDaemons`) serta
aplikasi Desktop. Memulakan Toolkit secara manual dari Terminal juga memerlukan `sudo` *(v2.10.4)*. Tiada apa-apa dihantar ke mana-mana, tiada perisian lain dipasang di seluruh sistem, dan
`sudo bash uninstall.sh` membuang kesemuanya.

### Ia mungkin memindahkan dirinya, dan itu disengajakan

Jika anda menyahpeknya dalam **Muat Turun** (Downloads), **Desktop** atau **Dokumen** (Documents) — atau, sejak v2.10.4, di mana-mana sahaja dalam folder
utama anda — pemasang menyalin dirinya ke `/usr/local/lymow-toolkit` dan meneruskan dari situ; log masuk, tetapan dan
peta anda turut dibawa. macOS menyekat perkhidmatan latar belakang daripada
membaca folder tersebut — walaupun sebagai root — jadi Toolkit yang dipasang di salah satunya tidak akan dapat bermula. Ia memberitahu
anda apabila ia berpindah. Selepas itu pemasangan sebenar berada di situ, dan salinan yang anda nyahpek boleh
dipadam.

Pemasang juga memuat turun pembantu kamera kecil **go2rtc** (diperlukan untuk kamera Wi-Fi langsung) dan
**Python** yang disokong jika Mac anda tidak memilikinya. Tiada apa-apa lagi dipasang di seluruh sistem.

## 3. Bukanya

Toolkit **sudah berjalan** — ia bermula semasa but dan memulakan semula dirinya jika ia berhenti, sama
seperti versi Windows dan Linux.

Klik dua kali **Lymow Toolkit** pada Desktop anda. Ia membuka **http://127.0.0.1:8787**, dan memulakan
perkhidmatan dahulu jika ia dihentikan. Kemudian ikuti
**[Permulaan Pertama dan Log Masuk](First-Run-and-Sign-In-ms)**.

Dari **iPhone/iPad** anda pada Wi-Fi yang sama, gunakan pautan `http://<your-Mac's-IP>:8787` yang
dicetak oleh `install.sh`, kemudian gunakan QR dalam aplikasi → **Tambah ke Skrin Utama** untuk menyimpannya sebagai butang
aplikasi. (Cari IP di bawah menu Apple → Seting Sistem → Wi-Fi → Butiran.) Jika macOS meminta untuk membenarkan
sambungan masuk, klik **Benarkan**.

## Menghentikannya

Gunakan butang **Tutup sistem** dalam Toolkit, di sebelah Log keluar. Ia bertanya dahulu, kerana semasa
Toolkit dimatikan, tiada apa-apa yang memantau pemotong rumput — tiada amaran, tiada sambung automatik, tiada auto-jeda keselamatan.

Mulakannya semula daripada aplikasi **Lymow Toolkit** pada Desktop anda. But semula Mac juga memulakannya
semula; mematikan komputer tidak menyahdayakannya.

## Log masuk dengan Google atau Apple

Log masuk dengan e-mel dan kata laluan terus berfungsi. **"Log masuk dengan Google"** dan **"Log masuk dengan Apple"** memerlukan
pelayar untuk menangkap balasan log masuk, dan `install.sh` menyediakannya untuk anda:

- Ia membina aplikasi pembantu kecil — **"Lymow Sign-In.app"**, yang dicipta terus pada Mac anda semasa
  pemasangan — yang menangkap respons itu. Kali pertama, pelayar anda meminta kebenaran untuk membuka
  **"Lymow Sign-In"**: benarkannya, dan tandakan **Sentiasa benarkan** supaya ia tidak bertanya lagi.
  `install.sh` mencetak `[2b] macOS — Google/Apple sign-in handler registered`.
- Membuka papan pemuka **dari telefon anda atau komputer lain** juga berfungsi: Toolkit
  mengesan bahawa anda tidak berada pada Mac itu sendiri dan menunjukkan pelayar log masuk terus di dalam
  papan pemuka sebaliknya.

Butiran lanjut: **[Permulaan Pertama dan Log Masuk](First-Run-and-Sign-In-ms)**.

## Pilihan: ikon aplikasi yang boleh diklik

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Buka `.dmg` dan seret aplikasi ke dalam Aplikasi.

## Memastikannya berjalan

Mulai **v1.44.0** macOS berjalan sebagai perkhidmatan latar belakang, sama seperti Windows dan Linux. Ia bermula semasa
but, memulakan semula dirinya jika ia berhenti, dan tidak memerlukan tetingkap Terminal dibuka. Ini penting,
kerana **potongan berjadual dan pelindung keselamatan hanya berfungsi semasa Toolkit berjalan**.

Sebelum v1.44.0 ia hanya berjalan selagi tetingkap Terminal kekal dibuka dan tidak pernah kembali selepas
but semula, jadi pemantauan berhenti tanpa amaran. Jika anda menggunakan versi lama, mengemas kini membaiki
perkara itu.

Mac perlu kekal berjaga untuk terus memantau. Jika Mac anda tidur, pertimbangkan untuk menjalankannya pada
mesin yang sentiasa hidup: Raspberry Pi, NAS atau Home Assistant. Lihat
**[Pasang dengan Docker](Install-Docker-ms)** dan
**[Pasang Aplikasi HA (tambahan)](Install-Home-Assistant-ms)**.

Ambil perhatian bahawa Toolkit tidak lagi perlu berada pada rangkaian yang sama dengan pemotong rumput — semuanya kecuali
laluan kamera Wi-Fi percuma berjalan melalui awan. Lihat **[Tab Kawalan jauh](Remote-Tab-ms)** untuk maksudnya
bagi penggunaan data kamera.

## Keperluan

Hanya macOS dan sambungan internet. Toolkit memerlukan **Python 3.10 atau lebih baharu** dan pembantu kamera **go2rtc**;
`install.sh` menemuinya jika anda sudah memilikinya dan memuat turunnya jika belum — tiada apa-apa dipasang
di seluruh sistem dan anda tidak pernah diminta untuk pergi mengambil apa-apa.

(Apple menyertakan Python 3.9, yang terlalu lama. Pemasang mengesannya dan memuat turun versi yang disokong
ke dalam foldernya sendiri tanpa menyentuh sistem anda.)

Pautan dari luar rumah memerlukan pembantu kecil, yang dimuat turun dengan cara yang sama — di latar belakang,
dengan apa yang dilakukannya ditulis ke `vendor/cloudflared/install.log`. Jika muat turun itu tidak selesai,
Toolkit memasangnya sendiri pada kali seterusnya ia bermula (v1.46.3 dan lebih baharu), jadi akses dari luar tidak pernah
memerlukan anda memasang semula. Lihat **[Akses Jauh dan Telefon Anda](Remote-Access-and-Phone-ms)**.

Lebih suka bekas? Gunakan muat turun **[Docker](Install-Docker-ms)** sebaliknya.

## Mengemas kini

Mulai v1.44.0 Toolkit memberitahu anda apabila versi baharu dikeluarkan dan boleh memasangnya untuk anda —
tab **Kemas kini**, atau ⚠️ dalam pengepala. Untuk mengemas kini secara manual, muat turun keluaran
`lymow-mac` yang lebih baharu dan jalankan `sudo bash install.sh` sekali lagi; ia menggunakan semula log masuk dan sandaran anda.
Lihat **[Mengemas Kini](Updating-ms)**.

## Menyahpasang

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Jalankannya dari folder pemasangan sebenar — `/usr/local/lymow-toolkit` jika pemasang telah memindahkan dirinya
ke situ. Ia membuang perkhidmatan latar belakang dan aplikasi Desktop serta fail-failnya.

Lihat **[Menyahpasang](Uninstalling-ms)**.
