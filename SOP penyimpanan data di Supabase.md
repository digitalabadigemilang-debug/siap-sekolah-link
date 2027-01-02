# SOP penyimpanan data di Supabase

Jan 2, 2027 · @Dibgi\_Jakarta

## Inti SOP: tiga tempat menyimpan data

Supabase menyimpan data di tiga tempat, dan setiap jenis data punya tempatnya sendiri:

- **Database** untuk data berbentuk baris dan kolom, misalnya nama siswa, NIS, kelas, dan pembayaran.
- **Storage** untuk file, misalnya foto, PDF rapor, dan scan dokumen. Lokasi filenya dicatat di Database.
- **Auth** untuk akun login. Email dan password pengguna tidak disimpan di tabel buatan sendiri.

Urutan kerjanya: buat project, rancang tabel, buat tabel beserta aturan aksesnya, daftarkan petugas, isi data, simpan file, periksa hasil, lalu cadangkan. Contoh di SOP ini memakai tabel `siswa`. Ganti nama tabel dan kolomnya untuk kebutuhan lain.

## Fitur Supabase dalam penyimpanan data

Enam fitur pertama di tabel ini wajib dipahami sebelum menyimpan data. Sisanya dipakai bila dibutuhkan.

| Fitur | Fungsi | Contoh pemakaian |
| --- | --- | --- |
| Database (PostgreSQL) | Menyimpan data dalam tabel yang bisa saling terhubung | Tabel siswa, kelas, pembayaran |
| Table Editor | Melihat, menambah, mengubah, dan mengimpor data dengan tampilan mirip Excel | Menambah satu siswa, impor CSV |
| SQL Editor | Menjalankan perintah SQL untuk membuat tabel dan mengolah banyak data | Membuat tabel `siswa` di tahap 3 |
| Storage | Menyimpan file di dalam wadah bernama bucket | Foto siswa, PDF rapor |
| Authentication | Mengelola akun dan login pengguna | Akun petugas TU |
| Row Level Security (RLS) | Menentukan siapa boleh melihat atau mengubah baris data | Hanya petugas terdaftar yang bisa membuka data siswa |
| Data API | Jalur aplikasi untuk membaca dan menyimpan data | Form di aplikasi web menyimpan ke tabel |
| Edge Functions | Menjalankan kode di server, tempat aman untuk kunci rahasia | Mengirim notifikasi WhatsApp |
| Realtime | Mengirim perubahan data ke layar tanpa muat ulang | Papan absensi langsung |
| Backups | Mengembalikan isi database ke waktu sebelumnya | Data terhapus karena salah perintah |
| Advisors dan Logs | Menunjukkan celah keamanan dan catatan kesalahan | Menemukan tabel tanpa RLS |

### Istilah yang sering muncul

- **Project**: satu paket lengkap berisi database, Storage, dan Auth untuk satu aplikasi.
- **Primary key**: kolom penanda unik setiap baris, biasanya `id`.
- **Policy**: satu aturan akses di dalam RLS.
- **Publishable key** (`sb_publishable_...`): kunci yang aman dipasang di aplikasi, karena tetap tunduk pada RLS.
- **Secret key** (`sb_secret_...`): kunci yang melewati RLS. Hanya untuk server, tidak pernah untuk aplikasi atau chat.

