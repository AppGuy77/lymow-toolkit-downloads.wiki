🌐 [🇬🇧 English](First-Run-and-Sign-In) · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · [🇫🇷 Français](First-Run-and-Sign-In-fr) · [🇪🇸 Español](First-Run-and-Sign-In-es) · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · [🇵🇹 Português](First-Run-and-Sign-In-pt) · [🇨🇳 简体中文](First-Run-and-Sign-In-zh) · [🇵🇱 Polski](First-Run-and-Sign-In-pl) · [🇭🇷 Hrvatski](First-Run-and-Sign-In-hr) · [🇸🇮 Slovenščina](First-Run-and-Sign-In-sl) · [🇳🇴 Norsk bokmål](First-Run-and-Sign-In-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](First-Run-and-Sign-In-ta)

# Permulaan Pertama dan Log Masuk

Terdapat **dua log masuk berasingan**, dan mencampuradukkannya ialah kekeliruan paling biasa pada permulaan pertama:

1. **Kata laluan papan pemuka** — anda mereka cipta ini pada pelancaran pertama. Ia melindungi halaman web
   Toolkit sendiri, kerana halaman itu boleh dicapai dari rangkaian anda.
2. **Akaun Lymow anda** — e-mel dan kata laluan yang sama (atau akaun Google atau Apple) yang anda gunakan dalam
   aplikasi Lymow rasmi. Inilah yang membolehkan Toolkit melihat dan mengawal pemotong rumput anda.

## Langkah 1 — Buka papan pemuka

| Tempat anda memasangnya | Alamat |
|---|---|
| Windows | `http://localhost:8787` (atau pintasan desktop) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787`, atau pautan yang dicetak oleh `install.sh` |
| Docker | `http://localhost:8787` |
| Home Assistant | **Open Web UI** pada halaman tambahan |

Dari telefon atau komputer lain, gunakan `http://<that-computer's-IP>:8787`.

*(v2.9)* Jika program lain sudah menggunakan 8787, Toolkit mengambil port bebas seterusnya (8788, 8789, kemudian 8792–8799) dan
mengekalkannya sejak itu; pintasan, dulang sistem, kod QR telefon dan **Tetapan → Akses Telefon & Pemberitahuan** menunjukkan pautan
yang sebenar.

## Langkah 2 — Tetapkan kata laluan papan pemuka anda

Pada pelancaran pertama ia meminta anda mencipta kata laluan. Pilih kata laluan yang **kuat** — inilah satu-satunya
perkara yang menghalang antara pemotong rumput anda dan sesiapa sahaja yang boleh mencapai alamat itu, dan ia juga
yang melindungi pautan luar rumah jika anda menghidupkannya kemudian.

Selepas itu anda kekal log masuk pada pelayar tersebut; anda tidak perlu menaipnya setiap masa.

**Cara ia disimpan.** Kata laluan anda tidak pernah disimpan sebagai teks. Ia melalui 600,000 pusingan
PBKDF2-HMAC-SHA256 dengan garam rawak, dan hanya hasilnya yang disimpan — pada mesin anda sendiri, dalam fail
yang tidak pernah dihantar bersama pemasang. Menaik taraf daripada versi lama mengekalkan kata laluan sedia ada anda; ia
dilindungi semula secara automatik apabila anda log masuk kali seterusnya.

**Sekatan kata laluan salah.** Lima percubaan gagal menyekat peranti itu selama 15 minit, dan skrin log
masuk mengira baki percubaan anda. Ia **bagi setiap peranti**, dengan sengaja: jika seseorang mula
meneka pada pautan luar rumah anda, mereka disekat sementara anda masih boleh log masuk seperti biasa dari
rumah. Sekatan itu kekal walaupun Toolkit dimulakan semula, jadi ia tidak boleh dikosongkan dengan mematikan dan menghidupkannya semula.

**Terlupa?** Gunakan *Lupa kata laluan?* pada skrin log masuk — lihat [Penyelesaian Masalah](Troubleshooting-ms).
Ia mengosongkan kata laluan papan pemuka dan melog keluar Toolkit daripada akaun Lymow anda, supaya orang asing tidak dapat
mencapai pemotong rumput anda hanya dengan kata laluan baharu.

## Langkah 3 — Log masuk dengan akaun Lymow anda

Pilih **rantau** anda dan log masuk. Rantau itu mesti sepadan dengan rantau tempat akaun Lymow anda
dicipta:

- **AS Timur (Ohio) — Amerika**
- **Eropah (Ireland)**
- **Asia Pasifik (Sydney)**
- **Asia Pasifik (Hong Kong)**
- **Asia Pasifik (Singapura)**

