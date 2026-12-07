# LKP 4B — REST API Express + MongoDB Atlas

API CRUD untuk entitas `Item` dengan penyimpanan permanen di MongoDB (Mongoose).

## Setup

1. Buat cluster gratis (M0) di MongoDB Atlas, buat database user, dan whitelist IP (`0.0.0.0/0` hanya untuk development).
2. Salin `.env.example` menjadi `.env`, lalu isi `MONGODB_URI` dengan connection string Anda.
3. Install dan jalankan:

```bash
npm install
npm run dev     # development (nodemon)
npm start       # produksi
```

> `.env` sudah masuk `.gitignore` — **jangan di-commit**.

## Struktur

```
lpk-4b/
├── server.js          # entry point, koneksi MongoDB
├── models/Item.js     # schema + validasi
└── routes/items.js    # endpoint CRUD
```

## Model Item

| Field      | Tipe   | Aturan                      |
| :--------- | :----- | :-------------------------- |
| nama       | String | wajib                       |
| harga      | Number | wajib, minimal 0            |
| kategori   | String | default `"umum"`            |
| createdAt  | Date   | otomatis (timestamps)       |
| updatedAt  | Date   | otomatis (timestamps)       |

## Dokumentasi Endpoint

| Method | Endpoint         | Deskripsi        | Status             |
| :----- | :--------------- | :--------------- | :----------------- |
| GET    | `/api/items`     | Semua item (terbaru dulu) | 200, 500  |
| GET    | `/api/items/:id` | Satu item        | 200, 404, 400      |
| POST   | `/api/items`     | Tambah item      | 201, 400           |
| PUT    | `/api/items/:id` | Ubah item        | 200, 404, 400      |
| DELETE | `/api/items/:id` | Hapus item       | 200, 404, 400      |

Contoh body POST:

```json
{ "nama": "Keyboard", "harga": 300000, "kategori": "elektronik" }
```

Contoh respons error validasi (400):

```json
{ "sukses": false, "pesan": "Item validation failed: harga: Harga tidak boleh negatif" }
```

## Pengujian

Ulangi pengujian Postman seperti LKP 4A dan pastikan:

- Data tetap ada setelah server di-restart.
- `_id`, `createdAt`, dan `updatedAt` dibuat otomatis.

Letakkan 5 screenshot Postman + 1 screenshot MongoDB Atlas (collection `items`) di folder `screenshots/`.
