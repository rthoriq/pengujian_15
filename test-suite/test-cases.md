# Daftar Test Case Regression

| No | Endpoint | Skenario | Jenis |
| --- | --- | --- | --- |
| 1 | `GET /api/posts` | Mengembalikan daftar post dengan metadata pagination | Happy path |
| 2 | `GET /api/posts` | Tetap stabil ketika data kosong | Edge case |
| 3 | `GET /api/posts/:id` | Mengembalikan detail post yang ditemukan | Happy path |
| 4 | `GET /api/posts/:id` | Mengembalikan 404 ketika post tidak ditemukan | Error scenario |
| 5 | `GET /api/posts/:id` | Menolak post dari community privat tanpa akses | Error scenario |
| 6 | `GET /api/communities/:slug/posts` | Mengembalikan 404 untuk community tidak ditemukan | Error scenario |
| 7 | `GET /api/communities/:slug/posts` | Mengembalikan daftar post community yang dapat diakses | Happy path |
| 8 | `POST /api/posts` | Membuat post baru dengan input valid | Happy path |
| 9 | `POST /api/posts` | Menolak request tanpa title | Error scenario |
| 10 | `POST /api/posts` | Menolak `community_id` yang tidak valid | Error scenario |
| 11 | `POST /api/posts` | Mengirim notifikasi ketika post dibuat di community | Regression path |
| 12 | `PUT /api/posts/:id` | Memperbarui post milik pengguna | Happy path |
| 13 | `PUT /api/posts/:id` | Menolak update dari bukan pemilik post | Error scenario |
| 14 | `PUT /api/posts/:id` | Mengembalikan 404 ketika post tidak ditemukan | Error scenario |
| 15 | `PUT /api/posts/:id` | Menolak title kosong agar validasi tidak regresi | Regression path |
| 16 | `PUT /api/posts/:id` | Menolak `community_id` yang tidak ditemukan | Error scenario |
| 17 | `DELETE /api/posts/:id` | Menghapus post milik pengguna | Happy path |
| 18 | `DELETE /api/posts/:id` | Mengembalikan 404 ketika post tidak ditemukan | Error scenario |
| 19 | `DELETE /api/posts/:id` | Menolak hapus post milik pengguna lain | Error scenario |

Catatan: jumlah test case melebihi syarat minimal 10 test case. Setiap endpoint utama memiliki minimal dua skenario, mencakup happy path dan error scenario.