Kunci lama `anon` dan `service_role` masih berfungsi, tetapi [dihentikan bertahap mulai awal 2027](https://supabase.com/docs/guides/api/api-keys.md). Gunakan kunci baru untuk project baru.

### Batas paket Free dan Pro

| Batas | Free | Pro |
| --- | --- | --- |
| Harga per bulan | US$0 | Mulai US$25 |
| Database per project | 500 MB | 8 GB, lalu US$0,125 per GB |
| Storage | 1 GB | 100 GB, lalu US$0,0213 per GB |
| Ukuran maksimal satu file | 50 MB | 500 GB |
| Pengguna aktif per bulan | 50.000 | 100.000 |
| Cadangan otomatis | Tidak ada | Harian, disimpan 7 hari |
| Jeda otomatis | Setelah 7 hari aktivitas rendah | Tidak dijeda |

Angka dari [halaman harga Supabase](https://supabase.com/pricing), dicek 2 Januari 2027. Untuk data sekolah yang asli, gunakan Pro karena Free tidak punya cadangan otomatis. Free cukup untuk latihan.

## Tahap 1: Buat akun dan project

1. Buka [supabase.com/dashboard](https://supabase.com/dashboard), lalu daftar dengan email kantor atau GitHub.
2. Buat Organization, misalnya nama perusahaan atau sekolah.
3. Klik **New project**. Isi nama yang jelas, misalnya `siap-sekolah-staging`.
4. Buat password database yang kuat, lalu simpan di pengelola password.
5. Pilih region **Southeast Asia (Singapore)** agar dekat dengan pengguna di Indonesia.
6. Biarkan pilihan **Automatically expose new tables** tidak dicentang. Izin akses akan diberikan per tabel di tahap 3.
7. Klik **Create new project** dan tunggu sampai statusnya aktif.

Buat dua project: satu untuk latihan dengan data contoh, satu untuk data asli.

**Selesai bila:** dashboard project terbuka dan password tersimpan di tempat aman.

## Tahap 2: Rancang tabel sebelum membuatnya

1. Tulis satu hal yang dicatat untuk setiap tabel. Siswa dan pembayaran adalah dua tabel berbeda.
2. Tulis kolomnya, lalu tentukan tipe datanya.
3. Tandai kolom yang wajib diisi dan yang tidak boleh ganda.

Rancangan tabel `siswa`:

| Kolom | Tipe | Aturan | Alasan |
| --- | --- | --- | --- |
| id | bigint | Primary key, terisi otomatis | Penanda unik baris |
| nis | text | Wajib, tidak boleh ganda | Tipe teks menjaga angka nol di depan |
| nama | text | Wajib |  |
| kelas | text | Wajib |  |
| tanggal\_lahir | date | Boleh kosong | Format 2010-05-14 |
| wa\_wali | text | Diawali 62 | Siap dipakai untuk tautan WhatsApp |
| foto\_path | text | Boleh kosong | Lokasi file di Storage |
| dibuat\_pada | timestamptz | Terisi otomatis | Waktu data masuk |

**Selesai bila:** setiap kolom punya tipe dan aturan, dan sudah disetujui penanggung jawab data.

## Tahap 3: Buat tabel dan aturan aksesnya

1. Buka **SQL Editor**, lalu buat query baru.
2. Tempel perintah di bawah, lalu klik **Run**.
3. Buka **Table Editor** dan pastikan tabel `petugas` dan `siswa` muncul.

```sql
create table public.petugas (
  user_id uuid primary key references auth.users (id) on delete cascade,
  nama text not null
);

create table public.siswa (
  id bigint generated always as identity primary key,
  nis text not null unique,
  nama text not null,
  kelas text not null,
  tanggal_lahir date,
  wa_wali text check (wa_wali ~ '^62[0-9]{8,13}$'),
  foto_path text,
  dibuat_pada timestamptz not null default now()
);

alter table public.petugas enable row level security;
alter table public.siswa enable row level security;

revoke all on public.petugas, public.siswa from anon, authenticated;
grant select on public.petugas to authenticated;
grant select, insert, update, delete on public.siswa to authenticated;

create policy "petugas melihat dirinya" on public.petugas
  for select to authenticated
  using (user_id = (select auth.uid()));

create policy "petugas mengelola siswa" on public.siswa
  for all to authenticated
  using (exists (select 1 from public.petugas p where p.user_id = (select auth.uid())))
  with check (exists (select 1 from public.petugas p where p.user_id = (select auth.uid())));
```

Perintah ini bekerja dalam tiga lapis. `grant` membuka tabel untuk pengguna yang login, `enable row level security` mengunci semua baris, dan `policy` membukanya hanya untuk orang yang terdaftar di tabel `petugas`.

Tabel juga bisa dibuat lewat **Table Editor**, tombol **New table**. RLS, izin, dan policy tetap harus dipasang setelahnya.

**Selesai bila:** kedua tabel muncul dan tidak ada peringatan RLS di **Advisors**.

## Tahap 4: Daftarkan petugas

1. Buka **Authentication**, lalu **Users**.
2. Klik **Add user**, buat akun dengan email dan password petugas.
3. Jalankan perintah ini di SQL Editor. Ganti emailnya.

```sql
insert into public.petugas (user_id, nama)
select id, 'Petugas TU' from auth.users where email = 'tu@sekolah.sch.id';
```

4. Matikan pendaftaran bebas di pengaturan Authentication bila akun hanya dibuat oleh admin.

**Selesai bila:** tabel `petugas` berisi satu baris untuk setiap petugas. Bila kosong, periksa ejaan emailnya.

## Tahap 5: Simpan data ke tabel

Pilih satu cara sesuai jumlah dan sumber data.

| Cara | Cocok untuk | Dikerjakan di |
| --- | --- | --- |
| A. Isi manual | Beberapa baris | Table Editor |
| B. Impor CSV | Data dari Excel, maksimal 100 MB | Table Editor |
| C. Perintah SQL | Data contoh atau pembaruan massal | SQL Editor |
| D. Dari aplikasi | Pemakaian harian oleh petugas | Aplikasi web |

### Cara A: isi manual

1. Buka **Table Editor**, pilih tabel `siswa`.
2. Klik **Insert**, lalu **Insert row**.
3. Isi `nis`, `nama`, `kelas`, dan kolom lain. Kosongkan `id` dan `dibuat_pada`.
4. Klik **Save**.

### Cara B: impor dari Excel

1. Samakan judul kolom di Excel: `nis`, `nama`, `kelas`, `tanggal_lahir`, `wa_wali`.
2. Ubah format kolom `nis` dan `wa_wali` menjadi Text agar angkanya tidak berubah.
3. Tulis tanggal sebagai `2010-05-14` dan nomor WA sebagai `6281200000001`.
4. Simpan sebagai **CSV UTF-8**.
5. Di tabel `siswa`, klik **Insert**, lalu **Import data from CSV**.
6. Periksa pratinjaunya, lalu lanjutkan impor.

Coba dulu dengan 5 baris. Setelah hasilnya benar, hapus baris uji itu, lalu impor semua data.

### Cara C: perintah SQL

```sql
insert into public.siswa (nis, nama, kelas, tanggal_lahir, wa_wali)
values
  ('2026001', 'Siswa Contoh A', 'X-1', '2010-05-14', '6281200000001'),
  ('2026002', 'Siswa Contoh B', 'X-1', '2010-08-02', '6281200000002')
on conflict (nis) do update
set nama = excluded.nama,
    kelas = excluded.kelas,
    tanggal_lahir = excluded.tanggal_lahir,
    wa_wali = excluded.wa_wali;
```

Bagian `on conflict` membuat perintah aman dijalankan ulang. NIS yang sudah ada diperbarui, bukan digandakan.

### Cara D: dari aplikasi

1. Klik **Connect** di dashboard, lalu salin Project URL dan publishable key.
2. Simpan keduanya sebagai environment variable di aplikasi.
3. Petugas harus login sebelum menyimpan data.

```js
import { createClient } from '@supabase/supabase-js'

const supabase = createClient(SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY)

const login = await supabase.auth.signInWithPassword({ email, password })
if (login.error) throw login.error

const { data, error } = await supabase
  .from('siswa')
  .insert({ nis: '2026003', nama: 'Siswa Contoh C', kelas: 'X-2' })
  .select()

if (error) throw error
```

Selalu periksa `error`. Tanpa itu, aplikasi bisa menampilkan pesan berhasil padahal data ditolak.

**Selesai bila:** jumlah baris di tabel sama dengan jumlah di sumber data.

## Tahap 6: Simpan file di Storage

1. Buka **Storage**, klik **New bucket**, beri nama `dokumen-siswa`.
2. Biarkan **Public** tidak aktif. Bucket publik bisa dibuka siapa saja yang punya alamat filenya.
3. Batasi ukuran dan jenis file bila tersedia, misalnya 5 MB untuk gambar dan PDF.
4. Jalankan policy ini di SQL Editor. Tanpa policy, unggahan dari aplikasi ditolak.

```sql
create policy "petugas mengelola dokumen siswa" on storage.objects
  for all to authenticated
  using (
    bucket_id = 'dokumen-siswa'
    and exists (select 1 from public.petugas p where p.user_id = (select auth.uid()))
  )
  with check (
    bucket_id = 'dokumen-siswa'
    and exists (select 1 from public.petugas p where p.user_id = (select auth.uid()))
  );
```

5. Unggah file ke folder sesuai NIS, lalu catat lokasinya di kolom `foto_path`.

```js
const path = `${nis}/foto.jpg`

const unggah = await supabase.storage
  .from('dokumen-siswa')
  .upload(path, file, { upsert: true, contentType: 'image/jpeg' })
if (unggah.error) throw unggah.error

const simpan = await supabase
  .from('siswa').update({ foto_path: path }).eq('nis', nis).select()
if (simpan.error) throw simpan.error

// Tautan sementara, berlaku 1 jam
const tautan = await supabase.storage
  .from('dokumen-siswa').createSignedUrl(path, 3600)
```

Untuk file di atas 6 MB, Supabase menyarankan [resumable upload](https://supabase.com/docs/guides/storage/uploads/standard-uploads.md).

**Selesai bila:** file terlihat di bucket dan `foto_path` siswa itu terisi.

## Tahap 7: Periksa data yang tersimpan

1. Jalankan perintah ini dan cocokkan jumlahnya dengan sumber data.

```sql
select count(*) as jumlah_siswa,
       count(distinct nis) as nis_unik,
       max(dibuat_pada) as terakhir_masuk
from public.siswa;
```

2. Buka 5 baris acak dan bandingkan dengan dokumen aslinya.
3. Uji akses lewat aplikasi dengan tiga keadaan. Jangan menguji dari Table Editor, karena dashboard berjalan sebagai admin dan melewati RLS.

| Yang membuka | Hasil yang benar |
| --- | --- |
| Tanpa login | Ditolak |
| Login, tidak terdaftar di `petugas` | Data kosong, tidak bisa menyimpan |
| Login sebagai petugas | Semua siswa terlihat, bisa menyimpan |

4. Buka **Advisors** dan selesaikan peringatan keamanan.

**Selesai bila:** jumlah cocok dan ketiga uji akses memberi hasil yang benar.

## Tahap 8: Cadangkan dan rawat data

| Waktu | Yang dikerjakan |
| --- | --- |
| Setiap minggu | Ekspor tabel penting ke CSV, simpan di luar Supabase. Wajib untuk paket Free |
| Setiap minggu | Periksa Advisors dan Logs |
| Setiap bulan | Periksa pemakaian database dan Storage di halaman Usage |
| Setiap bulan | Hapus petugas yang sudah tidak bertugas dari tabel `petugas` |
| Setiap semester | Latihan memulihkan cadangan di project latihan |

Di paket Pro, pulihkan data lewat **Database**, lalu **Backups**. Project tidak bisa dipakai selama pemulihan.

> ⚠️ Cadangan database [tidak memuat file di Storage](https://supabase.com/docs/guides/platform/backups.md). Salin foto dan dokumen secara terpisah.

Project Free yang dijeda bisa [diaktifkan lagi sampai 1 tahun](https://supabase.com/docs/guides/platform/free-project-pausing.md) lewat tombol **Resume project**.

### Larangan

- Jangan memasang secret key atau `service_role` di aplikasi, GitHub, atau chat.
- Jangan mematikan RLS untuk mengatasi error. Perbaiki policy-nya.
- Jangan menjalankan `delete` atau `update` tanpa `where`.
- Jangan memakai data siswa asli di project latihan.

## Masalah yang sering terjadi

| Pesan atau gejala | Penyebab | Perbaikan |
| --- | --- | --- |
| `permission denied for table siswa` | Belum login, atau izin tabel belum diberikan | Login dulu, lalu periksa perintah `grant` di tahap 3 |
| `new row violates row-level security policy` | Akun belum terdaftar di `petugas` | Ulangi tahap 4 |
| Data kosong tanpa error | RLS menyembunyikan baris | Periksa akun di tabel `petugas` |
| `duplicate key value violates unique constraint` | NIS sudah ada | Perbarui baris lama, atau pakai cara C |
| `violates check constraint "siswa_wa_wali_check"` | Nomor WA tidak diawali 62 atau memuat spasi | Ubah 0812... menjadi 62812... |
| Impor CSV masuk ke satu kolom | File memakai titik koma sebagai pemisah | Simpan ulang dengan pemisah koma |
| `The resource already exists` | File dengan nama sama sudah ada | Pakai `upsert: true` atau nama lain |
| Project tidak merespons | Project Free dijeda | Klik **Resume project** |

## Daftar periksa

- [ ] Project latihan dan project data asli sudah terpisah
- [ ] Password database tersimpan di pengelola password
- [ ] Rancangan kolom disetujui penanggung jawab data
- [ ] RLS aktif di semua tabel
- [ ] Setiap petugas terdaftar di tabel `petugas`
- [ ] Impor 5 baris uji berhasil sebelum impor penuh
- [ ] Jumlah baris cocok dengan sumber data
- [ ] Bucket dokumen siswa tidak publik
- [ ] Uji tiga keadaan akses lulus
- [ ] Secret key tidak ada di aplikasi atau GitHub
- [ ] Jadwal cadangan database dan file punya penanggung jawab

## Sumber

- [Impor data](https://supabase.com/docs/guides/database/import-data)
- [Izin tabel di Data API](https://supabase.com/changelog/45329-breaking-change-tables-not-exposed-to-data-and-graphql-api-automatically)
- [Kunci API](https://supabase.com/docs/guides/api/api-keys.md)
- [Aturan akses Storage](https://supabase.com/docs/guides/storage/security/access-control.md)
- [Cadangan](https://supabase.com/docs/guides/platform/backups.md)
- [Harga](https://supabase.com/pricing)
