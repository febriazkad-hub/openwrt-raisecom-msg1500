# Konfigurasi final, pemulihan, dan speedtest lokal

[Ringkasan](../README.md) · [Perjalanan](perjalanan.md) · [Benchmark](benchmark.md)

## Keadaan yang disimpan

| Bagian | Nilai |
|---|---|
| Board | `raisecom,msg1500-x-00`, MT7621 + MT7615DN |
| Firmware / kernel / mt76 | OpenWrt 25.12.6 / 6.12.112 / `2026.03.19~39c960c3` |
| Radio 5 GHz | `phy1-ap0`, kanal 149, VHT80, WPA2-CCMP, domain US tercatat saat tes |
| Radio 2,4 GHz | `phy0-ap0`, kanal 1, HT40, target nominal sekitar 25 dBm |
| Target 5 GHz | UCI `txpower=0`, `extra_5g_backoff_db=12`, laporan driver sekitar −11 dBm |
| Patch aktif | 0001 netifd, 0999 exPA, 1002 TX DPD runtime, 1004 extra 5 GHz backoff |
| Patch ditolak | 9000/1001 disable-precal global, 1003 RX skip 5 GHz, 1005 data-only backoff |
| Inisialisasi yang dipertahankan | `wifi`, `sleep 3`, IRQ 19 → CPU1, IRQ 30 → CPU2, firewall reload di `/etc/rc.local` |

Isi `/etc/modules.d/mt7615e` pada build final:

```text
mt7615-common extra_5g_backoff_db=12
mt7615e
```

Pemeriksaan baca saja pada perangkat yang sama:

```sh
uname -r
sha256sum /lib/modules/6.12.112/mt7615-common.ko
cat /sys/module/mt7615_common/parameters/extra_5g_backoff_db
test ! -e /sys/module/mt7615_common/parameters/data_only_5g_backoff
iw dev
```

- SHA-256 modul final `ec32857cc95409637dc83f5a50e59e28a30dffffb823ea7818a6293572992fbc`
- SHA-256 Factory awal dan akhir `8581159dd61013fe76f1ec13f26ad93e435cac3141afb9b7ee9bbd284b619d80`
- Hash image sysupgrade yang dipakai saat upgrade `d0a312a53aef6e2228ea6a032ca5787d73c6a3a114c663128c4a42570c51919b`

## Build dan pemulihan

SDK OpenWrt sesuai versi dan target `ramips/mt7621` dipakai untuk menyiapkan sumber mt76, toolchain GCC 14.3.0 musl, kernel, header backport, dan simbol modul. Patch driver diterapkan menurut urutan 0999 → 1002 → 1004. Patch 0001 diterapkan pada skrip netifd secara terpisah. Perintah Kbuild SDK yang sudah memiliki argumen dan simbol build lengkap dipakai ulang dengan target `mt7615/mt7615-common.ko` menggantikan target `modules`, menggunakan `-j4`. Langkah ini bergantung pada SDK yang sudah disiapkan. Verifikasi arsitektur, vermagic, dependensi, keberadaan kandidat, dan checksum sebelum mengganti modul. Setelah reboot, periksa sysfs, kedua SSID, dan log kernel sebelum mengulang benchmark.

Arsip lokal `wifi5g-balanced-20261209.zip` memuat cadangan sysupgrade, snapshot file tuning, modul yang cocok dengan build, cadangan Factory, patch, skrip dan log build, serta bukti benchmark. Paket mengandung data akses dan tersimpan lokal. Riwayat `wifi5g-konfigurasi-terpilih.zip` dan `wifi5g-optimized-20261209.zip` memuat varian RX skip terdahulu dengan trade-off upload. Repositori ini berisi dokumentasi, patch teks, dan bukti yang telah disaring.

Saat pemulihan gunakan akses LAN yang dapat diandalkan. Untuk instalasi dengan kernel dan build yang kompatibel, cocokkan hash lalu pulihkan modul dan file autoload **sebagai pasangan**. Modul lama tanpa parameter extra membutuhkan autoload semula yang hanya berisi `mt7615e`. Sesuaikan skrip netifd dan UCI bila memulihkan seluruh setelan tuning. Backup sysupgrade tidak mengganti modul custom secara otomatis. Partisi Factory hanya dicadangkan dan dibandingkan hash-nya. Upgrade kernel memerlukan build dan verifikasi ulang terhadap metadata versi baru. Seluruh tes akhir memakai build 6.12.112.

## Speedtest LAN yang tetap berjalan

Layanan bernama `lan-speedtest` pada mdgi, dengan file aplikasi di `/home/mdgi/lan-speedtest`, Python 3 standar, dan bind ke alamat LAN mdgi. Buka [speedtest lokal](http://192.168.77.16:18888) dari jaringan rumah selama PC mdgi menyala. Hubungkan perangkat ke OpenWrt-5G untuk menguji 5 GHz. Di browser, klik **Mulai tes**. Untuk membandingkan jarak, ulangi dari perangkat dan posisi yang sama, dengan label koneksi yang sesuai, serta catat beberapa pengulangan.

Web mengukur median tujuh permintaan HTTP setelah warmup. Download dan upload masing-masing menggunakan empat aliran selama sedikitnya delapan detik. Respons unduh diproses sebagai stream 64 MiB. Upload mengirim blok 8 MiB dan hanya menghitung byte yang dikonfirmasi server. Transfer dibuang setelah dibaca. Grafik berjalan langsung dan riwayat hingga 50 hasil disimpan di browser. Ekspor JSON memuat hasil serta label koneksi manual.

```sh
systemctl is-enabled lan-speedtest
systemctl is-active lan-speedtest
journalctl -u lan-speedtest
```

Python syntax check, status systemd, bind socket, alur transfer, riwayat, ekspor, dan pembatalan tanpa menyimpan hasil parsial lulus. Alur aplikasi diperiksa dengan JavaScript dan permintaan nyata memakai pengganti DOM. Pemeriksaan visual di browser otomatis masih terbuka karena alat browser gagal inisialisasi saat diuji.
