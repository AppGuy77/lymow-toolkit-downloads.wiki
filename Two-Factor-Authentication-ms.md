🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt) · [🇨🇳 简体中文](Two-Factor-Authentication-zh) · [🇵🇱 Polski](Two-Factor-Authentication-pl) · [🇭🇷 Hrvatski](Two-Factor-Authentication-hr) · [🇸🇮 Slovenščina](Two-Factor-Authentication-sl) · [🇳🇴 Norsk bokmål](Two-Factor-Authentication-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Two-Factor-Authentication-ta)

# Pengesahan Dua Faktor

Dua faktor (2FA) ialah kunci kedua pada **skrin log masuk Toolkit sendiri**: membuka papan pemuka memerlukan kata laluan aplikasi anda **serta kod 6 digit** daripada aplikasi pengesah pada telefon anda. Seseorang yang mengetahui kata laluan anda tetap tidak boleh masuk tanpa telefon anda.

Ia **pilihan dan dimatikan secara lalai**, dan ia hanya melindungi Toolkit — **log masuk akaun Lymow anda tidak berubah.**

**Mana-mana aplikasi pengesah standard boleh digunakan:** Google Authenticator, Authy, 1Password, Bitwarden, Microsoft Authenticator, atau pengesah terbina dalam iPhone (Tetapan → Kata Laluan).

---

## Senario 1 — anda sudah menjalankan Toolkit

1. Buka **Tetapan → Keselamatan**.
2. Tekan **Dayakan Pengesahan Dua Faktor**.
3. **Imbas kod QR** dengan aplikasi pengesah anda — atau taip *kunci persediaan* ke dalam aplikasi secara manual.
4. **Masukkan kod 6 digit** yang kini ditunjukkan oleh aplikasi. Dua faktor hanya dihidupkan selepas bukti ini, jadi anda tidak akan sekali-kali mendayakannya sehingga terkunci di luar.
5. **Simpan 8 kod pemulihan anda.** Ia ditunjukkan sekali sahaja — simpan dalam pengurus kata laluan atau di tempat lain yang sama selamat.

Mulai saat itu, log masuk akan meminta: kata laluan → kod 6 digit.

## Senario 2 — pemasangan yang baharu sepenuhnya

Pada skrin **Cipta kata laluan aplikasi** anda akan melihat suis **Dayakan Pengesahan Dua Faktor**. Hidupkannya, tetapkan kata laluan anda, dan persediaan QR yang sama (langkah 3–5 di atas) berjalan di situ juga — sebelum anda melihat papan pemuka. Jika anda membiarkan suis itu mati, anda sentiasa boleh mendayakannya kemudian melalui Senario 1.

---

## Penggunaan harian

- **Ingat peranti ini selama 30 hari** — tandakannya semasa log masuk pada komputer atau telefon anda sendiri dan pelayar itu melangkau kod selama sebulan. Jangan sekali-kali menandakannya pada mesin yang dikongsi atau awam.
- **Telefon hilang?** Taip salah satu **kod pemulihan** anda dan bukannya kod 6 digit. Setiap satu hanya berfungsi sekali. Anda boleh menjana set baharu 8 kod dalam Tetapan → Keselamatan (yang membatalkan set lama).
- **Peranti yang diingati hilang atau dijual?** Tetapan → Keselamatan → **Lupakan peranti yang diingati** melog keluar setiap pelayar yang diingati sekali gus — setiap satu akan diminta kod pada log masuk seterusnya.
- **Mematikannya** memerlukan kod semasa (atau kod pemulihan), jadi ia tidak boleh dimatikan oleh seseorang yang menghampiri papan pemuka yang tidak berkunci.

## Perlu diketahui

- **Pengguna Home Assistant tidak pernah diminta kod di dalam HA** — Home Assistant sudah melog masuk anda sebelum panel dibuka. Alamat langsung (`:8787`) mengekalkan kata laluan + kodnya.
- **Terkunci di luar sepenuhnya?** Set semula **Lupa kata laluan?** yang sedia ada masih berfungsi, dan ia mengosongkan dua faktor bersama kata laluan. Seperti biasa, set semula juga melog keluar Toolkit daripada akaun Lymow anda — jadi set semula sahaja tidak pernah membenarkan sesiapa mencapai pemotong rumput.
- Kod ialah jenis standard 6 digit / 30 saat (TOTP). Kod yang salah dikira dalam sekatan cubaan paksa yang sama seperti kata laluan yang salah.
