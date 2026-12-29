# SOP Deployment Aplikasi Laravel (ERP) di VPS

**Mulai dari membuat akun dan membayar VPS sampai aplikasi online**

| Keterangan | Isi |
|---|---|
| Versi dokumen | 1.0 |
| Tanggal | 29 Desember 2026 |
| Berlaku untuk | Laravel 12 dan 13, database MySQL |
| Sistem server | Ubuntu 26.04 LTS, Nginx, PHP 8.5, MySQL 8.4 |
| Penanggung jawab | ______________________ |

## Daftar isi

- [A. Gambaran umum](#a-gambaran-umum)
- [B. Persiapan sebelum mulai](#b-persiapan-sebelum-mulai)
- [Tahap 1. Buat akun dan bayar VPS](#tahap-1-buat-akun-dan-bayar-vps)
- [Tahap 2. Beli domain dan arahkan ke VPS](#tahap-2-beli-domain-dan-arahkan-ke-vps)
- [Tahap 3. Login pertama dan amankan server](#tahap-3-login-pertama-dan-amankan-server)
- [Tahap 4. Pasang software server](#tahap-4-pasang-software-server)
- [Tahap 5. Buat database](#tahap-5-buat-database)
- [Tahap 6. Ambil kode dari GitHub](#tahap-6-ambil-kode-dari-github)
- [Tahap 7. Atur .env dan siapkan aplikasi](#tahap-7-atur-env-dan-siapkan-aplikasi)
- [Tahap 8. Hubungkan domain dan aktifkan HTTPS](#tahap-8-hubungkan-domain-dan-aktifkan-https)
- [Tahap 9. Nyalakan queue dan scheduler](#tahap-9-nyalakan-queue-dan-scheduler)
- [Tahap 10. Pasang backup otomatis](#tahap-10-pasang-backup-otomatis)
- [Tahap 11. Pemeriksaan sebelum dipakai](#tahap-11-pemeriksaan-sebelum-dipakai)
- [C. Update aplikasi](#c-update-aplikasi)
- [D. Mengembalikan versi lama (rollback)](#d-mengembalikan-versi-lama-rollback)
- [E. Perawatan rutin](#e-perawatan-rutin)
- [F. Mengatasi masalah](#f-mengatasi-masalah)
- [G. Istilah](#g-istilah)

---

## A. Gambaran umum

```text
Laptop  --git push-->  GitHub  --git clone/pull-->  VPS
                                                     |
Pengguna --> Domain (DNS) --> Nginx --> Laravel --> MySQL
                              (folder public saja)
```

| Yang disimpan | Lokasi di VPS |
|---|---|
| Kode aplikasi | `/var/www/erp` |
| Data pelanggan, stok, transaksi | Database MySQL bernama `erp` |
| Foto dan dokumen unggahan | `/var/www/erp/storage/app` |
| Password dan API key | `/var/www/erp/.env` |
| Backup | `/var/backups/erp`, ditambah salinan di luar VPS |

### Cara membaca SOP ini

Kerjakan berurutan. Jangan lanjut jika bagian **Cek** di akhir tahap belum sesuai.

Ganti nilai contoh berikut dengan milik Anda di setiap perintah:

| Contoh di SOP | Ganti dengan |
|---|---|
| `IP_VPS` | Alamat IP dari penyedia, misalnya `203.0.113.10` |
| `domainanda.com` | Domain Anda |
| `akun-github/erp` | Nama akun dan repository GitHub Anda |
| `email@domainanda.com` | Email perusahaan |

Nama `erp` (folder dan database) serta `deploy` (user server) sebaiknya dibiarkan, karena dipakai di banyak perintah.

---

## B. Persiapan sebelum mulai

- [ ] Email perusahaan yang aktif, bukan email pribadi karyawan
- [ ] Nomor HP aktif untuk verifikasi
- [ ] Metode bayar: transfer/virtual account, QRIS, e-wallet, atau kartu
- [ ] Password manager (misalnya Bitwarden) untuk menyimpan semua password
- [ ] Aplikasi berjalan normal di laptop
- [ ] Kode sudah ada di repository GitHub yang **private**, di branch `main`
- [ ] File `composer.lock` ikut di GitHub, juga `package-lock.json` jika proyek memakai npm
- [ ] File `.env` **tidak** ikut di GitHub

> **Penting:** jika `.env` pernah terunggah ke GitHub, ganti semua password dan API key di dalamnya. Menghapus filenya saja tidak cukup, karena isinya masih ada di riwayat Git.

---

## Tahap 1. Buat akun dan bayar VPS

### 1.1 Tentukan spesifikasi

Angka ini adalah titik awal. Naikkan jika pemantauan menunjukkan server kewalahan.

| Kebutuhan | CPU | RAM | Disk SSD |
|---|---|---|---|
| Belajar atau demo | 1 vCPU | 2 GB | 25 GB |
| **ERP kecil (disarankan)** | **2 vCPU** | **4 GB** | **60 GB** |
| ERP dengan banyak pengguna bersamaan | 4 vCPU | 8 GB | 100 GB |

### 1.2 Bandingkan penyedia

Bandingkan minimal tiga penyedia, misalnya IDCloudHost, Biznet Gio, Hostinger, atau DigitalOcean. Isi dari situs resminya:

| Kriteria | Penyedia 1 | Penyedia 2 | Penyedia 3 |
|---|---|---|---|
| Harga per bulan, termasuk PPN | | | |
| Harga perpanjangan (bukan harga promo) | | | |
| Lokasi server (Jakarta atau Singapura) | | | |
| Tersedia Ubuntu 26.04 LTS | | | |
| Akses root penuh | | | |
| Snapshot atau backup, dan biayanya | | | |
| Bisa naik paket tanpa pasang ulang | | | |
| Metode bayar yang cocok | | | |
| Dukungan 24 jam | | | |

> Banyak penyedia memberi harga murah hanya untuk periode awal. Selalu bandingkan **harga perpanjangan**.

### 1.3 Buat akun

1. Ketik sendiri alamat situs resmi penyedia. Jangan masuk dari tautan pesan atau iklan.
2. Klik **Daftar** atau **Sign up**, lalu isi nama, email perusahaan, dan nomor HP.
3. Buat password unik di password manager.
4. Verifikasi email dan nomor HP. Sebagian penyedia juga meminta KTP.
5. Aktifkan **2FA** (kode dari aplikasi autentikator) dan simpan kode pemulihannya.

### 1.4 Pesan VPS

Nama menu bisa berbeda di tiap penyedia.

1. Buka menu **VPS** atau **Cloud Server**, lalu pilih paket.
2. Pilih lokasi yang terdekat dengan pengguna.
3. Pilih sistem **Ubuntu 26.04 LTS (64-bit)**, tanpa panel tambahan.
4. Isi hostname, misalnya `erp-produksi`.
5. Aktifkan backup atau snapshot jika anggaran memungkinkan.
6. Mulai dengan **bayar bulanan**. Pindah ke tahunan setelah server terbukti cocok.

### 1.5 Bayar

1. Periksa kembali paket, durasi, PPN, dan total tagihan.
2. Pilih metode bayar.
3. Pastikan **nama penerima dan nominal** sesuai dengan tagihan sebelum membayar.
4. Simpan invoice dan bukti bayar untuk pembukuan.
5. Aktifkan perpanjangan otomatis, atau pasang pengingat H-14, H-7, dan H-3.

> **Penting:** VPS yang telat dibayar bisa dimatikan, lalu dihapus beserta datanya. Tanyakan masa tenggangnya kepada penyedia.

### 1.6 Catat data server

Setelah pembayaran diterima, data server dikirim lewat email atau tampil di dashboard. Simpan di password manager:

| Data | Isi |
|---|---|
| Penyedia dan email akun | |
| IP VPS | |
| User awal (biasanya `root`) | |
| Password awal | *simpan di password manager saja* |
| Tanggal jatuh tempo | |
| Biaya perpanjangan | |

**Cek:** status VPS di dashboard **Active** atau **Running**, dan IP-nya sudah ada.

---

## Tahap 2. Beli domain dan arahkan ke VPS

1. Beli domain di registrar resmi. Domain `.com` dan `.id` umumnya tidak butuh dokumen usaha. Domain `.co.id` membutuhkan identitas dan dokumen usaha seperti NIB. Cek syarat terbaru di registrar.
2. Daftarkan atas nama pemilik atau perusahaan, bukan atas nama vendor.
3. Aktifkan perpanjangan otomatis.
4. Buka menu **DNS Management**, lalu tambahkan:

| Tipe | Nama | Nilai | TTL |
|---|---|---|---|
| A | `@` | `IP_VPS` | 3600 |
| A | `www` | `IP_VPS` | 3600 |

5. Hapus record A atau AAAA lama untuk `@` dan `www` yang mengarah ke server lain. Jangan ubah record MX, karena itu untuk email.

**Cek** dari laptop. Perubahan DNS bisa butuh beberapa menit sampai 48 jam:

```bash
nslookup domainanda.com
```

Hasilnya harus menampilkan IP VPS Anda.

---

## Tahap 3. Login pertama dan amankan server

### 3.1 Buat kunci SSH di laptop

Buka PowerShell (Windows) atau Terminal (Mac/Linux). Jika Anda sudah punya kunci, jangan ditimpa.

```bash
ssh-keygen -t ed25519
```

Tekan Enter untuk lokasi bawaan, lalu isi passphrase. Tampilkan kunci publiknya:

```bash
cat ~/.ssh/id_ed25519.pub
```

Salin seluruh barisnya, yang diawali `ssh-ed25519`. File tanpa akhiran `.pub` adalah kunci rahasia dan tidak boleh dibagikan.

### 3.2 Login dan perbarui server

```bash
ssh root@IP_VPS
```

Ketik `yes` saat ditanya, lalu masukkan password awal. Password memang tidak terlihat saat diketik.

> Jika penyedia memberi user selain `root` (misalnya `ubuntu`), login dengan user itu lalu jalankan `sudo -i`.

```bash
apt update && apt upgrade -y
```

```bash
timedatectl set-timezone Asia/Jakarta
```

### 3.3 Buat user kerja

Bekerja sebagai `root` setiap hari berisiko, jadi buat user `deploy`.

```bash
adduser deploy
```

```bash
usermod -aG sudo deploy
```

Pasang kunci publik dari langkah 3.1. Ganti teks di dalam tanda kutip:

```bash
install -d -m 700 -o deploy -g deploy /home/deploy/.ssh
echo "TEMPEL_KUNCI_PUBLIK_DI_SINI" > /home/deploy/.ssh/authorized_keys
chown deploy:deploy /home/deploy/.ssh/authorized_keys
chmod 600 /home/deploy/.ssh/authorized_keys
```

**Cek:** biarkan jendela lama terbuka, lalu buka jendela **baru** di laptop:

```bash
ssh deploy@IP_VPS
```

Di jendela baru itu, jalankan `sudo whoami`. Hasilnya harus `root`.

### 3.4 Matikan login root dan password

> **Jangan lanjut** jika login `deploy` di langkah 3.3 belum berhasil. Anda bisa terkunci dari server.

Mulai langkah ini, semua perintah server dijalankan sebagai user `deploy`.

```bash
sudo tee /etc/ssh/sshd_config.d/00-keamanan.conf > /dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
EOF
```

```bash
sudo sshd -t && sudo systemctl restart ssh
```

### 3.5 Nyalakan firewall

```bash
sudo apt install -y ufw fail2ban
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

Jika penyedia punya firewall sendiri di dashboard, buka juga port 22, 80, dan 443 di sana. **Jangan** membuka port 3306 (MySQL).

### 3.6 Tambah swap

Swap adalah memori cadangan di disk, supaya server tidak mudah kehabisan RAM. Lewati langkah ini jika `swapon --show` sudah menampilkan isi.

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

**Cek:** `sudo ufw status` menampilkan `active`. Login `ssh deploy@IP_VPS` dari jendela baru berhasil, sedangkan `ssh root@IP_VPS` ditolak.

---

## Tahap 4. Pasang software server

```bash
sudo apt install -y nginx mysql-server php-fpm php-cli php-mysql php-mbstring php-xml php-curl php-zip php-bcmath php-gd php-intl composer nodejs npm git unzip acl supervisor cron certbot python3-certbot-nginx rclone
```

Perbarui npm. Versi bawaan Ubuntu 26.04 (9.2) gagal membaca `package.json` milik Laravel 13 terbaru:

```bash
sudo npm install -g npm@11 && hash -r
```

| Software | Fungsi |
|---|---|
| Nginx | Menerima kunjungan dari browser |
| PHP-FPM | Menjalankan kode Laravel |
| MySQL | Menyimpan data |
| Composer | Memasang paket PHP |
| Node.js dan npm | Membangun file CSS dan JavaScript |
| Supervisor | Menjaga queue tetap menyala |
| Certbot | Memasang sertifikat HTTPS gratis |
| Rclone | Mengirim backup ke luar VPS |

**Cek:**

```bash
php -v
```

```bash
systemctl is-active nginx mysql php8.5-fpm supervisor
```

Versi PHP harus 8.5, keempat layanan harus `active`, dan `npm -v` harus diawali angka 11.

> **Jika memakai Ubuntu 24.04:** versi PHP-nya 8.3, jadi ganti setiap `php8.5` dengan `php8.3` dan `8.5` pada path `/etc/php` dengan `8.3`. Node.js bawaannya versi 18, terlalu lama untuk Vite terbaru, sehingga perlu dipasang dari sumber lain.

---

## Tahap 5. Buat database

Buat password acak, lalu simpan di password manager:

```bash
openssl rand -hex 24
```

Masuk ke MySQL:

```bash
sudo mysql
```

Jalankan perintah ini setelah mengganti `PASSWORD_DATABASE`:

```sql
CREATE DATABASE erp CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'erp_user'@'localhost' IDENTIFIED BY 'PASSWORD_DATABASE';
GRANT ALL PRIVILEGES ON erp.* TO 'erp_user'@'localhost';
EXIT;
```

**Cek:** perintah berikut meminta password, lalu menampilkan database `erp`:

```bash
mysql -u erp_user -p -e "SHOW DATABASES;"
```

---

## Tahap 6. Ambil kode dari GitHub

### 6.1 Beri VPS izin baca

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""
```

```bash
cat ~/.ssh/id_ed25519.pub
```

Di GitHub, buka repository, lalu **Settings → Deploy keys → Add deploy key**. Tempel kuncinya dan biarkan **Allow write access tidak dicentang**.

### 6.2 Unduh kode

```bash
sudo install -d -o deploy -g deploy /var/www/erp
```

```bash
git clone -b main git@github.com:akun-github/erp.git /var/www/erp
```

### 6.3 Pasang paket

```bash
cd /var/www/erp
composer install --no-dev --optimize-autoloader
```

Jika proyek punya `package.json`:

```bash
npm ci && npm run build
```

**Cek:** `ls /var/www/erp` menampilkan `artisan`, `public`, dan `vendor`.

---

## Tahap 7. Atur .env dan siapkan aplikasi

### 7.1 Isi .env

```bash
cd /var/www/erp
cp .env.example .env
nano .env
```

Ubah atau tambahkan baris berikut. Hapus tanda `#` di depan baris `DB_`:

```ini
APP_NAME="ERP Perusahaan"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://domainanda.com

LOG_STACK=daily
LOG_LEVEL=warning

DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=erp
DB_USERNAME=erp_user
DB_PASSWORD=PASSWORD_DATABASE

SESSION_DRIVER=database
SESSION_SECURE_COOKIE=true
QUEUE_CONNECTION=database
CACHE_STORE=database
```

Isi juga pengaturan email (`MAIL_...`) dan API key yang dipakai aplikasi. Simpan dengan `Ctrl+O`, Enter, lalu `Ctrl+X`.

### 7.2 Atur izin file

Nginx dan PHP berjalan sebagai user `www-data`. User ini hanya perlu membaca `.env` serta menulis ke `storage` dan `bootstrap/cache`.

```bash
sudo chown deploy:www-data .env
chmod 640 .env
sudo setfacl -R -m u:www-data:rwX,u:deploy:rwX storage bootstrap/cache
sudo setfacl -R -d -m u:www-data:rwX,u:deploy:rwX storage bootstrap/cache
```

> Jangan memakai `chmod 777`. Izin itu membuat semua user di server bisa mengubah file Anda.

### 7.3 Buat kunci aplikasi

```bash
php artisan key:generate
```

> **Hanya sekali, saat pemasangan pertama.** Jika `APP_KEY` diganti setelah ada data, data yang terenkripsi tidak bisa dibaca lagi. Simpan salinan `.env` di password manager.

### 7.4 Buat tabel dan cache

```bash
php artisan migrate --force
php artisan storage:link
php artisan optimize
```

Jika aplikasi punya seeder untuk data awal (misalnya akun admin), jalankan **satu kali** dengan `php artisan db:seed --force`. Pastikan seeder itu tidak berisi data contoh, dan segera ganti password admin bawaannya.

> **DILARANG di server produksi:** `php artisan migrate:fresh`, `migrate:refresh`, `migrate:reset`, dan `db:wipe`. Semua perintah ini menghapus data.

**Cek:** `php artisan migrate:status` menampilkan `Ran` di semua baris.

---

## Tahap 8. Hubungkan domain dan aktifkan HTTPS

### 8.1 Buat konfigurasi Nginx

Perhatikan baris `root`: tujuannya folder **public**, bukan folder utama.

```bash
sudo tee /etc/nginx/sites-available/erp > /dev/null <<'EOF'
server {
    listen 80;
    listen [::]:80;
    server_name domainanda.com www.domainanda.com;
    root /var/www/erp/public;

    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;

    index index.php;
    charset utf-8;
    client_max_body_size 20M;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ ^/index\.php(/|$) {
        fastcgi_pass unix:/run/php/php8.5-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
        fastcgi_buffer_size 32k;
        fastcgi_buffers 8 32k;
        fastcgi_busy_buffers_size 64k;
        fastcgi_hide_header X-Powered-By;
    }

    location ~ \.php$ {
        return 404;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
EOF
```

Samakan batas unggah file di PHP:

```bash
sudo tee /etc/php/8.5/fpm/conf.d/99-erp.ini > /dev/null <<'EOF'
upload_max_filesize = 20M
post_max_size = 20M
EOF
```

Aktifkan:

```bash
sudo ln -s /etc/nginx/sites-available/erp /etc/nginx/sites-enabled/erp
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx php8.5-fpm
```

### 8.2 Pasang HTTPS

Pastikan DNS di Tahap 2 sudah mengarah ke VPS.

```bash
sudo certbot --nginx --redirect -d domainanda.com -d www.domainanda.com -m email@domainanda.com --agree-tos
```

Uji perpanjangan otomatisnya:

```bash
sudo certbot renew --dry-run
```

**Cek:**

- `https://domainanda.com` terbuka dengan ikon gembok.
- `https://domainanda.com/up` terbuka normal (halaman cek kesehatan bawaan Laravel).
- `https://domainanda.com/.env` harus menampilkan **403 atau 404**. Jika isinya terlihat, matikan Nginx dengan `sudo systemctl stop nginx`, perbaiki baris `root`, lalu ganti semua password dan API key.

---

## Tahap 9. Nyalakan queue dan scheduler

### 9.1 Queue

```bash
sudo tee /etc/supervisor/conf.d/erp-worker.conf > /dev/null <<'EOF'
[program:erp-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/erp/artisan queue:work --sleep=3 --tries=3 --timeout=60 --max-time=3600
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=www-data
numprocs=2
redirect_stderr=true
stdout_logfile=/var/log/supervisor/erp-worker.log
stopwaitsecs=70
EOF
```

```bash
sudo supervisorctl reread
sudo supervisorctl update
```

> Jika ada tugas yang berjalan lebih dari 60 detik, naikkan `--timeout`. Nilai `stopwaitsecs` dan `DB_QUEUE_RETRY_AFTER` di `.env` (bawaan 90) harus selalu lebih besar daripada `--timeout`, supaya tugas tidak terputus atau dikerjakan dua kali.

### 9.2 Scheduler

```bash
echo '* * * * * www-data cd /var/www/erp && php artisan schedule:run >> /dev/null 2>&1' | sudo tee /etc/cron.d/erp-scheduler
```

**Cek:** `sudo supervisorctl status` menampilkan dua proses `RUNNING`, dan `php artisan schedule:list` menampilkan jadwal aplikasi Anda.

> Zona waktu Laravel diatur terpisah di `config/app.php`. Bawaannya UTC, jadi jadwal "jam 01.00" berarti 08.00 WIB. Tentukan `Asia/Jakarta` atau UTC **sebelum** ada data transaksi, karena mengubahnya belakangan membuat jam data lama bergeser.

---

## Tahap 10. Pasang backup otomatis

### 10.1 Buat skrip backup

```bash
sudo tee /usr/local/bin/backup-erp > /dev/null <<'EOF'
#!/usr/bin/env bash
# Backup database, file unggahan, dan .env
set -euo pipefail
umask 077

APP=/var/www/erp
DB=erp
DIR=/var/backups/erp
WAKTU=$(date +%F_%H%M%S)

mkdir -p "$DIR"
mysqldump --single-transaction --routines "$DB" | gzip > "$DIR/db-$WAKTU.sql.gz.tmp"
mv "$DIR/db-$WAKTU.sql.gz.tmp" "$DIR/db-$WAKTU.sql.gz"
tar -czf "$DIR/file-$WAKTU.tar.gz" -C "$APP" .env storage/app

# Simpan 14 hari di VPS
find "$DIR" -type f -mtime +14 -delete

# Kirim ke luar VPS, simpan 60 hari
if rclone listremotes | grep -qx 'cadangan:'; then
    rclone copy "$DIR" cadangan:erp --exclude '*.tmp'
    rclone delete cadangan:erp --min-age 60d
else
    echo "PERINGATAN: penyimpanan luar 'cadangan' belum diatur" >&2
fi

echo "Backup selesai: $WAKTU"
EOF
```

```bash
sudo chmod 700 /usr/local/bin/backup-erp
```

### 10.2 Hubungkan penyimpanan di luar VPS

Backup yang hanya ada di VPS ikut hilang jika VPS rusak atau terhapus.

```bash
sudo rclone config
```

Buat **dua** remote:

1. Remote pertama bernama `penyimpanan`: pilih layanan Anda, misalnya Google Drive atau penyimpanan S3, lalu ikuti petunjuk login.
2. Remote kedua bernama `cadangan`: pilih tipe **crypt**, isi remote dengan `penyimpanan:backup-erp`, lalu buat password. Remote ini mengenkripsi backup, karena isinya data pelanggan dan `.env`. Untuk layanan S3, tulis `penyimpanan:NAMA_BUCKET/backup-erp`.

> Simpan kedua password `crypt` di password manager. Tanpa password itu, backup tidak bisa dibuka.

### 10.3 Jadwalkan setiap pukul 02.00

```bash
echo '0 2 * * * root /usr/local/bin/backup-erp >> /var/log/backup-erp.log 2>&1' | sudo tee /etc/cron.d/erp-backup
```

### 10.4 Uji backup dan pemulihan

```bash
sudo /usr/local/bin/backup-erp
```

```bash
sudo ls -lh /var/backups/erp
```

```bash
sudo rclone ls cadangan:erp
```

Coba pulihkan ke database **uji**, bukan database asli:

```bash
sudo mysql -e "CREATE DATABASE erp_uji;"
sudo bash -c 'zcat "$(ls -t /var/backups/erp/db-*.sql.gz | head -1)" | mysql erp_uji'
sudo mysql -e "SHOW TABLES FROM erp_uji;"
sudo mysql -e "DROP DATABASE erp_uji;"
```

**Cek:** file backup ada di VPS dan di penyimpanan luar, dan daftar tabel muncul saat uji pemulihan.

---

## Tahap 11. Pemeriksaan sebelum dipakai

Uji nyala ulang server terlebih dahulu:

```bash
sudo reboot
```

Tunggu sekitar satu menit, lalu periksa:

- [ ] Website terbuka kembali tanpa tindakan apa pun
- [ ] `http://` otomatis pindah ke `https://`
- [ ] `/.env` menampilkan 403 atau 404
- [ ] `APP_DEBUG=false`, dan halaman error tidak menampilkan kode
- [ ] Login, tambah data, unggah file, dan cetak laporan berhasil
- [ ] Email atau WhatsApp dari aplikasi terkirim
- [ ] `sudo supervisorctl status` menampilkan `RUNNING`
- [ ] Backup ada di luar VPS dan sudah pernah dicoba dipulihkan
- [ ] Password admin bawaan sudah diganti dan data contoh sudah dihapus
- [ ] Pemantau uptime (misalnya UptimeRobot) mengawasi `https://domainanda.com/up`
- [ ] Tanggal jatuh tempo VPS dan domain sudah ada di kalender

| Peran | Nama | Tanggal | Tanda tangan |
|---|---|---|---|
| Pelaksana | | | |
| Pemeriksa | | | |
| Pemilik aplikasi | | | |

---

## C. Update aplikasi

### Pasang skrip update (sekali saja)

```bash
sudo tee /usr/local/bin/deploy-erp > /dev/null <<'EOF'
#!/usr/bin/env bash
# Update aplikasi. Jalankan sebagai user deploy.
set -Eeuo pipefail
trap 'echo "GAGAL di baris $LINENO. Jika situs dalam mode perawatan, lihat bagian D pada SOP." >&2' ERR

cd /var/www/erp
sudo /usr/local/bin/backup-erp
echo "Versi lama: $(git rev-parse --short HEAD)"

php artisan down --retry=60
git checkout -q main
git pull --ff-only
composer install --no-dev --optimize-autoloader --no-interaction
if [ -f package.json ]; then
    npm ci
    npm run build
fi
php artisan migrate --force
php artisan optimize
php artisan queue:restart
sudo systemctl reload php8.5-fpm
php artisan up

echo "Versi baru: $(git rev-parse --short HEAD)"
EOF
```

```bash
sudo chmod 755 /usr/local/bin/deploy-erp
```

### Setiap kali update

1. Uji perubahan di laptop, termasuk migration-nya.
2. Unggah ke GitHub: `git push origin main`.
3. Pilih jam sepi dan beri tahu pengguna.
4. Login ke VPS, lalu jalankan:

```bash
deploy-erp
```

5. Catat **Versi lama** yang tampil, untuk berjaga-jaga jika perlu rollback.
6. Buka website, lalu uji login dan fitur yang berubah.

> Jangan mengubah kode langsung di VPS. Perubahan itu bisa membuat update berikutnya gagal. Jika hanya `.env` yang berubah, jalankan `php artisan optimize` lalu `php artisan queue:restart`.

---

## D. Mengembalikan versi lama (rollback)

### Jika hanya kodenya yang bermasalah

Ganti `VERSI_LAMA` dengan kode yang dicatat saat update. Daftarnya bisa dilihat dengan `git log --oneline -10`.

```bash
cd /var/www/erp
php artisan down
git checkout VERSI_LAMA
composer install --no-dev --optimize-autoloader
npm ci && npm run build
php artisan optimize
php artisan queue:restart
sudo systemctl reload php8.5-fpm
php artisan up
```

Lewati baris `npm` jika proyek tidak punya `package.json`. Jika `php artisan up` gagal karena aplikasi rusak, hapus penanda mode perawatannya dengan `rm storage/framework/down` setelah kode lama terpasang.

### Jika data di database ikut rusak

> **Peringatan:** memulihkan database menghapus **semua transaksi yang masuk setelah backup dibuat**. Minta persetujuan pemilik aplikasi terlebih dahulu.

1. Aktifkan mode perawatan: `php artisan down`.
2. Hentikan queue: `sudo supervisorctl stop erp-worker:*`.
3. Backup kondisi saat ini: `sudo /usr/local/bin/backup-erp`.
4. Pilih file yang benar dari `sudo ls -lh /var/backups/erp`.
5. Kosongkan database, lalu pulihkan:

```bash
sudo mysql -e "DROP DATABASE erp; CREATE DATABASE erp CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
sudo bash -c 'zcat /var/backups/erp/NAMA_FILE_DB.sql.gz | mysql erp'
```

6. Kembalikan kode ke versi yang cocok dengan backup itu, memakai langkah di atas.
7. Nyalakan queue: `sudo supervisorctl start erp-worker:*`.

---

## E. Perawatan rutin

| Waktu | Tugas | Perintah atau lokasi |
|---|---|---|
| Harian | Pastikan backup berhasil | `sudo tail /var/log/backup-erp.log` |
| Mingguan | Cek sisa disk (jaga di bawah 80%) | `df -h /` |
| Mingguan | Cek RAM | `free -h` |
| Mingguan | Cek tugas queue yang gagal | `php artisan queue:failed` |
| Mingguan | Cek error aplikasi | `ls -t storage/logs` |
| Bulanan | Perbarui server di jam sepi, setelah backup | `sudo apt update && sudo apt upgrade` |
| Bulanan | Uji pemulihan backup | Tahap 10.4 |
| Bulanan | Cek tagihan VPS dan domain | Dashboard penyedia |
| Saat karyawan keluar | Cabut kunci SSH dan ganti password terkait | `~/.ssh/authorized_keys` |

---

## F. Mengatasi masalah

Perintah `php artisan` dijalankan dari `/var/www/erp`.

| Gejala | Penyebab yang sering terjadi | Tindakan |
|---|---|---|
| **500 Server Error** | `.env` salah atau izin folder | Baca file terbaru di `storage/logs`, ulangi Tahap 7.2 |
| **502 Bad Gateway** | PHP-FPM mati atau versi socket salah | `sudo systemctl status php8.5-fpm` |
| **503 Service Unavailable** | Masih mode perawatan | `php artisan up` |
| **403 atau halaman Nginx** | `root` tidak mengarah ke `public` | Periksa Tahap 8.1 |
| **413 Content Too Large** | File melebihi 20 MB | Naikkan batas di Nginx dan PHP (Tahap 8.1) |
| **419 Page Expired** | Sesi habis, atau dibuka tanpa HTTPS | Muat ulang halaman lewat `https://` |
| **Access denied for user** | Password database di `.env` salah | Perbaiki `.env`, lalu `php artisan optimize` |
| **Vite manifest not found** | CSS dan JavaScript belum dibangun | `npm ci && npm run build` |
| **npm: Invalid comparator** | Versi npm terlalu lama | `sudo npm install -g npm@11 && hash -r` |
| **Perubahan .env tidak berpengaruh** | Masih memakai cache lama | `php artisan optimize` lalu `php artisan queue:restart` |
| **Email atau WA otomatis tidak terkirim** | Queue mati atau tugas gagal | `sudo supervisorctl status`, `php artisan queue:failed` |
| **Certbot gagal** | DNS belum mengarah atau port 80 tertutup | Periksa Tahap 2 dan 3.5 |
| **Tidak bisa SSH** | Kunci salah atau IP diblokir | Masuk lewat **Console** di dashboard penyedia |
| **Disk penuh** | Log atau backup menumpuk | `sudo du -xh / --max-depth=2 \| sort -h \| tail` |

---

## G. Istilah

| Istilah | Arti |
|---|---|
| **VPS** | Server sewaan dengan jatah sumber daya sendiri dan kendali penuh |
| **Deployment** | Proses memasang aplikasi ke server sampai bisa dipakai |
| **Root** | User tertinggi di server. Bisa juga berarti folder utama aplikasi |
| **SSH** | Cara aman mengendalikan server dari laptop |
| **Kunci SSH** | Pasangan file pengganti password. Yang `.pub` boleh dibagikan, pasangannya rahasia |
| **DNS** | Buku alamat yang menghubungkan domain ke IP |
| **Firewall** | Penyaring yang menentukan pintu (port) mana yang terbuka |
| **Repository** | Tempat penyimpanan kode beserta riwayat perubahannya |
| **Migration** | Perintah Laravel untuk membuat atau mengubah tabel |
| **Seeder** | Pengisi data awal ke database |
| **Queue** | Antrean tugas di belakang layar, misalnya kirim WA |
| **Scheduler** | Penjalan tugas terjadwal, misalnya laporan harian |
| **SSL/HTTPS** | Enkripsi antara browser dan server |
| **Snapshot** | Salinan seluruh isi VPS pada satu waktu |
| **Rollback** | Mengembalikan aplikasi ke versi sebelumnya |
| **Mode perawatan** | Halaman sementara saat aplikasi sedang diperbarui |

## Referensi

- [Laravel: Deployment](https://laravel.com/docs/deployment)
- [Laravel: Queues](https://laravel.com/docs/queues)
- [Laravel: Task Scheduling](https://laravel.com/docs/scheduling)
