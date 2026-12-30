# SOP deployment dan aktivasi pelanggan: member area gabungan DIBGI

Dec 30, 2026 · @Masud claude aktif

## Ringkasan

Pelanggan mendaftar sekali dan masuk ke satu member area. Semua aplikasi terlihat di sana, tetapi yang terbuka hanya aplikasi yang sedang dicoba atau sudah lunas.

1. **Bagian A, deployment:** dari VPS kosong sampai halaman jual terbuka dengan HTTPS.
2. **Bagian B, uji pendaftaran:** Anda mendaftar sebagai pelanggan pertama dan menguji kunci aplikasinya.
3. **Bagian C, trial:** calon pelanggan memilih satu aplikasi, memasukkan datanya sendiri, dan mencoba 14 hari kalender.
4. **Bagian D, pembelian:** calon pelanggan memilih aplikasi, membayar, lalu aplikasi itu terbuka.

| Aplikasi | File ZIP | Folder di server | Nama layanan | Port | Paket ZIP |
| --- | --- | --- | --- | --- | --- |
| Aplikasi Gabungan | DIBGI-Gabungan.zip | /opt/DIBGI-Gabungan | gabungan | 3010 | Perlu dibuat |
| Siap Sekolah | DIBGI-Siap-Sekolah.zip | /opt/DIBGI-Siap-Sekolah | sekolah | 3011 | Perlu dibuat |
| Mitra Izumi | DIBGI-Mitra-Izumi.zip | /opt/DIBGI-Mitra-Izumi | izumi | 3012 | Perlu dibuat |
| DIBGI AI Creator | DIBGI-AI-Creator.zip | /opt/DIBGI-AI-Creator | aic | 3000 | Sudah ada |
| Kasir | DIBGI-Kasir.zip | /opt/DIBGI-Kasir | kasir | 3013 | Perlu dibuat |
| CRM | DIBGI-CRM.zip | /opt/DIBGI-CRM | crm | 3014 | Perlu dibuat |
| Bundling AI Creator, Kasir, CRM | DIBGI-Bundling-AI-Kasir-CRM.zip | /opt/DIBGI-Bundling-AI-Kasir-CRM | bundling | 3015 | Perlu dibuat |
| Ads Studio | DIBGI-Ads-Studio.zip | /opt/DIBGI-Ads-Studio | ads | 3016 | Perlu dibuat |

**Pasang Aplikasi Gabungan saja bila tujuannya satu member area.** Tujuh ZIP lain hanya diperlukan bila aplikasinya dijual di alamat sendiri. Akun di aplikasi satuan tidak otomatis pindah ke Aplikasi Gabungan, karena databasenya terpisah.

Contoh di dokumen ini memakai Aplikasi Gabungan dengan alamat `app.domain-anda.com`. Untuk aplikasi satuan, ganti nama ZIP, folder, dan layanannya sesuai tabel.

### Syarat ZIP yang perlu dibuat

Perintah di Bagian A baru bisa dijalankan bila ZIP memenuhi daftar ini. Nama folder, layanan, dan port mengikuti tabel di atas supaya tidak bertabrakan.

- [ ] `pasang.sh`: memasang program, aplikasi, dan HTTPS dengan satu perintah.
- [ ] `periksa.sh`: memeriksa kesiapan tanpa mengubah apa pun.
- [ ] `server.js`: menjalankan pendaftaran, trial, pembayaran, dan kunci aplikasi.
- [ ] `.env.contoh`: contoh pengaturan tanpa kunci asli.
- [ ] `PANDUAN.html`: SOP ini dengan nama aplikasi yang benar.

## Satu member area, beberapa aplikasi

Pilihan yang dibayar menentukan aplikasi yang terbuka. Pelanggan boleh membeli satu, beberapa, bundling, atau semuanya.

| Pilihan yang dibayar | Siap Sekolah | Mitra Izumi | AI Creator | Kasir | CRM | Ads Studio |
| --- | --- | --- | --- | --- | --- | --- |
| Siap Sekolah | Terbuka | Terkunci | Terkunci | Terkunci | Terkunci | Terkunci |
| Mitra Izumi | Terkunci | Terbuka | Terkunci | Terkunci | Terkunci | Terkunci |
| AI Creator | Terkunci | Terkunci | Terbuka | Terkunci | Terkunci | Terkunci |
| Kasir | Terkunci | Terkunci | Terkunci | Terbuka | Terkunci | Terkunci |
| CRM | Terkunci | Terkunci | Terkunci | Terkunci | Terbuka | Terkunci |
| Ads Studio | Terkunci | Terkunci | Terkunci | Terkunci | Terkunci | Terbuka |
| Bundling AI Creator, Kasir, CRM | Terkunci | Terkunci | Terbuka | Terbuka | Terbuka | Terkunci |
| Semua aplikasi | Terbuka | Terbuka | Terbuka | Terbuka | Terbuka | Terbuka |

