# Artikel Kampus

Aplikasi web sederhana untuk menulis, mencari, dan mengomentari artikel kampus.

- **Database**: Supabase (PostgreSQL), 3 tabel berelasi
- **Backend**: Vercel Serverless Functions (Node.js) di folder `api/`
- **Frontend**: satu halaman HTML di `public/index.html` (tanpa build)

## Arsitektur

```
Browser  ->  /api/* (Vercel Functions)  ->  Supabase PostgreSQL
```

Browser tidak pernah bicara langsung ke database. Semua akses lewat backend, yang memakai
`SUPABASE_SERVICE_ROLE_KEY` yang hanya tersimpan di environment variable Vercel. Row Level
Security di Supabase aktif tanpa policy, jadi kunci publik tidak bisa membaca atau mengubah data.

## Struktur database

```mermaid
erDiagram
    KATEGORI ||--o{ ARTIKEL : "punya banyak"
    ARTIKEL  ||--o{ KOMENTAR : "punya banyak"

    KATEGORI {
        bigint id PK
        text nama UK
    }
    ARTIKEL {
        bigint id PK
        text judul
        text isi
        text penulis
        bigint kategori_id FK
        timestamptz dibuat_pada
    }
    KOMENTAR {
        bigint id PK
        bigint artikel_id FK
        text nama
        text isi
        timestamptz dibuat_pada
    }
```

- `artikel.kategori_id` mengacu ke `kategori.id` (`ON DELETE RESTRICT`: kategori yang masih dipakai tidak bisa dihapus).
- `komentar.artikel_id` mengacu ke `artikel.id` (`ON DELETE CASCADE`: menghapus artikel ikut menghapus komentarnya).
- Skema lengkap: [`supabase/schema.sql`](supabase/schema.sql)

## Endpoint API

| Metode | Alamat | Fungsi |
|---|---|---|
| GET | `/api/kategori` | daftar kategori |
| POST | `/api/kategori` | tambah kategori |
| GET | `/api/artikel?kategori_id=&q=` | daftar artikel, bisa difilter dan dicari |
| GET | `/api/artikel?id=5` | detail artikel beserta komentar (JOIN) |
| POST | `/api/artikel` | tambah artikel |
| PUT | `/api/artikel?id=5` | ubah artikel |
| DELETE | `/api/artikel?id=5` | hapus artikel |
| POST | `/api/komentar` | tambah komentar |
| DELETE | `/api/komentar?id=3` | hapus komentar |

Input divalidasi di server (wajib diisi, batas panjang, id harus angka positif).

## Cara deploy

### 1. Siapkan Supabase
1. Buat akun di supabase.com, lalu **New project**. Simpan password database-nya.
2. Buka **SQL Editor > New query**, tempel seluruh isi `supabase/schema.sql`, klik **Run**.
3. Buka **Project Settings > API**. Catat dua nilai:
   - **Project URL** (bentuknya `https://xxxx.supabase.co`)
   - **service_role key** (atau "secret key" di tampilan baru). Rahasiakan, jangan ditaruh di kode atau di GitHub.

### 2. Upload ke GitHub
```bash
git init
git add .
git commit -m "Artikel Kampus: Supabase + Vercel"
git branch -M main
git remote add origin https://github.com/USERNAME/NAMA-REPO.git
git push -u origin main
```

### 3. Deploy di Vercel
1. Masuk ke vercel.com dengan akun GitHub, klik **Add New > Project**, lalu pilih repository tadi.
2. Framework Preset biarkan **Other**. Jangan ubah pengaturan lain.
3. Buka **Environment Variables**, tambahkan:
   - `SUPABASE_URL` = Project URL dari langkah 1
   - `SUPABASE_SERVICE_ROLE_KEY` = service role key dari langkah 1
4. Klik **Deploy**. Setelah selesai, Vercel memberi alamat seperti `https://nama-repo.vercel.app`.

Kalau mengubah environment variable setelah deploy, lakukan **Redeploy** supaya nilainya terbaca.

## Mencoba di komputer sendiri (opsional)

```bash
npm install
cp .env.example .env     # isi dengan URL dan key Supabase
npx vercel dev
```

Tes otomatis untuk backend (tanpa butuh akun Supabase):

```bash
npm test
```

## Struktur proyek

```
api/            backend (Vercel Functions): artikel, kategori, komentar
public/         frontend (index.html)
supabase/       skema SQL
test/           tes backend
```
