# Benchmark dan mutu bukti

[Ringkasan](../README.md) · [Perjalanan](perjalanan.md) · [Operasi](operasi.md)

## Metode

Untuk seri terverifikasi, jalur unduh adalah server kabel mdgi → WAN OpenWrt dengan link 1 Gbps full duplex → radio AP → laptop. Upload berjalan sebaliknya. PC mdgi menyediakan HTTP dengan payload dari RAM. Laptop memakai curl yang diikat ke alamat interface Wi-Fi. AP merekam byte station sebelum dan sesudah setiap seri. Diterima bila delta TX untuk download atau RX untuk upload mencapai sedikitnya 95% dari payload. Delta radio dapat melebihi payload HTTP karena overhead dan trafik lain. Metrik yang ditampilkan adalah bit payload per detik. Satu MiB adalah 1.048.576 byte dan satu Mbps adalah 1.000.000 bit/detik. Bagi Mbps dengan delapan untuk estimasi MB/detik.

Download memakai satu permintaan 128 atau 512 MiB, atau empat permintaan 32 MiB paralel yang dihitung agregat. Upload akhir memakai POST 128 MiB dengan header `Expect` dikosongkan untuk mengurangi pengaruh jeda 100-continue. Sampel upload lama memakai ukuran, protokol, atau jumlah aliran berbeda dan dipisahkan di bawah. Link PHY 866,7 Mbps adalah laju radio yang dilaporkan. Throughput aplikasi diukur terpisah.

[Data per ulangan](../bukti/benchmark-per-ulangan.csv), [bukti counter radio](../bukti/verifikasi-radio.json), dan [log empat aliran tahap dini hari](../bukti/awal-empat-aliran.txt).

## Benchmark awal dan diagnosis

Hasil pada tabel ini bersifat historis. Beberapa berasal dari metode yang berbeda dan mendahului prosedur counter radio yang ketat.

| Kondisi atau metode | Satu aliran (Mbps) | Empat aliran (Mbps) | Catatan |
|---|---:|---:|---|
| HTTP 50 MiB, sekitar 2 m, baseline awal | 54,83 | 80,11 | Retry sekitar 93,8% dalam catatan tahap itu |
| A: 9 dBm, SCS nonaktif | 57,71 | 69,61 | Percobaan steering/IRQ berbeda |
| B1: 9 dBm, LDPC dan SCS nonaktif | 47,33 | 61,44 | TX failed tercatat naik |
| B2: 12 dBm, LDPC dan SCS aktif | 81,09 | 65,21 | Empat aliran turun |
| B3: 18 dBm, LDPC nonaktif | 77,99 | 83,24 | LDPC aktif lebih baik di matriks ini |
| B4: 18 dBm, LDPC aktif, SCS nonaktif | 88,48 | 107,72 | PER terlapor 34,5% |
| B5: 18 dBm, LDPC dan SCS aktif | 95,07 | 111,30 | Retry terlapor 72% |
| A akhir: steering + IRQ statis + flowtable | 93,15 | 100,62 | Retry terlapor 68,7% |
| B akhir: irqbalance | 58,17 | 81,09 | IRQ statis dipertahankan |
| Kanal 36, VHT80, 18 dBm | 91,23 | 72,58 | MCS 4/NSS2: 0 dari 1.712 |
| Kanal 36, radio 2,4 GHz dimatikan sementara | 69,63 | 75,82 | MCS 4/NSS2: 0 dari 1.998 |
| Kanal 149, VHT80, long GI | 42,64 | 49,48 | Tidak dipilih |
| Upload lama 5 GHz laptop | 131,96 | 200,11 | Seri dekat, metode lama |
| Download 2,4 GHz HT20 | 44,20 | 96,71 | Upload 76,76 / 76,80 Mbps |
| Download 2,4 GHz HT40 | 145,25 | 147,11 | Upload 90,75 / 88,27 Mbps |
| HTTP 32 MiB dari RAM router | 71,70 dan 98,93 | — | Pemeriksaan terpisah untuk isolasi WAN |

Pada awal sesi precal, satu aliran 72,56/92,96/91,25 Mbps. Varian e0aa setelah reboot memberi 82,60/126,42/108,73 Mbps satu aliran, 146,94/174,88/177,48 Mbps empat aliran, dan 92,29/92,92 Mbps upload POST 32 MiB. Log durasi empat aliran mendukung angka tersebut. Ekspor JSON lama pada label `selected-fourstream` memuat angka 0,001168–0,001416 yang tidak cocok dengan pengukuran 4 × 32 MiB dan log waktu. Kolom itu dikeluarkan dari dataset. Sampel tanpa binding sekitar 794–844 Mbps juga dikeluarkan.

