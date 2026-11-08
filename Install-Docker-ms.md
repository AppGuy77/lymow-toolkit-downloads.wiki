🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt) · [🇨🇳 简体中文](Install-Docker-zh) · [🇵🇱 Polski](Install-Docker-pl) · [🇭🇷 Hrvatski](Install-Docker-hr) · [🇸🇮 Slovenščina](Install-Docker-sl) · [🇳🇴 Norsk bokmål](Install-Docker-nb) · **🇲🇾 Bahasa Melayu** · [🇮🇳 தமிழ்](Install-Docker-ta)

# Pasang dengan Docker

Menjalankan Toolkit dalam bekas (container) pada Linux, NAS (Synology/QNAP), Raspberry Pi, macOS atau
Windows. Imej dibina **secara asli untuk CPU anda** — Intel/AMD (amd64), ARM / Raspberry Pi /
NVIDIA Jetson (arm64, armv7) dan Apple Silicon.

Menggunakan Home Assistant OS? Gunakan **[aplikasi (add-on) Home Assistant](Install-Home-Assistant-ms)** sebagai ganti.

Tiada komputer yang sentiasa hidup? **[Jalankan Toolkit dalam talian (Northflank)](Install-Northflank-ms)** — percuma, dengan templat sedia guna.

## Satu perkara yang mesti betul: fail compose yang mana

Terdapat **dua** fail compose, dan memilih yang salah ialah masalah Docker yang paling
biasa.

| Sistem anda | Arahan |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Sebabnya:** `docker-compose.yml` lalai menggunakan `network_mode: host`, iaitu persediaan yang
boleh diharap pada Linux/NAS/Pi — rangkaian bridge Docker di sana selalunya tidak memajukan port yang diterbitkan ke
seluruh LAN anda, lalu menghasilkan gejala klasik “berfungsi pada `localhost`, ditolak dari telefon saya”.
Pada Docker Desktop (Mac/Windows) mod host hanya untuk localhost, jadi sistem itu menggunakan
`docker-compose.desktop.yml`, yang menerbitkan papan pemuka pada port bebas pertama antara 8787-8789 dan gambar kamera
WiFi untuk PC lain dalam rangkaian anda pada 18788-18799, UDP + TCP *(v2.9)*.

Petua untuk mengelak menaip `-f` setiap kali:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Pasang Docker

- **Linux:** Docker Engine + pemalam Compose — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (bahagian belakang WSL 2) — https://docs.docker.com/desktop/install/windows-install/

> **Kebenaran Linux:** jika pengguna anda bukan root dan tiada dalam kumpulan `docker`, letakkan
> `sudo` di hadapan setiap arahan `docker`. Untuk mengelaknya: `sudo usermod -aG docker $USER`, kemudian log keluar
> dan log masuk semula.

## 2. Muat turun dan nyahpek

Daripada **[keluaran terkini](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**,
muat turun **`lymow-docker-vX.Y.Z.tar.gz`**, nyahpeknya, dan `cd` ke dalam folder itu.

## 3. Mulakannya

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

Larian pertama membina imej, yang mengambil masa beberapa minit (lebih lama pada Pi). Selepas itu ia
bermula serta-merta.

## 4. Bukanya

**http://localhost:8787** pada hos, atau **http://\<IP-hos\>:8787** dari telefon atau komputer lain
dalam rangkaian yang sama. Kemudian ikuti **[Permulaan Pertama dan Log Masuk](First-Run-and-Sign-In-ms)**.

**Log masuk dengan Google** berfungsi di sini tanpa persediaan tambahan: bekas itu disertakan dengan Chromium, jadi
pelayar log masuk terbuka terus di dalam papan pemuka dan selesai dengan sendirinya — tiada salin/tampal.

## Data anda

Semua yang penting bagi anda — log masuk, sandaran peta, tetapan, sejarah — terletak dalam folder **`./data`**
di sebelah `docker-compose.yml` (dilekapkan ke dalam bekas di `/app/data`). Ia kekal selepas
`docker compose down`, `up`, dan pembinaan semula imej.

## Arahan harian

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Tambah `-f docker-compose.desktop.yml` pada setiap arahan di Mac/Windows.)

## Bekas sudah berjalan tetapi halaman tidak dimuatkan

Semak perkara ini mengikut urutan. `0B / 0B` di bawah NET I/O dalam `docker stats` adalah normal dan
**tidak** bermakna ia mati.