Aturan untuk pembuat aplikasi:

1. **Setiap aplikasi punya tanggal akhir sendiri.** Bila masa Kasir habis, hanya Kasir yang terkunci. CRM yang masih aktif tetap terbuka.
2. **Server yang memeriksa kunci, bukan tampilan.** Alamat aplikasi yang terkunci harus ditolak walau diketik langsung di browser.
3. **Server yang menghitung harga.** Browser hanya mengirim pilihan aplikasi, bukan nominalnya.
4. **Pembelian baru menambah, tidak menghapus.** Pemilik Kasir yang membeli bundling mendapat perpanjangan Kasir, ditambah AI Creator dan CRM.
5. **Terkunci bukan berarti terhapus.** Data lama tetap tersimpan dan muncul lagi setelah diperpanjang.
6. **Aplikasi terkunci tetap terlihat.** Kartunya menampilkan gembok, manfaat singkat, harga, dan tombol **Buka kunci**.

## Istilah deployment

Deployment adalah memindahkan aplikasi dari komputer pembuatnya ke server, supaya bisa dibuka siapa saja lewat internet.

| Istilah | Artinya | Kenapa diperlukan |
| --- | --- | --- |
| Member area | Halaman setelah pelanggan masuk, berisi semua aplikasi | Pelanggan cukup punya satu akun dan satu password |
| Hak akses | Catatan aplikasi mana yang boleh dibuka sebuah akun, dan sampai kapan | Menentukan kartu yang terbuka dan yang bergembok |
| Kode paket | Nama singkat pilihan yang dibeli, misalnya `kasir` atau `bundling` | Server tahu aplikasi mana yang dibuka setelah lunas |
| VPS | Komputer sewaan yang menyala 24 jam di pusat data | Tempat aplikasi berjalan dan data pelanggan disimpan |
| Ubuntu | Sistem operasi VPS, seperti Windows di laptop | Skrip pemasangan ditulis untuk Ubuntu 24.04 |
| Alamat IP | Nomor alamat VPS, misalnya 203.0.113.10 | Dipakai untuk masuk ke VPS dan mengisi A record |
| Domain dan subdomain | Nama alamat yang mudah diingat, misalnya app.domain-anda.com | Aplikasi Gabungan cukup memakai satu subdomain |
| DNS dan A record | Buku alamat internet. A record memasangkan nama dengan IP | Tanpa ini, nama domain tidak sampai ke VPS |
| Propagasi | Waktu tunggu sampai perubahan DNS dikenal di mana-mana | HTTPS baru bisa dipasang setelah ini selesai |
| SSH | Cara masuk ke VPS dari jauh lewat layar perintah | Di sinilah perintah pemasangan diketik |
| Root | Akun dengan hak penuh di VPS | Dibutuhkan untuk memasang program. Jaga kata sandinya |
| Skrip | Kumpulan perintah yang dijalankan berurutan | `pasang.sh` menggantikan puluhan perintah manual |
| Node.js | Mesin yang menjalankan kode aplikasi | Aplikasi ditulis untuk Node.js |
| SQLite | Database dalam satu file | Menyimpan akun, catatan, hak akses, dan status bayar |
| File .env | Berkas pengaturan rahasia: password admin dan kunci Midtrans | Dipisah dari kode supaya rahasia tidak ikut tersebar |
| Port | Nomor pintu di dalam server | Membedakan aplikasi yang berjalan di VPS yang sama |
| Nginx | Penerima tamu yang meneruskan pengunjung ke aplikasi yang tepat | Satu VPS bisa melayani beberapa subdomain |
| HTTPS dan sertifikat | Sambungan terenkripsi, ditandai alamat berawalan https | Melindungi password pelanggan |
| Layanan (service) | Program yang diawasi sistem dan menyala sendiri | Aplikasi hidup lagi setelah VPS dinyalakan ulang |
| Firewall | Penyaring lalu lintas ke server | Hanya pintu 22, 80, dan 443 yang dibuka |
| Log | Catatan kejadian aplikasi | Tempat pertama mencari penyebab masalah |
| Payment gateway | Perantara pembayaran, di sini Midtrans | Menerima QRIS, transfer, dan e-wallet, lalu memberi tahu aplikasi |
| Sandbox dan Production | Mode latihan dan mode sungguhan di Midtrans | Alur dicoba dulu tanpa uang nyata |
| Server Key | Kunci untuk membuat tagihan | Hanya disimpan di server |
| Signature Secret Key | Kunci untuk memastikan kabar pembayaran benar dari Midtrans | Mencegah orang memalsukan status lunas |
| Webhook atau notifikasi | Pesan otomatis dari Midtrans ke aplikasi saat uang masuk | Inilah yang membuka kunci aplikasi tanpa Anda |
| Cadangan (backup) | Salinan data | Data bisa dipulihkan bila VPS rusak |

