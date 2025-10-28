# UTS Manajemen Basis Data - Muhammad Hafiz (NIM 123705137)

## Deskripsi
Proyek ini menggunakan Docker untuk menjalankan PostgreSQL dan PGAdmin.
Konfigurasi otomatis membuat schema `salam`, tabel `mahasiswas`, dan beberapa role user.

## Port
- PostgreSQL: 22137
- PGAdmin: 44137

## Default Login
- PostgreSQL user: postgres / ifunggul
- PGAdmin: admin@kampus.ac.id / admin123

## Struktur
- `init-scripts/create_schema.sql`
- `init-scripts/create_roles.sql`

## Cara Menjalankan
1. Pastikan Docker aktif.
2. Jalankan:
   ```bash
   docker-compose up -d
