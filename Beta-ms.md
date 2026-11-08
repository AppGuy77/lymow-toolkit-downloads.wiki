🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — ditutup

**v2 Beta telah tamat.** v2.7.0 ialah Lymow Toolkit rasmi untuk semua orang, diterbitkan di repositori rasmi:
https://github.com/AppGuy77/lymow-toolkit-downloads — dengan wikinya sendiri di
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. v2.7.0 ialah binaan terakhir pada saluran beta, yang
ditutup dua minggu selepas keluarannya; tiada apa-apa yang baharu diterbitkan di sini selepasnya.

## Apa yang perlu dilakukan

- **Windows, Linux, macOS:** tiada apa-apa. Sebaik sahaja Toolkit anda menerima kemas kini v2.7.0, ia mengikut keluaran
  rasmi dengan sendirinya. Jika anda masih menggunakan beta yang lebih lama, pasang v2.7.0 daripada
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — ia dipasang di atas beta dan mengekalkan
  log masuk, tetapan, peta dan sejarah anda.
- **Add-on Home Assistant:** add-on kekal dalam repositori tempat ia dipasang, jadi ia tidak boleh berpindah sendiri.
  Tambahkan repositori rasmi `https://github.com/AppGuy77/lymow-toolkit-downloads` dalam kedai aplikasi, pasang
  **Lymow Toolkit** daripadanya, log masuk sekali di dalamnya, kemudian hentikan dan nyahpasang add-on beta. Jalankan hanya satu
  daripada kedua-duanya pada satu masa — kedua-duanya menggunakan rangkaian hos pada port 8787. Lihat [Pasang — Home Assistant](Install-Home-Assistant-ms).
- **Docker:** halakan fail compose anda ke `ghcr.io/appguy77/lymow-toolkit:latest` (sebelum ini
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`), kemudian `docker compose pull && docker compose up -d`. Folder `./data` anda
  tidak disentuh. Lihat [Mengemas kini](Updating-ms).

Sehingga add-on atau bekas berjalan daripada repositori atau imej rasmi, Toolkit menunjukkan baris
**Pindah ke repositori rasmi** di bawah pengepalanya bersama pautan; baris itu hilang dengan sendirinya selepas itu.

## Melaporkan masalah

Pepijat: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — atau
[kumpulan Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/). Masalah keselamatan: lihat
[Melaporkan Pepijat dan Keselamatan](Reporting-Bugs-and-Security-ms).