## Sweep backoff pada varian RX skip

| Kondisi | Download satu aliran (Mbps) | Download empat aliran (Mbps) |
|---|---:|---:|
| 5 m, extra 0, satu sampel per mode, 128 MiB | 156,75 | 134,60 |
| 5 m, extra 12, 128 MiB | 441,84 / 426,10 / 350,55 / 376,63 | 343,34 / 378,69 / 205,12 / 306,05 |
| 5 m, extra 12, setelah reboot, 512 MiB satu aliran | 379,37 / 380,25 / 354,33 | 357,81 / 351,94 / 369,68 |
| Dekat, extra 12, pengulangan 128 MiB | 327,04 / 573,01 / 558,15 | 509,45 / 517,16 / 471,09 |

Upload terkait pada 5 m: kontrol extra 0 **73,22 / 70,27**; extra 12 setelah reboot **72,04 / 78,55**; ulang extra 12 **67,96 / 67,46** Mbps. Di dekat router dengan RX skip: extra 12 **122,09 / 124,80 / 190,14**; extra 0 **225,05 / 217,63**; kembali extra 12 **124,55 / 184,46 / 213,57** Mbps.

Uji 1005 A/B/A/B untuk upload 128 MiB, pada fase dekat dan posisi tetap:

| Perlakuan | Upload (Mbps) |
|---|---:|
| A · backoff 12 pada seluruh rate | 85,15 / 81,35 |
| B · backoff 12 untuk HT/VHT | 73,32 / 67,69 |
| A ulang | 68,93 / 65,10 |
| B ulang | 66,64 / 65,92 |

Perubahan mode frame pada 1005 tidak memberi pemulihan. Hasil lantas diuji ulang setelah RX calibration asli dipulihkan.

## Konfigurasi final setelah reboot

| Posisi / seri | Hasil per pengulangan (Mbps) | Median (Mbps) |
|---|---:|---:|
| <2 m · download 1 × 128 MiB | 497,14 / 583,39 | 540,27 |
| <2 m · download 4 × 32 MiB | 482,36 / 538,47 | 510,42 |
| <2 m · upload 128 MiB | 353,28 / 341,70 / 342,88 | 342,88 |
| 5 m · download 1 × 512 MiB | 561,02 / 455,44 / 405,63 | 455,44 |
| 5 m · download 4 × 32 MiB | 375,91 / 386,12 / 387,09 | 386,12 |
| 5 m · upload 128 MiB | 333,43 / 337,25 / 334,24 | 334,24 |
| 2,4 GHz · uji fungsi pada posisi akhir | 121,43 satu aliran / 128,17 empat aliran | — |

Pada 5 m, payload unduhan total 2.013.265.920 byte dengan delta TX AP 2.118.569.348 byte. Tiga upload total 402.653.184 byte dengan delta RX 417.627.913 byte. TX/RX PHY tercatat sekitar 866,7 Mbps dan level sinyal station sekitar −57 dBm. Perbandingan operasi sebelum/sesudah RX asli di 5 m memberi median download 512 MiB **379,37 → 455,44 Mbps**. Dua upload 128 MiB pasca-reboot lama menghasilkan **72,04 dan 78,55 Mbps**, sementara median tiga sampel final **334,24 Mbps**. Kondisi RF dapat berubah di antara sesi. Pemeriksaan satu kali 2,4 GHz memastikan radio berfungsi, dengan posisi dan jumlah ulangan yang tidak cukup untuk mengestimasi regresi terkontrol.

## Hasil web speedtest dan batasnya

Tes fungsi web menghasilkan 361,57 Mbps download, 54,61 Mbps upload, dan median HTTP 11,11 ms pada rute Tailscale saat pengujian web. Dataset benchmark Wi-Fi tidak memasukkan angka tersebut. Permintaan API terpisah dengan source-bound Wi-Fi mencapai mdgi melalui NAT router. Hal itu mengonfirmasi keterjangkauan web dari jalur tersebut. Untuk pengujian browser, pilih label jaringan yang benar dan putuskan Ethernet serta VPN/Tailscale bila ingin mengukur Wi-Fi. Browser menyimpan `interfaceVerified: false` pada ekspor karena ia tidak membaca counter AP.
