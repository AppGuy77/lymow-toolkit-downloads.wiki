🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt) · [🇨🇳 简体中文](Updating-zh) · [🇵🇱 Polski](Updating-pl) · [🇭🇷 Hrvatski](Updating-hr) · [🇸🇮 Slovenščina](Updating-sl) · [🇳🇴 Norsk bokmål](Updating-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Updating-ta)

# Mengemas kini

Mulai **v1.44.0** Toolkit memberitahu anda apabila versi baharu dikeluarkan, dan pada Windows, macOS dan
Linux ia boleh memasangnya untuk anda. Docker dan Home Assistant menunjukkan notis itu dan dikemas kini
dengan cara yang sama seperti biasa.

**Data anda sentiasa disimpan.** Log masuk, sandaran peta, tetapan, sejarah, peta haba dan
cat kawasan yang dipotong kekal selepas setiap kemas kini pada setiap platform. Anda tidak perlu log masuk semula atau
membina semula jadual anda.

Lihat **[Sejarah Keluaran](Release-History)** untuk apa yang berubah dalam setiap versi.

## Datang daripada v2 Beta

v2.7.0 ialah binaan terakhir pada saluran beta, yang ditutup dua minggu selepas ia dikeluarkan. Pemasangan Windows, Linux atau macOS
yang menerima kemas kini v2.7.0 mengikut keluaran rasmi dengan sendirinya mulai saat itu — tiada apa yang perlu dilakukan. Add-on
Home Assistant dan Docker tidak boleh bertukar dengan sendirinya: baris “Pindah ke repositori rasmi” di bawah
pengepala kekal sehingga pemasangan itu berjalan daripada repositori atau imej rasmi. Lihat [Beta](Beta-ms) untuk dua langkahnya.
Data anda disimpan dalam kedua-dua keadaan.

## Notis kemas kini

**⚠️** yang berkelip muncul dalam pengepala, selepas **☕ Derma**, apabila versi baharu tersedia.
Klik padanya untuk melihat apa yang berubah, kemudian **Kemas Kini Sekarang** (Windows, macOS, Linux).

Ia muncul walaupun pemotong rumput di luar talian atau tiada pemotong rumput bersambung *(v2.8.4)*: Toolkit menyemak apabila halaman dibuka,
apabila ia bersambung semula dan apabila anda kembali kepadanya (paling banyak sekali sejam), selain jadual yang anda pilih pada tab
Kemas kini. Melihatnya tidak memasang apa-apa — anda yang memilih, atau kemas kini automatik melakukannya jika anda menghidupkannya.

Anda akan melihatnya berhenti, memasang dan kembali — halaman memuat semula dirinya apabila selesai. Ia mengambil
masa kira-kira seminit.

**Ia tidak pernah mengemas kini semasa pemotong rumput sedang bekerja.** Jika **mana-mana** pemotong rumput pada akaun sedang memotong, dijeda,
berlabuh atau kembali, kemas kini menunggu sehingga kesemuanya di dok atau melahu — setiap pemotong rumput sejak v2.8.1,
bukan hanya yang dipaparkan pada skrin. Kemas kini automatik yang sepatutnya berjalan semasa potongan akan ditangguhkan, bukan
dilangkau. Pada Linux dan macOS, kemas kini memasang pakej versi baharu sebelum ia menukar sebarang fail
(v2.8.1); jika itu gagal, ia berhenti dengan sebabnya dan versi lama terus berjalan.

## Tab Kemas kini

Mulai **v2.7.1** Kemas kini ialah **tab tersendiri**, di sebelah Ikhtisar, Kawalan jauh dan Tetapan, dan bukan lagi
bahagian di dalam Tetapan — jadi ia mudah dicari. Semua yang di bawah terdapat pada tab itu.