> **Pemotong rumput tidak muncul?** Sembilan kali daripada sepuluh, rantaunya salah. Gunakan **Log keluar** →
> **Log keluar dari peranti ini** dalam pengepala dan log masuk semula dengan rantau yang lain.

### E-mel dan kata laluan

Berfungsi di mana-mana tanpa langkah tambahan. Pilihan paling mudah, terutamanya pada pelayan tanpa skrin.

### Log masuk dengan Google

Disokong pada Windows, macOS, Linux, Docker dan tambahan Home Assistant. Cara ia diselesaikan
bergantung pada tempat anda berada:

- **Di komputer yang menjalankan Toolkit** — tetingkap log masuk dibuka, anda memilih akaun Google
  anda, dan ia selesai dengan sendirinya. Tetingkap itu mungkin **tertutup sendiri** sebaik sahaja Google
  mengembalikan kawalan; itu perkara biasa. Kembali ke tab Toolkit dan anda sudah log masuk.
- **Melihat dari telefon atau komputer lain** — pelayar log masuk berjalan **pada komputer
  Toolkit** dan distrimkan ke dalam papan pemuka. Dua perkara yang perlu dijangka:
  - **Pengurus kata laluan** telefon anda **tidak akan mengisi secara automatik**, kerana pelayar itu bukan pada
    telefon anda. Sediakan kata laluan Google anda untuk ditaip sekali.
  - Selebihnya selesai dengan sendirinya — tiada apa-apa untuk disalin atau ditampal.

### Log masuk dengan Apple *(v2.5)*

Untuk akaun aplikasi Lymow yang merupakan Akaun Apple. Ia berfungsi di semua tempat log masuk Google berfungsi — Windows,
macOS, Linux, Docker dan tambahan Home Assistant — dan diselesaikan dengan cara yang sama:

- **Di komputer yang menjalankan Toolkit** — halaman log masuk Apple dibuka dalam pelayar anda sendiri. Masukkan
  e-mel dan kata laluan Akaun Apple anda, kemudian kod 6 digit yang ditunjukkan oleh Apple pada iPhone, iPad atau
  Mac anda. Pilihan **Log masuk dengan iPhone** milik Apple juga tersedia di sini.
- **Melihat dari telefon atau komputer lain** — halaman log masuk berjalan **pada komputer
  Toolkit** dan distrimkan ke dalam papan pemuka. Log masuk dengan e-mel dan kata laluan Akaun Apple anda
  serta kod 6 digit; **Log masuk dengan iPhone tidak ditawarkan di situ**, kerana pilihan itu memerlukan
  pelayar menjadi peranti di sebelah iPhone anda, dan pelayar ini bukan. Pengurus kata laluan telefon anda juga
  tidak akan mengisi secara automatik — sediakan kata laluan untuk ditaip sekali.

### Kekal log masuk *(v1.49)*

Log masuk Lymow anda mempunyai jangka hayat yang ditetapkan oleh awan Lymow sendiri — kira-kira sebulan — dan tiada apa-apa dalam
Toolkit yang boleh memanjangkannya. Apabila ia tamat, Toolkit berkata **“Token anda telah tamat tempoh, sila
log masuk semula.”** dan menunjukkan skrin ini sekali lagi, dengan e-mel dan rantau anda sudah diisi. Pemotong rumput anda,
petanya, zon anda dan setiap tetapan tidak terusik, dan pautan luar rumah yang anda simpan terus
berfungsi, jadi anda boleh log masuk dari mana-mana sahaja anda berada.

Untuk menghalangnya daripada berlaku langsung, tandakan **Kekal log masuk** sebelum anda log masuk. Toolkit kemudian melog
masuk semula dirinya sendiri sejak itu. Untuk itu ia menyimpan kata laluan Lymow anda pada komputer tersebut, jadi ia meminta
anda mengesahkan dahulu dan memberitahu anda apa yang melindunginya di situ:

- **Windows dan macOS** menyerahkannya kepada perlindungan sistem pengendalian itu sendiri.
- **Selainnya, termasuk setiap Raspberry Pi**, mengikatnya kepada perkakasan mesin itu — kad SD
  yang disalin, folder yang disalin atau sandaran tidak membuka apa-apa pada mesin lain.

Ia mati secara lalai. Nyahtandakannya apabila anda log masuk kali seterusnya, atau gunakan **Log keluar** → **Log keluar dari peranti ini**, untuk membuang kata laluan
yang disimpan. **Akaun Google dan Apple tidak boleh menggunakannya** — tiada kata laluan untuk disimpan, jadi Google dan
Apple bertanya semula kira-kira sebulan sekali.

