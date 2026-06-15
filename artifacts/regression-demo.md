# Demonstrasi Skenario Regresi

## Perubahan yang Disimulasikan

Regresi disimulasikan pada validasi judul post. Dalam kondisi benar, backend harus menolak post yang dibuat atau diperbarui tanpa `title`.

Contoh perubahan yang menyebabkan regresi:

```js
// Sebelum, aman
if (!title) {
  return res.status(422).json({
    message: 'The given data was invalid.',
    errors: { title: ['Title required.'] },
  });
}

// Setelah diubah secara keliru
// Validasi title dihapus, sehingga title kosong dapat masuk.
```

## Test yang Mendeteksi Regresi

- `POST /api/posts menolak request tanpa title`
- `PUT /api/posts/:id menolak title kosong agar validasi tidak regresi`

## Hasil yang Diharapkan

Ketika validasi dihapus, test akan gagal karena response yang diharapkan adalah `422`, bukan response sukses. Setelah validasi dikembalikan, semua test kembali lulus.

## Kesimpulan

Regression test suite ini melindungi fungsi inti CRUD post agar perubahan kecil pada validasi tidak membuat data tidak valid tersimpan di sistem REDDITH.