| Tetapan | Apa fungsinya |
|---|---|
| **Semak kemas kini** (senarai juntai bawah) | Berapa kerap menyemak: setiap 4 atau 12 jam, harian, mingguan, bulanan — atau tidak pernah |
| **Semak kemas kini** (butang) | Semak sekarang juga, dan bukannya menunggu semakan berjadual seterusnya |
| **Pasang kemas kini secara automatik** | Memasang pada masa yang anda pilih. **v2.8.1 menghidupkannya sekali untuk setiap pemasangan**, bersama notis — matikannya di sini dan ia kekal mati |
| **Pasang pada** | Masa dalam sehari untuk pemasangan automatik — pilih masa apabila pemotong rumput biasanya di dok |
| **Versi Undur** | Kembali ke versi yang lebih awal |

**“Pasang pada” menggunakan [Zon waktu Toolkit](Settings-Tab-ms) anda, bukan jam mesin yang menjalankannya.**
Sebelum v1.45.0 ia menggunakan jam hos, jadi “3:00 PG” pada NAS atau pelayan yang ditetapkan kepada UTC bermaksud
sesuatu yang lain sama sekali. Tetapkan zon itu dahulu.

Hanya keluaran sebenar yang pernah ditawarkan. Binaan ujian (versi `-inc`) tidak pernah diiklankan.

## Mengundur versi

**Kemas kini → Versi Undur** memasang versi yang lebih awal.

**Hanya v1.44.0 dan yang lebih baharu boleh dijadikan sasaran undur.** Keluaran yang lebih awal tiada pengemas kini di dalamnya, jadi
kembali kepadanya akan menyebabkan anda tiada cara untuk mengemas kini lagi kecuali dengan memuat turun semula secara manual.
Pemilih tidak akan menawarkannya.

Senarai itu kosong sehingga anda mempunyai versi untuk dikembalikan — itu normal pada pemasangan baharu, dan
halaman menyatakannya dan bukannya menyembunyikan pilihan itu.

Mengundur lebih berisiko daripada maju: versi yang lebih baharu boleh membaca tetapan lama, tetapi
versi lama tidak pernah melihat apa-apa yang lebih baharu. Kembali hanya jika versi baharu benar-benar telah menimbulkan
masalah kepada anda.

## Windows

Gunakan **Kemas Kini Sekarang**, atau muat turun **`.msi`** yang lebih baharu dan jalankannya. Ia dipasang terus di
atas yang sedia ada — mana-mana versi di atas mana-mana versi lain — dan membersihkan dirinya selepas itu. Perkhidmatan dimulakan semula dengan sendirinya,
dan ikon dulang anda kembali.

Datang daripada pemasangan **`.exe`** lama? Gunakan **Kemas Kini Sekarang** atau jalankan `.msi` — ia mengambil alih perkhidmatan dan
folder pemasangan yang sama serta membuang entri `.exe` lama daripada Add/Remove Programs. Tidak perlu menyahpasang dahulu.

**Ruang cakera.** Sehingga v1.46.1, setiap mesin yang pernah dikemas kini menyimpan pemasang yang terakhir digunakannya —
kira-kira **143 MB**, bersama log pemasangan — dan tiada apa yang pernah membuangnya. Mulai v1.46.2 kedua-duanya
dipadam sebaik sahaja kemas kini selesai, dan apa sahaja yang sudah tertinggal pada mesin anda dibersihkan pada
permulaan seterusnya. Kemas kini yang gagal menyimpan pemasang dan lognya selama seminggu supaya kegagalan itu masih boleh
didiagnosis. Saiz yang ditunjukkan dalam **Tambah atau alih keluar atur cara** kini juga betul; dahulu ia dilaporkan
jauh melebihi apa yang sebenarnya dipasang.

## macOS

Gunakan **Kemas Kini Sekarang**. Untuk mengemas kini secara manual, muat turun keluaran `lymow-mac` yang lebih baharu dan jalankan:

```bash
sudo bash install.sh
```

`sudo` diperlukan mulai v1.44.0 — lihat **[Pasang pada macOS](Install-macOS-ms)** untuk sebabnya.

## Linux / Ubuntu / Raspberry Pi

