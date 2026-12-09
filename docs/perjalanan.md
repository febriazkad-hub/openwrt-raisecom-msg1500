# Perjalanan audit dan perbaikan

[Kembali ke ringkasan](../README.md) · [Benchmark](benchmark.md) · [Operasi](operasi.md)

## 1. Audit awal dan upgrade firmware · 8 Desember 2026

Perangkat adalah RAISECOM MSG1500 X.00 dengan SoC MT7621 serta radio MT7615DN yang menggunakan driver `mt7615e`. Audit awal pukul 17.30 WIB mencatat OpenWrt 24.10.0-rc5, kernel 6.6.69, uplink belum terpasang, Wi-Fi terbuka, dan offload belum aktif. Target maksimum 5 GHz yang ditampilkan driver hanya 7 dBm. Menguji domain `ID` mengubah daftar kanal serta daya yang dilaporkan radio 2,4 GHz, tetapi batas 5 GHz tetap 7 dBm.

Image sysupgrade resmi untuk target `ramips/mt7621` dan board `raisecom,msg1500-x-00` dicocokkan dengan checksum. Upgrade bersih ke OpenWrt **25.12.6**, revisi `r33311-981c978eff`, kernel **6.12.112**, selesai sekitar 18.14 WIB. Radio perlu diaktifkan setelah upgrade bersih. Pelaporan 7 dBm masih muncul, sehingga upgrade saja belum menyelesaikan gejala. Partisi Factory 256 KiB disalin untuk pemulihan dan dicatat hash-nya. Pengelolaan router diberi autentikasi, Wi-Fi memakai WPA2-CCMP, dan zona waktu disesuaikan ke WIB. Cek subnet LAN dan WAN juga dicatat karena uplink lain yang menggunakan subnet LAN sama bisa memicu konflik routing.

## 2. Radio muncul, lalu negosiasi 802.11ac pulih

Pengaturan serialisasi kedua radio, kanal 149/VHT40, dan pemanggilan `wifi` saat boot membantu 5 GHz muncul kembali. Setelah beralih ke VHT80, radio dapat terhubung, tetapi retry TX masih tinggi. Patch **0999** memperbaiki perhitungan target daya untuk external power amplifier (exPA). Batas nominal 5 GHz berubah dari 7 menjadi 18 dBm. Radio 2,4 GHz tetap melaporkan sekitar 25 dBm. Uji lokal singkat langsung dari router masih sekitar 20–23 Mbps dalam kondisi awal setelah patch.

Pada laptop dan konfigurasi saat itu, pergantian domain radio dari ID ke US pada kanal 149/VHT80 memulihkan negosiasi VHT80 dua spatial stream hingga 866,7 Mbps. Itu adalah pengamatan pada perangkat ini. Pengujian tersebut juga berada dekat waktu perubahan enkripsi dan setelan radio. Domain yang tercatat dibahas sebagai riwayat konfigurasi, dan tidak dijadikan pengaturan umum untuk perangkat lain.

## 3. Memisahkan limit kabel, CPU, dan masalah TX

PC mdgi terhubung langsung ke WAN OpenWrt melalui port `enp3s0` dengan link 1 Gbps full duplex. Port `enp4s0` 100 Mbps menuju MikroTik berada di sisi lain bridge. Dugaan awal bahwa transfer lokal sekitar 100 Mbps mentok di port MikroTik dicabut setelah port fisik dan jalur diperiksa. Tes kabel ke router sendiri mencapai sekitar 266 Mbps. Angka tersebut membuktikan jalur melampaui 100 Mbps, dengan keterbatasan pengujian dari proses HTTP di router.

Di sekitar 2 meter, perubahan packet steering, IRQ statis, dan flow offloading membantu sebagian. Seri awal bergerak dari 54,83/80,11 Mbps menjadi sampai 95,07/111,30 Mbps untuk satu/empat aliran. Beberapa faktor berubah bersamaan, jadi peningkatan tidak diberikan ke satu pengaturan saja. IRQ statis dipertahankan setelah irqbalance memberi hasil yang lebih lambat dalam matriks ini. Daya nominal 9/12 dBm pada varian awal, LDPC nonaktif, kanal 36, 2,4 GHz dinonaktifkan sementara, long GI, dan perubahan STBC tidak menyelesaikan masalah. Menonaktifkan AQL atau NAPI threaded menyebabkan timeout pada beberapa tes. Matriks lanjut juga mencakup offload software, tanpa offload, dan pembatasan bitrate sementara.