1. **Bolehkah hos mencapainya?**
   ```bash
   curl -v http://localhost:8787
   ```
   Berfungsi secara setempat tetapi tidak dari peranti lain → tembok api atau IP salah (langkah 3–4).
   Gagal secara setempat juga → langkah 2.
2. **Adakah ia bermula dengan bersih, dan pada alamat apa ia terikat?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Tembok api** —
   - Linux: `sudo ufw status verbose`; jika 8787 tidak dibenarkan,
     `sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload`
     (papan pemuka: 8787, atau port bebas seterusnya; 18788-18799, UDP + TCP, membawa gambar kamera WiFi ke pelayar pada
     PC lain dalam rangkaian anda)
   - Windows: benarkan TCP masuk 8787-8789 dan 8792-8799 serta UDP + TCP 18788-18799 (terima gesaan Docker, atau dalam
     PowerShell dengan hak pentadbir (elevated):
     `New-NetFirewallRule -DisplayName "Lymow Toolkit" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787-8789,8792-8799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 18788-18799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 18788-18799`)
   - macOS: luluskan gesaan, atau Seting Sistem → Rangkaian → Tembok Api.
4. **IP yang betul?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows), atau Seting Sistem →
   Wi-Fi → Butiran (macOS). Kemudian layari `http://<that-IP>:8787`.
5. **Port sudah digunakan?** *(v2.9)* Pada Docker Desktop fail compose menerbitkan 8787-8789, dan Docker mengambil
   port bebas yang pertama; Toolkit menunjukkan pautan yang dicapai oleh pelayar anda. Untuk menggunakan port lain, tukar
   nombor di sebelah kiri, cth. `- "8888:8787"`, kemudian gunakan `http://localhost:8888`.

## Kemas kini automatik

Toolkit menunjukkan ⚠️ apabila versi baharu dikeluarkan, tetapi bekas tidak boleh menggantikan dirinya sendiri — itu
memerlukan soket Docker, yang bermaksud akses root pada hos. Kemas kininya dengan:

```bash
docker compose pull
docker compose up -d
docker image prune -f      # removes the old versions' images nothing uses any more
```

Fail compose mengehadkan log bekas kepada 3 × 10 MB *(v2.8.3)*, jadi ia tidak pernah membesar tanpa had.

Untuk menjadikannya berlaku secara automatik, jalankan [Watchtower](https://containrrr.dev/watchtower/) bersamanya:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Folder `./data` anda — log masuk, tetapan, sandaran peta — tidak disentuh oleh semua ini.

## Nyahpasang / mula semula dari kosong

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
Folder `./data` anda tidak disentuh oleh langkah itu.

Untuk turut memadam log masuk, peta dan tetapan yang disimpan — **tidak boleh dibuat asal**, dan `docker compose
down` sengaja *tidak* melakukannya:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
Dan untuk turut mengosongkan lapisan binaan yang dicache: `docker builder prune`.

## Gedung aplikasi NAS: Unraid, UGREEN, Synology, QNAP

Sejak **v1.45.0** imej juga diterbitkan ke Docker Hub, jadi ia muncul apabila anda **mencari**
dan bukannya perlu menampal laluan registri.

- **Unraid** — tab **Apps**, cari **lymow**, kemudian Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — dalam aplikasi Docker, cari **lymow** dalam registri, atau tarik
  `appguy77/lymow-toolkit` mengikut nama.
- **Docker Desktop / baris arahan**:

```bash
docker pull appguy77/lymow-toolkit
```

Tetapkan (pin) versi tertentu jika anda mahu: `appguy77/lymow-toolkit:1.45.1`.

**Tetapkan mod rangkaian kepada `host`** pada mana-mana daripada ini, sama seperti fail compose lalai — bridge NAS
sangat kerap tidak memajukan port yang diterbitkan ke seluruh LAN anda, dan Toolkit kemudian
kelihatan “sudah bermula tetapi tidak dapat dicapai”. Lihat nota di bahagian atas halaman ini.

`ghcr.io/appguy77/lymow-toolkit` masih berfungsi dan itulah yang digunakan oleh fail compose dan add-on Home Assistant
— kedua-dua registri membawa imej yang sama, dengan digest yang sama. Docker Hub wujud semata-mata
kerana antara muka NAS hanya boleh mencari di sana.

## Lanjutan: satu imej untuk semua CPU

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
Kebanyakan orang tidak memerlukan ini — `docker compose up -d` biasa sudah membina untuk CPU anda.