Gunakan **Kemas Kini Sekarang**, atau muat turun keluaran `lymow-ubuntu` yang lebih baharu, nyahmampatkannya dan jalankan semula:

```bash
sudo bash install.sh
```

Ia idempoten — ia menggunakan semula log masuk dan sandaran anda, mengemas kini aplikasi dan memulakan semula perkhidmatan.

## Docker

Toolkit menunjukkan notis itu tetapi bekas tidak boleh menggantikan dirinya sendiri — itu memerlukan akses kepada
soket Docker, yang bersamaan dengan root pada hos. **Untuk kemas kini automatik**, tab Kemas kini mempunyai
**Hidupkan kemas kini automatik** dengan langkah bernombor dan butang Salin *(v2.8.1)*: blok compose untuk
fork Watchtower yang diselenggara (`nickfedor/watchtower`) yang hanya mengemas kini bekas `lymow-toolkit` pada jam 3:00 PG
dalam zon waktu anda. Jika tidak, kemas kininya dengan cara biasa:

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

`docker image prune -f` membuang imej versi lama yang tidak digunakan lagi — banyak persediaan Docker menyimpan setiap
versi lama jika tidak. Log bekas itu sendiri dihadkan kepada 3 × 10 MB oleh fail compose *(v2.8.3)*.

### Mengemas kini daripada versi yang lebih lama daripada v1.44.0 — lakukan ini sekali

Pemasangan lama **membina imej pada mesin anda sendiri** dan bukannya menarik imej siap bina, jadi
`docker compose pull` tidak melakukan apa-apa untuknya dan setiap kemas kini membina semula dari awal.

Gantikan `docker-compose.yml` anda dengan yang terdapat dalam muat turun `lymow-docker` baharu, atau ubah
baris build sendiri:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit:latest    # was:  build: .
```

Kemudian `docker compose pull && docker compose up -d`. Mulai saat itu, kemas kini hanyalah muat turun.
`./data` anda — log masuk, tetapan, sandaran peta — tidak disentuh.

**Untuk mengemas kini secara automatik**, jalankan [Watchtower](https://hub.docker.com/r/nickfedor/watchtower) (fork yang diselenggara dan digunakan oleh tab Kemas kini) bersamanya:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nickfedor/watchtower --cleanup lymow-toolkit
```

Folder `./data` anda tidak disentuh oleh semua ini.

## Home Assistant

Home Assistant menunjukkan butang **Update** pada halaman add-on apabila versi baharu dikeluarkan. Klik
padanya — itu sahaja prosesnya.

**Untuk mengemas kini secara automatik**, hidupkan **Auto update** pada halaman add-on yang sama. **Watchdog**,
di sebelahnya, memulakan semula add-on jika ia berhenti — wajar dihidupkan untuk pemotong rumput yang sedang dipantau.
**v2.8.1 menghidupkan kedua-duanya sekali** untuk add-on (Home Assistant mengesahkannya), dan tab Kemas kini Toolkit
menunjukkan kedua-dua suis.

Kemas kini add-on ialah tugas Supervisor, yang sudah tahu cara melakukannya dengan selamat, jadi Toolkit
tidak cuba melakukannya sendiri.

## Bagaimana saya tahu versi yang saya gunakan?

Ia ditunjukkan dalam pengepala papan pemuka. Jika ia pernah menunjukkan **0.0.0**, ada sesuatu yang tidak kena dengan
pemasangan — nyatakannya dalam [laporan pepijat](Reporting-Bugs-and-Security-ms).

## Patutkah saya mengemas kini?

Ya, secara amnya — kebanyakan keluaran ialah pembetulan pepijat untuk masalah yang dihadapi orang di lapangan, dan
[log perubahan](Release-History) ditulis dalam bahasa yang mudah supaya anda dapat melihat sama ada sesuatu pembetulan menjejaskan
anda. Hanya versi terkini disokong untuk laporan pepijat dan pembetulan keselamatan.
