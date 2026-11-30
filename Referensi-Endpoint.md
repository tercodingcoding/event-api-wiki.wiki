## Ringkasan endpoint

| Method | Path | Fungsi | Respons |
| --- | --- | --- | --- |
| GET | `/api/events` | Membaca daftar event | 200 |
| POST | `/api/events` | Membuat event | 201, 422 |
| GET | `/api/events/{event}` | Membaca detail event | 200, 404 |

Base URL lokal `http://127.0.0.1:8000`. Semua request memakai `Accept: application/json`. Tambahkan `Content-Type: application/json` untuk POST. Lihat [Mulai Cepat](https://github.com/tercodingcoding/event-api-wiki/wiki/Mulai-Cepat) untuk langkah Postman.

## GET /api/events

Tidak ada parameter dan tidak perlu body.

Request `GET http://127.0.0.1:8000/api/events`.

### 200 OK

Contoh sesudah satu event berhasil dibuat. Jika belum ada event, `data` berisi array kosong.

```json
{
  "data": [
    {
      "id": 1,
      "title": "Workshop REST API",
      "start_date": "2026-12-07",
      "capacity": 40
    }
  ]
}
```

## POST /api/events

### Field JSON

| Field | Tipe | Wajib | Aturan | Contoh |
| --- | --- | --- | --- | --- |
| `title` | string | Ya | 1–120 karakter | Workshop REST API |
| `start_date` | string | Ya | Tanggal valid, YYYY-MM-DD | 2026-12-07 |
| `capacity` | integer | Ya | 1 sampai 10.000 | 40 |

### Contoh request

Kirim `POST http://127.0.0.1:8000/api/events` dengan body JSON berikut.

```json
{
  "title": "Workshop REST API",
  "start_date": "2026-12-07",
  "capacity": 40
}
```

### 201 Created

```json
{
  "data": {
    "id": 1,
    "title": "Workshop REST API",
    "start_date": "2026-12-07",
    "capacity": 40
  }
}
```

Simpan `data.id` aktual untuk request detail. Di bawah, angka 1 hanya contoh.

### 422 Unprocessable Content

Untuk mengulang error ini, kirim payload yang sama dengan `capacity: 0`. Perbaiki kapasitas ke bilangan bulat antara 1 dan 10.000.

```json
{
  "message": "The capacity field must be at least 1.",
  "errors": {
    "capacity": [
      "The capacity field must be at least 1."
    ]
  }
}
```

## GET /api/events/{event}

Isi parameter path `event` dengan ID event yang ada. Request ini tidak perlu body.

Contoh `GET http://127.0.0.1:8000/api/events/1`.

### 200 OK

```json
{
  "data": {
    "id": 1,
    "title": "Workshop REST API",
    "start_date": "2026-12-07",
    "capacity": 40
  }
}
```

### 404 Not Found

Kirim request detail dengan ID yang dipastikan belum ada, misalnya 999999. Ambil ID yang valid dari daftar event atau respons POST, lalu coba lagi.

```json
{
  "message": "No query results for model [App\\Models\\Event] 999999"
}
```

[Kembali ke Home](https://github.com/tercodingcoding/event-api-wiki/wiki)