Arah trafik memberi petunjuk kuat. Upload 5 GHz pada protokol lama mencapai sekitar 200 Mbps di laptop dan 265 Mbps di HP walaupun download jauh lebih rendah. Download lokal langsung router mengulang gejala. Counter `rc_stats` pada laptop Qualcomm QCA61x4A dan Galaxy A07 memperlihatkan VHT MCS 4–9 dengan banyak percobaan tanpa sukses pada tahap tersebut. Pada 2,4 GHz, HT40 mencapai 145,25–147,11 Mbps download dengan PER yang dilaporkan sekitar 0,7% pada seri itu. Hasil ini mengarahkan audit ke jalur TX 5 GHz dan membantu menolak dugaan bahwa masalah terbatas pada satu laptop.

**Koreksi diagnosis:** kesimpulan awal bahwa MCS tinggi mustahil dengan mt76 dan bahwa hanya driver proprietary `mt_wifi` dapat menyelesaikannya terlalu kuat. Firmware proprietary sempat dipertimbangkan dari laporan pengguna lain. Tidak ada image proprietary yang dipasang atau benchmark lokal yang diklaim untuknya. Tahap berikutnya memulihkan MCS tinggi dengan mt76 pada unit ini.

## 4. Percobaan kalibrasi dan baseline sementara · 9 Desember dini hari

Byte EEPROM `0x52=02` pada salinan data board menandakan RX calibration tersimpan aktif, sedangkan flash TX DPD tidak aktif. Patch global **9000/1001** menurunkan nilai salinan RAM ke `00`. Efeknya adalah melewati jalur precal yang sebelumnya aktif. Partisi Factory tidak ditulis. Varian global dengan TX DPD runtime dan batas nominal 0 sempat menghasilkan 173–181 Mbps download empat aliran, tetapi tes konfirmasi 2,4 GHz turun ke sekitar 20 Mbps. Varian ini ditolak.

Patch **1002** meminta kalibrasi TX DPD runtime pada 5 GHz ketika flash TX DPD tidak tersedia. Patch **1003** melewati RX-DCOC flash khusus 5 GHz dan membiarkan 2,4 GHz memakai jalur aslinya. Varian gabungan 0999/1002/1003 sempat dipilih karena MCS 4 mulai mencatat sukses dan 2,4 GHz mencapai 155–161 Mbps. Download satu aliran naik dari median 91,25 menjadi 108,73 Mbps. Empat aliran mencapai 146,94–177,48 Mbps dalam log waktu transfer. Upload POST 32 MiB 92,29–92,92 Mbps sudah memperlihatkan trade-off dibanding 109,77–111,22 Mbps saat baseline sesi.

Nilai UCI `txpower=0` ternyata dianggap kosong oleh pemeriksaan truthiness netifd. Patch **0001** mengganti pemeriksaan dengan `config.txpower != null` agar nilai nol diteruskan. Sebagian perintah `iw dev … fixed` diterima tetapi target efektif tidak berubah. `iw phy … limit` dan `iw phy … fixed 0` berhasil mengubah target pada pengujian. Baseline ini disimpan sebelum eksperimen berikutnya.

## 5. Akses pemulihan dan kualitas bukti

Pada pergantian varian, Wi-Fi sempat tidak muncul. Uplink masih merespons ping, tetapi akses pengelolaan dari sisi WAN tidak tersedia. Jalur Tailscale membantu mengakses mdgi pada beberapa kesempatan. Mdgi tidak memiliki radio Wi-Fi uji, rute ke alamat LAN router berbenturan dengan bridge Docker saat diperiksa, dan pembatasan pengelolaan sisi WAN membatasi pemulihan jarak jauh. Galaxy A07 sempat offline dan pengguna mengonfirmasi belum ada klien uji di rumah. Pengujian radio diteruskan ketika laptop kembali tersedia dan posisi dapat dikendalikan. Pada akhir eksperimen tidak ada rollback otomatis yang aktif, sesuai permintaan pengguna.

Kesalahan pengukuran lain ditemukan saat laptop memakai Wi-Fi bersama Ethernet dan Tailscale. Angka sekitar 794–844 Mbps dari transfer awal tanpa pengikatan interface ditolak sebagai bukti performa Wi-Fi. Seri berikutnya mengikat curl ke IP Wi-Fi, lalu memeriksa penambahan byte TX atau RX dari station yang sama di AP. Persyaratan yang digunakan adalah delta minimal 95% dari payload. Ini mencegah rute kabel atau VPN diam-diam menjadi sumber angka hasil.

## 6. Backoff tambahan membuka kembali MCS 7–9

