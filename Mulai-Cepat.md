## Akses API

| Pengaturan | Nilai saat demo |
| --- | --- |
| Base URL | `http://127.0.0.1:8000` |
| Autentikasi | Tanpa token pada API contoh |
| Header respons | `Accept: application/json` |
| Header tambahan untuk POST JSON | `Content-Type: application/json` |

Gunakan alamat lokal di atas jika API Event sudah berjalan pada komputer yang menjalankan Postman. Jika dosen memakai alamat berbeda, ganti base URL sesuai alamat demo.

## Request pertama di Postman

1. Pilih metode **GET**.
2. Masukkan `http://127.0.0.1:8000/api/events`.
3. Tambahkan header `Accept: application/json` dan klik **Send**.
4. Cek status **200 OK**. Pada database latihan yang kosong, body berupa `{"data":[]}`.

### Alternatif dengan cURL

```bash
curl -i -H 'Accept: application/json' http://127.0.0.1:8000/api/events
```

## Langkah selanjutnya

Buat satu event lewat POST. Pakai `data.id` dari respons POST untuk meminta detail event. Lihat [Referensi Endpoint](https://github.com/tercodingcoding/event-api-wiki/wiki/Referensi-Endpoint) untuk payload dan contoh respons.

[Kembali ke Home](https://github.com/tercodingcoding/event-api-wiki/wiki)