Apa sahaja yang boleh dibaca oleh sesiapa yang mempunyai akses penuh ke komputer itu, mereka boleh membacanya semasa ia berjalan; itu
benar bagi mana-mana aplikasi yang melog masuk dirinya sendiri, termasuk aplikasi Lymow rasmi. Yang dihalang oleh ciri ini ialah salinan
fail anda menjadi berguna di tempat lain.

Butiran khusus platform ada dalam setiap panduan pemasangan: **[Windows](Install-Windows-ms)** ·
**[macOS](Install-macOS-ms)** · **[Linux](Install-Linux-ms)** · **[Docker](Install-Docker-ms)** ·
**[Home Assistant](Install-Home-Assistant-ms)**.

## Langkah 4 — Pilih pemotong rumput anda

Jika akaun anda hanya mempunyai **satu** pemotong rumput, Toolkit bersambung kepadanya secara automatik. Jika lebih daripada satu,
pilihnya dalam pengepala — dan kali seterusnya ia dibuka pada **pemotong rumput yang terakhir anda gunakan**.

> **Keselamatan berbilang pemotong rumput:** apabila anda menukar pemotong rumput, Toolkit menunjukkan *“Memuatkan peta semasa
> pemotong rumput ini…”* sehingga peta langsung pemotong rumput itu sendiri tiba. Itu disengajakan — ia menjadikannya
> mustahil untuk menghantar arahan berdasarkan peta pemotong rumput yang salah, yang boleh menyebabkan robot kehilangan
> kedudukannya.

## Langkah 5 — Biarkan ia bersedia

Peta **Kalendar** dan **Kesegaran** membaca sejarah potongan *sebenar* anda daripada awan Lymow, halaman
demi halaman, serta butiran setiap potongan. Toolkit mula menyediakan kedua-duanya sebaik sahaja anda
bersambung, jadi biasanya ia sudah sedia apabila anda membukanya — tetapi pada pembukaan pertama, atau melalui
sambungan perlahan, jangkakan penunjuk putaran yang singkat. Selepas itu ia disimpan dalam cache, dan membiarkan Toolkit
berjalan memastikan ia sentiasa sedia.

## Langkah 6 — Sediakan ia untuk kegunaan sebenar

Langkah pertama yang munasabah:

1. **[Tetapan](Settings-Tab-ms)** → tetapkan unit anda (Imperial/Metrik), kemudian **Zon waktu** (bahagiannya
   sendiri) — tetapkannya kepada zon tempat **pemotong rumput** berada. Ia mengawal setiap waktu yang ditunjukkan oleh Toolkit dan
   setiap waktu ia bertindak: log, kalendar potongan, jadual, lampu malam dan kemas kini automatik.
2. **[Tetapan](Settings-Tab-ms)** → hidupkan **[pelindung keselamatan](Safety-Guards-and-Auto-Recovery-ms)**
   yang anda mahu. Inilah ciri yang menjadi sebab kebanyakan orang memasang Toolkit.
3. **[Ikhtisar](Overview-Tab-ms)** → buka **Tetapan memotong** dan semak
   **[tetapan pemotongan](Cutting-Settings-Explained-ms)** anda.
4. **[Kalendar](Calendar-and-Scheduling-ms)** → sediakan jadual.
5. **[Akses Jauh dan Telefon Anda](Remote-Access-and-Phone-ms)** → imbas QR dan tambahkannya ke
   skrin utama anda.

## Satu peraturan yang perlu diingat

**Toolkit hanya berfungsi semasa ia sedang berjalan.** Penjadualan, auto-jeda keselamatan dan pemulihan
ralat, peta haba dan rakaman sejarah semuanya berlaku pada *komputer anda*, bukan pada pemotong rumput.
Tab pelayar **tidak** perlu dibuka — tetapi program itu mesti sedang berjalan. Pada
Windows dan Linux, pemasang menyediakannya sebagai perkhidmatan latar belakang yang sentiasa hidup; pada macOS
anda membiarkan `./lymow` berjalan; dengan Docker dan Home Assistant, bekas (container) yang menguruskannya.

## Tersekat?

**[Penyelesaian Masalah](Troubleshooting-ms)** merangkumi halaman yang tidak dapat dicapai, rantau yang salah, pemotong rumput yang tidak
tersenarai, dan mesej “aplikasi lain sedang menggunakan akaun ini”.


## Pengesahan Dua Faktor pada permulaan pertama

Skrin **Cipta kata laluan aplikasi** mempunyai suis **Dayakan Pengesahan Dua Faktor** (v1.51.0). Hidupkannya dan persediaan QR untuk aplikasi pengesah anda berjalan sejurus selepas anda menetapkan kata laluan — lihat **[Pengesahan Dua Faktor](Two-Factor-Authentication-ms)** untuk panduan penuh, termasuk kod pemulihan.
