# REDDITH Regression Test Suite

![Regression Test Suite](https://github.com/IMAM-30/reddith/actions/workflows/test.yml/badge.svg)

## Identitas Kelompok

- Muhammad Raihan Thoriq (231011094)
- Ahmad Fahreza Bachtiar (231011111)
- Program Studi: Ilmu Komputer
- Judul Proyek: REDDITH: Mading Digital dan Forum Diskusi Mahasiswa Institut Teknologi Bacharuddin Jusuf Habibie

## Ringkasan

Pengujian ini menerapkan regression test suite pada REST API REDDITH menggunakan Jest dan Supertest. Objek uji utama adalah endpoint post karena modul tersebut merepresentasikan fungsi CRUD forum diskusi: melihat daftar post, melihat detail post, membuat post, memperbarui post, dan menghapus post.

Endpoint yang diuji:

- `GET /api/posts`
- `GET /api/posts/:id`
- `POST /api/posts`
- `PUT /api/posts/:id`
- `DELETE /api/posts/:id`

## Cara Menjalankan Test

```bash
cd reddith/backend-node
npm install
npm test
npm test -- --coverage
```

## Hasil Pengujian

Hasil terakhir:

- Test suite: 1 passed
- Test case: 19 passed
- Line coverage: 89.51%
- Branch coverage: 81.44%
- Statement coverage: 87.68%
- Function coverage: 93.33%

Bukti hasil disimpan pada:

- `Pengujian/artifacts/coverage-output.txt`
- `Pengujian/artifacts/coverage-summary.png`

## Demonstrasi Regresi

Contoh regresi yang disimulasikan adalah melemahkan validasi title pada `POST /api/posts` atau `PUT /api/posts/:id`. Jika validasi title kosong dihapus, test berikut akan gagal:

- `POST /api/posts menolak request tanpa title`
- `PUT /api/posts/:id menolak title kosong agar validasi tidak regresi`

Kedua test ini menjadi safety net agar perubahan kode tidak membuat post tanpa judul lolos ke sistem.

## CI/CD

Workflow GitHub Actions berada di:

- `reddith/.github/workflows/test.yml`
- Salinan dokumentasi: `Pengujian/ci/test.yml`

Workflow berjalan pada `push` dan `pull_request` ke branch `main`, `master`, atau `develop`, lalu menjalankan `npm ci` dan `npm test -- --coverage` di folder `backend-node`.