Patch **1004** menambah parameter `extra_5g_backoff_db` untuk MT7615 pada 5 GHz. Ia mengurangi target SKU per rate, dengan batas maksimum 12 dB dan default 0. Sweep 0/2/4/6/9/12 dB diikuti uji ulang di posisi 5 meter. Pada varian yang masih memakai RX skip, extra 0 memberi 156,75 Mbps satu aliran untuk satu sampel. Extra 12 memberi median 401,37 Mbps pada empat sampel 128 MiB di posisi itu. Setelah reboot, tiga unduhan 512 MiB berada di 354,33–380,25 Mbps. Counter rate juga mulai mencatat keberhasilan MCS 7/8/9, dengan contoh MCS 9/NSS2 842.758 sukses dari 874.658 percobaan kumulatif saat dicatat.

Parameter pada `/etc/modules.conf` saja tidak bertahan pada boot yang diuji. Pemuatan eksplisit melalui `/etc/modules.d/mt7615e` berhasil dan sysfs menunjukkan 12 setelah reboot. Pelaporan sekitar −11 dBm adalah target nominal driver. Tidak ada pengukuran daya pancar aktual, EVM, atau spektrum untuk memastikan mekanisme RF spesifik.

## 7. Mengatasi regresi upload dan memilih varian final

Pengguna menyoroti upload sekitar 70 Mbps di 5 meter, jauh di bawah hasil dekat sebelumnya. Pada varian RX skip, upload 128 MiB di posisi 5 meter berada sekitar 67–79 Mbps. Mengulang dekat router dengan backoff 12 dan 0 memberi hasil bervariasi. Pengurangan backoff menjadi nol membantu sebagian sampel dekat, tetapi belum menyelesaikan masalah dan mengorbankan peningkatan download.

Patch **1005** menguji apakah membatasi backoff hanya pada HT/VHT, sehingga OFDM tetap pada target semula, dapat memperbaiki upload lewat frame kontrol. Uji A/B/A/B pada posisi tetap tidak menunjukkan pemulihan. Patch ditolak.

Eksperimen yang berhasil adalah **menghapus 1003**, memulihkan RX calibration asli, serta mempertahankan 0999/1002/1004 dan extra 12. Upload pulih ke 341,70–353,28 Mbps dekat router dan 333,43–337,25 Mbps di 5 meter. Download juga tetap cepat. Perbandingan tersebut mendukung kaitan regresi dengan jalur RX skip pada konfigurasi ini. Kontribusi individual setiap patch dan mekanisme fisik di tingkat RF belum diuji secara faktorial.

## 8. Kendala build dan pemeriksaan akhir

Build seluruh paket mt76 menarik backport dan kmod lain sehingga jauh lebih lama. Build langsung dari folder paket gagal karena header backport untuk mt7921. Satu rangkaian perintah tetap berjalan setelah artefak kandidat tidak tersedia dan menyebabkan reboot yang tidak perlu. Tidak ada modul baru yang terpasang pada siklus itu. Proses kemudian memeriksa exit code, keberadaan kandidat, kernel, dan hash sebelum pemasangan dan reboot.

Build akhir memakai perintah Kbuild dari SDK yang telah disiapkan, diarahkan hanya ke `mt7615/mt7615-common.ko`, dan selesai sekitar 3,7 detik. Peringatan `STAGING_DIR` tidak menghentikan build tersebut. Setelah pemasangan dan reboot, kedua SSID aktif, nilai backoff 12 tetap termuat, dan log akhir tidak menunjukkan unknown symbol, invalid module, timeout, atau crash firmware. Hash Factory cocok dengan cadangan awal. Pada penerbitan laporan, pemeriksaan baca saja kembali mencocokkan kernel, hash modul, nilai sysfs, serta status layanan speedtest.

## 9. Web speedtest untuk pengujian berulang

Server uji sementara digunakan untuk benchmark yang dikendalikan, lalu dihentikan. Atas permintaan berikutnya dibuat web speedtest LAN permanen di mdgi. Ia mengukur download, upload, dan median latensi HTTP, menggambar grafik, menyimpan riwayat pada browser, mengekspor JSON, serta dapat membatalkan tes berjalan. Layanan aktif dan dimulai otomatis saat mdgi boot. Uji fungsi melewati seluruh alur JavaScript dengan transfer nyata. Pemeriksaan visual browser otomatis belum selesai karena alat pembuka browser gagal inisialisasi. Hasil uji fungsi melalui Tailscale dicatat terpisah dari benchmark radio.