## Tools yang dipakai

Anda hanya membuka tools di tabel pertama. Yang di tabel kedua dipasang otomatis oleh `pasang.sh`.

| Tools | Dipakai untuk | Tautan |
| --- | --- | --- |
| VPS Hostinger, atau penyedia lain dengan Ubuntu 24.04 | Menyewa server. Paket KVM 1 (1 vCPU, 4 GB RAM) cukup untuk mulai | [Paket VPS](https://www.hostinger.com/id/vps-hosting) |
| Pengatur DNS di tempat Anda membeli domain | Membuat A record untuk subdomain | [Cara menambah A record](https://hostinger.com/id/support/4468886-bagaimana-cara-menambah-dan-menghapus-a-record-di-hostinger-hpanel) |
| DNS Checker | Memeriksa apakah subdomain sudah mengarah ke VPS | [dnschecker.org](https://dnschecker.org/) |
| Terminal, PowerShell, atau Web console Hostinger | Masuk ke VPS dan mengetik perintah | [Cara masuk ke VPS](https://docs.hostinger.com/vps/connect) |
| WinSCP | Mengunggah ZIP ke VPS dengan cara seret dan lepas | [Panduan WinSCP](https://winscp.net/eng/docs/getting_started) |
| Midtrans | Menerima pembayaran online | [Daftar Midtrans](https://midtrans.com/id/passport) |
| WhatsApp | Mengirim pengingat trial dan info pembayaran | Nomor usaha Anda |

| Dipasang otomatis | Tugasnya | Tautan |
| --- | --- | --- |
| Node.js 24 | Menjalankan aplikasi | [nodejs.org](https://nodejs.org/id/about) |
| Nginx dan Certbot | Meneruskan pengunjung dan memasang HTTPS | [Certbot](https://certbot.eff.org/instructions?ws=nginx&os=snap) |
| Let’s Encrypt | Menerbitkan sertifikat HTTPS gratis | [Let’s Encrypt](https://letsencrypt.org/id/getting-started/) |
| systemd, ufw, dan cron | Menjaga aplikasi tetap menyala, membuka port, dan membuat cadangan harian | Bawaan Ubuntu |

Pada 30 Desember 2026, KVM 1 di Hostinger tertulis Rp116.900 per bulan bila dibayar 24 bulan di muka, lalu Rp193.900 per bulan saat diperpanjang. Harga bisa berubah.

## Bagian A: deployment dari VPS kosong sampai aplikasi menyala

Kerjakan di laptop, karena ada file yang harus diunggah. Setiap tahap punya tanda berhasil. Jangan lanjut sebelum tandanya terlihat.

### A1. Siapkan VPS

**Tujuan:** punya komputer yang menyala 24 jam untuk menjalankan aplikasi.

1. Sewa VPS di [Hostinger](https://www.hostinger.com/id/vps-hosting) atau penyedia lain.
2. Pilih sistem operasi **Ubuntu 24.04** tanpa panel tambahan.
3. Buat kata sandi root yang panjang, lalu simpan di pengelola kata sandi.
4. Catat alamat IP VPS.

**Tanda berhasil:** status VPS tertulis berjalan dan IP-nya sudah Anda catat.

### A2. Arahkan subdomain ke VPS

**Tujuan:** nama alamat yang diketik pelanggan sampai ke VPS Anda.

1. Buka pengatur DNS domain Anda. Panduannya ada di [cara menambah A record](https://hostinger.com/id/support/4468886-bagaimana-cara-menambah-dan-menghapus-a-record-di-hostinger-hpanel).
2. Tambahkan record tipe **A**, nama `app`, isi alamat IP VPS.
3. Buka [dnschecker.org](https://dnschecker.org/), ketik `app.domain-anda.com`, lalu pilih A.

Satu subdomain ini cukup untuk semua aplikasi di member area. Aplikasi satuan memakai subdomain sendiri, misalnya `kasir` atau `crm`.

**Tanda berhasil:** sebagian besar lokasi menampilkan IP VPS Anda. Biasanya hitungan menit, paling lama sekitar 24 sampai 48 jam.

### A3. Buka pintu yang diperlukan

**Tujuan:** pengunjung bisa masuk, sedangkan pintu lain tetap tertutup.

Bila Anda mengaktifkan [firewall di hPanel Hostinger](https://docs.hostinger.com/vps/firewall), izinkan tiga aturan ini sebelum mengaktifkannya:

- SSH, port 22, untuk Anda masuk. Tanpa aturan ini Anda terkunci di luar.
- HTTP, port 80, untuk pemasangan HTTPS.
- HTTPS, port 443, untuk pengunjung.

**Tanda berhasil:** ketiga aturan tercantum, atau firewall hPanel memang tidak dipakai.

### A4. Unggah file ZIP

**Tujuan:** memindahkan aplikasi dari laptop ke VPS.

Cara mudah: buka [WinSCP](https://winscp.net/eng/docs/getting_started), pilih SFTP, isi IP VPS, nama pengguna `root`, dan kata sandinya. Seret `DIBGI-Gabungan.zip` ke folder `/root`.

Cara lewat PowerShell atau Terminal, dari folder tempat ZIP berada:

```bash
scp DIBGI-Gabungan.zip root@IP-VPS:/root/
```

**Tanda berhasil:** `DIBGI-Gabungan.zip` terlihat di folder `/root`.

### A5. Masuk ke VPS

**Tujuan:** bisa mengetik perintah pemasangan. Panduannya ada di [cara masuk ke VPS](https://docs.hostinger.com/vps/connect).

```bash
ssh root@IP-VPS
```

Ketik `yes` saat pertama kali ditanya, lalu isi kata sandi root. Hurufnya memang tidak terlihat saat diketik. Alternatifnya, tekan **Web console** di halaman VPS Hostinger.

**Tanda berhasil:** muncul baris yang diawali `root@`.

### A6. Pasang aplikasi

**Tujuan:** memasang semua program, aplikasi, dan HTTPS sekaligus. Ganti domain dan email dengan milik Anda.

```bash
cd /root
apt-get update && apt-get install -y unzip
unzip -o DIBGI-Gabungan.zip
bash DIBGI-Gabungan/pasang.sh app.domain-anda.com email-anda@contoh.com
```

Skrip berjalan dalam 6 langkah dan menampilkan nomornya:

| Langkah | Yang dikerjakan | Gunanya |
| --- | --- | --- |
| 1/6 | Memasang Nginx, Certbot, firewall, dan cron | Perlengkapan dasar server |
| 2/6 | Memeriksa atau memasang Node.js | Mesin untuk menjalankan aplikasi |
| 3/6 | Menyalin aplikasi ke `/opt/DIBGI-Gabungan` dan membuat password admin | Aplikasi berjalan dengan akun terbatas, bukan root |
| 4/6 | Menyalakan aplikasi dan jadwal cadangan | Aplikasi hidup sendiri setelah VPS dinyalakan ulang |
| 5/6 | Menghubungkan subdomain ke aplikasi | Pengunjung sampai ke aplikasi yang tepat |
| 6/6 | Memasang HTTPS | Data pelanggan terenkripsi |

**Tanda berhasil:** muncul baris `Selesai: https://app.domain-anda.com`.

### A7. Ambil password admin

**Tujuan:** bisa membuka panel Anda sendiri.

```bash
grep ADMIN_SANDI /opt/DIBGI-Gabungan/.env
```

Buka `https://app.domain-anda.com/admin`, lalu masuk dengan password itu. Jangan mengirimnya lewat chat.

**Tanda berhasil:** panel admin terbuka dan daftar pelanggannya masih kosong.

### A8. Jalankan pemeriksaan

**Tujuan:** memastikan semua bagian siap sebelum ada pelanggan.

```bash
bash /opt/DIBGI-Gabungan/periksa.sh
```

Skrip memeriksa aplikasi, alamat, HTTPS, form pendaftaran, pembayaran, dan cadangan. Skrip ini tidak membuat akun dan tidak mengubah apa pun.

**Tanda berhasil:** muncul tulisan `SIAP DIPAKAI`. Bila ada baris `GAGAL`, cara memperbaikinya tertulis di bawah baris itu.

## Bagian B: pastikan calon pelanggan bisa mendaftar

Daftarlah sendiri seperti orang asing, dari HP dan memakai paket data. Cara ini menemukan masalah yang tidak terlihat dari laptop Anda.

### B1. Uji pendaftaran

1. Buka `https://app.domain-anda.com` di HP.
2. Tekan **Lihat demonya dulu**. Demo harus terbuka tanpa mendaftar. AI Creator tidak punya demo terpisah, jadi periksa contoh prompt di halaman jualnya.
3. Isi form pendaftaran memakai nomor WhatsApp cadangan dan email milik Anda. Pilih **Kasir** sebagai aplikasi yang dicoba.
4. Tekan tombol daftar. Member area harus langsung terbuka, dan masa coba Kasir berjalan 14 hari.
5. Buka Kasir, masukkan satu data contoh, lalu muat ulang halaman. Datanya harus tetap ada.
6. Tekan Keluar, lalu masuk lagi dengan email dan password tadi.
7. Buka `/admin`. Akun uji Anda harus muncul di daftar, lengkap dengan aplikasi yang dipilih.

### B2. Uji kunci aplikasi

| No | Yang dilakukan | Hasil yang benar |
| --- | --- | --- |
| 1 | Lihat member area akun uji | Kasir terbuka. Lima aplikasi lain bergembok dan menampilkan harga |
| 2 | Ketik langsung alamat `/app/crm` di browser | Ditolak dan diarahkan ke pilihan paket CRM |
| 3 | Di admin, tekan **Catat lunas** untuk CRM | CRM terbuka. AI Creator, Ads Studio, Siap Sekolah, dan Mitra Izumi tetap terkunci |
| 4 | Di admin, tekan **Catat lunas** untuk Bundling | AI Creator ikut terbuka, sedangkan tanggal akhir Kasir dan CRM bertambah |
| 5 | Ubah tanggal akhir CRM menjadi kemarin | Hanya CRM yang terkunci |
| 6 | Perpanjang CRM lagi | CRM terbuka dan data lamanya masih ada |
| 7 | Daftarkan akun uji kedua, lalu buka Kasir | Tidak ada satu pun data milik akun pertama |

Uji 2 dan 7 wajib lulus. Bila gagal, pelanggan bisa membuka aplikasi tanpa membayar atau melihat data usaha lain.

Gunakan nomor cadangan, karena satu nomor WhatsApp hanya mendapat satu masa coba, walau akunnya sudah dihapus. Hapus akun uji dari admin sebelum memasang iklan.

**Siap menerima pelanggan bila:** semua langkah B1 dan B2 berhasil, dan `periksa.sh` menampilkan `SIAP DIPAKAI`.

## Bagian C: trial, calon pelanggan mencoba dengan datanya sendiri

Masa coba 14 hari kalender untuk satu aplikasi yang dipilih saat mendaftar. Aplikasi lain tetap terkunci sampai dibayar. Hari mendaftar dihitung hari ke-1 dan berakhir pukul 23.59 WIB pada hari ke-14.

| Hari | Yang dilakukan calon pelanggan | Yang Anda lakukan |
| --- | --- | --- |
| 1 | Mendaftar, memilih satu aplikasi, lalu membukanya dari member area | Buka admin, lihat pendaftar baru dan pilihannya, sapa lewat WhatsApp |
| 1 sampai 3 | Memasukkan data sendiri, sesuai tabel di bawah | Tanyakan bagian yang membingungkan. Jangan meminta password mereka |
| 7 | Memakai untuk pekerjaan sehari-hari | Kirim pesan pertama dari **Perlu dikirimi pesan** di admin |
| 12 | Menimbang satu aplikasi, beberapa, atau bundling | Kirim pesan harga dan tanggal berakhir |
| 14 | Hari terakhir | Kirim pesan pengingat terakhir |
| 15 | Aplikasi yang dicoba terkunci, data tetap tersimpan | Kirim pesan penutup, lalu tunggu |

Pesan di admin sudah ditulis. Tekan **Buka WhatsApp**, kirim, lalu tekan **Tandai terkirim**. Pesannya tidak terkirim sendiri.

| Aplikasi | Data pertama yang dimasukkan | Tanda siap membeli |
| --- | --- | --- |
| Siap Sekolah | Profil sekolah, satu kelas, data siswa contoh, lalu absensi satu hari | Sudah mengisi absensi beberapa hari |
| Mitra Izumi | \[isi: data pertama di Mitra Izumi\] | \[isi: kegiatan yang menunjukkan sudah dipakai\] |
| DIBGI AI Creator | Bidang usaha, produk, lalu prompt pertama | Sudah menyusun beberapa prompt |
| Kasir | Produk, harga, stok awal, lalu satu transaksi | Sudah mencatat beberapa transaksi nyata |
| CRM | Kontak calon pelanggan, tahap penawaran, dan jadwal tindak lanjut | Sudah memindahkan beberapa kontak ke tahap berikutnya |
| Ads Studio | Produk, sasaran pembeli, lalu materi iklan pertama | Sudah membuat beberapa materi iklan |

Sesuaikan isi tabel ini dengan menu yang benar-benar ada di aplikasinya. Untuk Siap Sekolah, pakai data siswa karangan selama trial, karena data asli milik anak-anak perlu izin sekolah dan orang tua.

Pemakaian setiap pendaftar perlu terlihat di admin. Hubungi lebih dulu yang sudah memakainya.

Data yang dimasukkan saat trial tidak perlu diisi ulang. Setelah membayar, pelanggan melanjutkan dari akun yang sama.

## Bagian D: pembelian sampai aplikasi terbuka

Ada dua jalur. Lewat Midtrans, kunci aplikasi terbuka sendiri setelah uang diterima. Lewat WhatsApp, Anda memeriksa uangnya lalu menekan **Catat lunas**.

![Diagram: Hanya aplikasi yang dibayar yang terbuka, lewat Midtrans atau WhatsApp (Alur pembelian di Aplikasi Gabungan)](images/chart-de7c08e53e580a6a.png)

+ Hanya aplikasi yang dibayar yang terbuka
+ Pilih aplikasi · satuan atau bundling
+ Lewat Midtrans, otomatis
+ Bayar di Midtrans · calon pelanggan
+ Baca kode paket · server, setelah uang masuk
+ Transfer · calon pelanggan · Lewat WhatsApp, manual
+ Cek, Catat lunas · Anda, di admin
+ Kunci terbuka (highlighted) · lainnya tetap terkunci
+ Pilih aplikasi → Bayar di Midtrans
+ Pilih aplikasi → Transfer
+ Bayar di Midtrans → Baca kode paket
+ Transfer → Cek, Catat lunas
+ Baca kode paket → Kunci terbuka
+ Cek, Catat lunas → Kunci terbuka

### D1. Siapkan Midtrans, sekali saja

Tanpa Midtrans, penjualan tetap bisa berjalan lewat jalur manual di D3. Dengan Midtrans, aplikasi terbuka sendiri walau Anda sedang tidur.

1. Daftar di [Midtrans](https://midtrans.com/id/passport). Siapkan KTP dan rekening atas nama yang sama. Halaman jual Anda sebaiknya sudah tayang dengan produk dan harga, karena [Midtrans memeriksanya](https://docs.midtrans.com/docs/bagaimana-cara-mendaftar-menjadi-merchant-midtrans).
2. Masuk ke [dasbor Midtrans](https://dashboard.midtrans.com/), pilih mode **Sandbox**, lalu buka Settings, Access Keys.
3. Tekan **Generate server key** dan beri izin **Write** untuk **Snap Checkout**. Salin segera, karena kunci ini [hanya ditampilkan sekali](https://docs.midtrans.com/docs/access-keys).
4. Di halaman yang sama, salin **Signature Secret Key** lewat ikon mata.
5. Di VPS, buka pengaturan dengan `nano /opt/DIBGI-Gabungan/.env`, lalu isi tiga baris di bawah daftar ini. Simpan dengan Ctrl+O, Enter, lalu Ctrl+X. Nyalakan ulang dengan `systemctl restart gabungan`.
6. Di dasbor Midtrans, buka Settings, Configuration. Isi Payment Notification URL dengan `https://app.domain-anda.com/api/midtrans`. Bila satu akun dipakai beberapa aplikasi satuan, cukup isi salah satu, asalkan setiap aplikasi menyertakan alamatnya sendiri di setiap tagihan.
7. Bayar dari akun uji memakai [simulator Midtrans](https://docs.midtrans.com/docs/testing-payment-on-sandbox). Jangan membayar tagihan sandbox dengan uang sungguhan. Aplikasi yang dipilih harus terbuka dalam beberapa menit.
8. Setelah akun Midtrans disetujui, ulangi langkah 2 sampai 6 di mode **Production**, dengan kunci Production dan `MIDTRANS_ENV=production`. Panduannya ada di [cara pindah ke Production](https://docs.midtrans.com/docs/switching-to-production-mode).
9. Jalankan `periksa.sh`, lalu lakukan satu pembayaran nyata.

```bash
MIDTRANS_SERVER_KEY=isi-server-key
MIDTRANS_SIGNATURE_KEY=isi-signature-secret-key
MIDTRANS_ENV=sandbox
```

Jangan mengirim kedua kunci itu lewat chat. Siapa pun yang memilikinya bisa bertindak atas nama usaha Anda.

### D2. Pembelian lewat Midtrans

1. Calon pelanggan menekan **Buka kunci** pada aplikasi yang diinginkan di member area.
2. Ia mencentang satu atau beberapa aplikasi, atau memilih Bundling. Totalnya terlihat sebelum membayar.
3. Ia membayar di halaman Midtrans dengan QRIS, transfer, atau metode lain yang aktif di akun Anda.
4. Midtrans mengirim kabar ke aplikasi. Server membaca kode paketnya, lalu membuka aplikasi yang dibayar saja.
5. Pelanggan kembali ke member area dan melihat gemboknya hilang, beserta tanggal aktifnya.

| Pilihan | Kode paket | Harga dan masa aktif |
| --- | --- | --- |
| Siap Sekolah | `sekolah` | \[isi harga dan masa aktif\] |
| Mitra Izumi | `izumi` | \[isi harga dan masa aktif\] |
| DIBGI AI Creator | `ai` | Rp99.900 untuk 90 hari |
| Kasir | `kasir` | \[isi harga dan masa aktif\] |
| CRM | `crm` | \[isi harga dan masa aktif\] |
| Ads Studio | `ads` | \[isi harga dan masa aktif\] |
| Bundling AI Creator, Kasir, CRM | `bundling` | \[isi harga dan masa aktif\] |
| Semua aplikasi | `semua` | \[isi harga dan masa aktif\] |

Harga Bundling sebaiknya lebih rendah daripada membeli ketiganya satu per satu. Samakan masa aktifnya supaya pelanggan mudah menghitung perpanjangan.

### D3. Pembelian manual lewat WhatsApp

1. Calon pelanggan menekan tombol WhatsApp di halaman pilihan aplikasi.
2. Anda membalas dengan aplikasi yang dipilih, nominal, dan nomor rekening. Contoh pesannya ada di D5.
3. Setelah ia mengirim bukti, periksa mutasi rekening Anda. Tangkapan layar bisa dipalsukan, jadi mutasi yang menentukan.
4. Buka `/admin`, cari namanya, tekan **Catat lunas**, lalu pilih aplikasi atau bundling yang dibayar.
5. Kirim pesan aktivasi.

### D4. Pastikan aplikasi terbuka dan bisa dipakai

- Di admin, setiap aplikasi yang dibayar berstatus Langganan dengan tanggal akhirnya sendiri.
- Di member area, gembok aplikasi yang dibayar hilang setelah halaman dimuat ulang.
- Aplikasi yang tidak dibayar tetap bergembok.
- Pelanggan bisa menyimpan satu data baru di aplikasi yang dibayar.

Membayar sebelum trial habis tidak menghanguskan sisa hari. Masa paket aplikasi itu dimulai sehari setelah trialnya berakhir.

### D5. Pesan yang bisa disalin

**Info pembayaran**

> Halo \[nama\], terima kasih sudah mencoba \[aplikasi\]. Pilihan Anda: \[aplikasi yang dibeli\], \[harga dan masa aktif\]. Pembayaran ke \[bank\] \[nomor rekening\] a.n. \[nama\]. Setelah transfer, kabari saya di sini supaya saya cek dan aktifkan.

**Aplikasi sudah terbuka**

> Halo \[nama\], pembayaran Rp\[nominal\] sudah kami terima. \[Aplikasi yang dibeli\] aktif sampai \[tanggal\]. Data selama masa coba tetap ada, jadi Anda bisa langsung lanjut di \[alamat\]/masuk

**Menawarkan bundling**

> Halo \[nama\], Anda sudah memakai \[aplikasi\]. Bila perlu juga \[aplikasi lain\], ada Bundling AI Creator, Kasir, dan CRM seharga \[harga\]. Semuanya dibuka dari akun yang sama.

**Belum melanjutkan**

> Halo \[nama\], tidak apa-apa bila belum melanjutkan. Boleh saya tahu bagian mana yang belum cocok? Data Anda masih tersimpan bila nanti ingin memakainya lagi.

## Alamat penting setiap aplikasi

Tambahkan alamat ini di belakang subdomain Anda, misalnya `https://app.domain-anda.com/admin`.

| Alamat | Isinya | Untuk siapa |
| --- | --- | --- |
| / | Halaman jual semua aplikasi dan form pendaftaran | Calon pelanggan |
| /demo | Demo dengan data contoh, kecuali AI Creator | Calon pelanggan |
| /masuk | Halaman masuk | Pelanggan dan stafnya |
| /area | Member area: semua kartu aplikasi, terbuka atau bergembok | Pelanggan |
| /app/sekolah | Siap Sekolah | Pelanggan yang aksesnya aktif |
| /app/izumi | Mitra Izumi | Pelanggan yang aksesnya aktif |
| /app/ai | DIBGI AI Creator | Pelanggan yang aksesnya aktif |
| /app/kasir | Kasir | Pelanggan yang aksesnya aktif |
| /app/crm | CRM | Pelanggan yang aksesnya aktif |
| /app/ads | Ads Studio | Pelanggan yang aksesnya aktif |
| /admin | Daftar pendaftar, Catat lunas per aplikasi, pengingat, hasil per iklan | Anda |
| /api/midtrans | Penerima kabar pembayaran, bukan untuk dibuka | Midtrans |

Aplikasi satuan memakai `/app` tanpa nama di belakangnya. Hanya Aplikasi Gabungan dan Bundling yang memakai `/area`.

## Perawatan dan pemecahan masalah

| Pekerjaan | Perintah atau tempatnya | Kapan |
| --- | --- | --- |
| Memeriksa kesehatan aplikasi | `bash /opt/DIBGI-Gabungan/periksa.sh` | Setiap minggu dan setelah ada perubahan |
| Mengirim pengingat trial | `/admin`, bagian Perlu dikirimi pesan | Setiap hari |
| Menyalin cadangan ke laptop | Unduh folder `/opt/DIBGI-Gabungan/data` lewat WinSCP | Setiap minggu |
| Memasang versi baru | Unggah ZIP baru, lalu ulangi perintah di A6 | Saat ada pembaruan |
| Menguji kunci aplikasi | Ulangi B2 dengan akun uji | Setiap menambah aplikasi atau paket |
| Memperbarui Ubuntu | `apt-get update && apt-get upgrade -y` | Setiap bulan |

Pemasangan ulang tidak boleh menimpa data pelanggan dan file `.env`. Salin folder `data` lebih dulu sebagai jaga-jaga. Semua aplikasi berbagi satu database, jadi satu cadangan memuat data semua pelanggan.

| Masalah | Penyebab yang paling sering | Yang dilakukan |
| --- | --- | --- |
| HTTPS gagal dipasang | A record belum sampai atau port 80 tertutup | Periksa A2 dan A3, tunggu, lalu ulangi A6. Jangan mengulang terus-menerus, karena [percobaan gagal dibatasi](https://letsencrypt.org/docs/rate-limits/) |
| Halaman menampilkan 502 | Aplikasi mati | `systemctl restart gabungan`, lalu baca `journalctl -u gabungan -n 30` |
| Port dipakai program lain | Ada dua aplikasi dengan port sama | Ubah `PORT` di file `.env`, lalu ulangi A6 |
| Halaman pembayaran tidak terbuka | Server Key salah, atau izin Snap Checkout belum Write | Buat Server Key baru, isi di `.env`, lalu nyalakan ulang |
| Sudah bayar, aplikasi masih bergembok | Signature Secret Key belum diisi | Isi kuncinya, nyalakan ulang, lalu tunggu [Midtrans mengirim ulang](https://docs.midtrans.com/docs/https-notification-webhooks) |
| Aplikasi yang terbuka salah | Pilihan saat Catat lunas keliru, atau isi kode paket salah | Betulkan tanggal akhir setiap aplikasi di admin, lalu periksa daftar kode paket di D2 |
| Aplikasi terbuka tanpa bayar | Kunci hanya dipasang di tampilan | Tutup penjualan sementara, perbaiki pemeriksaan di server, lalu ulangi B2 |
| Pelanggan lupa password | Wajar terjadi | Pastikan ia menghubungi dari nomor terdaftar, lalu tekan **Tautan password** di admin. Di AI Creator satuan namanya **Password sementara** |
| Pelanggan meminta uang kembali | Tergantung kasusnya | Kembalikan sesuai kebijakan Anda, lalu ubah tanggal akhir aplikasi yang dikembalikan saja |

Untuk pembayaran yang belum membuka aplikasi, periksa riwayatnya di dasbor Midtrans: Settings, Configuration, See History. Jangan menekan **Catat lunas** selama Midtrans masih mengirim ulang, karena masa aktifnya bisa bertambah dua kali. Bila sudah telanjur, perbaiki lewat **Ubah tanggal**.

Kebijakan pengembalian dana belum ditetapkan. Putuskan sebelum memasang iklan, termasuk untuk bundling yang hanya sebagian aplikasinya dipakai, lalu tulis di halaman jual.
