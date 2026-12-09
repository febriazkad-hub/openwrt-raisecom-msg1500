# Audit dan pemulihan Wi-Fi 5 GHz pada RAISECOM MSG1500 X.00

**8–9 Desember 2026 · WIB · `openwrt-raisecom-msg1500`**

Prarilis komunitas tersedia untuk RAISECOM MSG1500 X.00. Image RC1 lolos pemeriksaan `sysupgrade -T`; pengujian boot dari instalasi bersih masih terbuka. [Rilis publik, checksum, dan panduan pemasangan](https://github.com/febriazkad-hub/openwrt-msg1500-x00/releases/tag/v25.12.6-rc1).

Keluhan awal adalah download 5 GHz yang lambat walaupun perangkat menunjukkan link 802.11ac hingga 866,7 Mbps. Setelah beberapa eksperimen, pilihan akhir memadukan backoff target TX khusus 5 GHz dengan **kalibrasi RX asli**. Pada posisi tetap 5 meter, tiga unduhan lokal satu aliran mencapai **405,63–561,02 Mbps** dan tiga unggahan mencapai **333,43–337,25 Mbps**. Konfigurasi aktif lolos reboot, kedua radio berfungsi, dan partisi Factory memiliki hash yang sama dengan cadangan awal.

| Posisi laptop | Download, 1 aliran | Download, 4 aliran | Upload |
|---|---:|---:|---:|
| Kurang dari 2 m | 497,14–583,39 Mbps | 482,36–538,47 Mbps | 341,70–353,28 Mbps |
| 5 m tetap | 405,63–561,02 Mbps | 375,91–387,09 Mbps | 333,43–337,25 Mbps |

Angka tersebut mengukur throughput aplikasi antara laptop dan PC server di rumah. Pada 5 meter, median satu aliran **455,44 Mbps**, empat aliran **386,12 Mbps**, dan upload **334,24 Mbps**. Ukuran unduhan satu aliran berbeda antara dua jarak: 128 MiB di dekat router dan 512 MiB di 5 meter.

- [Perjalanan audit, semua keputusan penting, dan koreksi diagnosis](docs/perjalanan.md)
- [Benchmark, metode, dan bukti pengujian](docs/benchmark.md)
- [Konfigurasi final, build, pemulihan, dan web speedtest](docs/operasi.md)
- [Patch aktif](patches/aktif/) dan [patch yang diuji lalu ditolak](patches/ditolak/)
- [Data per pengulangan dan bukti counter radio](bukti/)

Pilihan awal tanpa backoff dan pilihan berikutnya dengan RX skip dipertahankan sebagai riwayat. Keduanya digantikan oleh konfigurasi final. Pemeriksaan mendukung stabilitas selama sesi dan setelah reboot. Performa harian, banyak klien, dan jangkauan seluruh rumah belum diukur secara sistematis.
