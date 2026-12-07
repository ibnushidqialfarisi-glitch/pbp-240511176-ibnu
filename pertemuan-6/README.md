# LKP 4A — RESTful API Sederhana dengan Express

API CRUD dengan data in-memory (array). Data akan kembali ke kondisi awal setiap server di-restart.

## Menjalankan

```bash
npm install
npm run dev     # development (nodemon)
npm start       # produksi
```

Server berjalan di `http://localhost:3000`.

## Dokumentasi Endpoint

Semua respons berformat JSON dengan field `sukses` (boolean).

| Method | Endpoint         | Deskripsi            | Body (JSON)                         | Status           |
| :----- | :--------------- | :------------------- | :---------------------------------- | :--------------- |
| GET    | `/api/items`     | Ambil semua item     | –                                   | 200              |
| GET    | `/api/items/:id` | Ambil satu item      | –                                   | 200, 404         |
| POST   | `/api/items`     | Tambah item          | `{ "nama": "...", "harga": 1000 }`  | 201, 400         |
| PUT    | `/api/items/:id` | Ubah item (parsial)  | `{ "nama"?: "...", "harga"?: 1000 }`| 200, 404         |
| DELETE | `/api/items/:id` | Hapus item           | –                                   | 200, 404         |

### Contoh

```bash
curl http://localhost:3000/api/items

curl -X POST http://localhost:3000/api/items \
  -H "Content-Type: application/json" \
  -d '{"nama":"Keyboard","harga":300000}'

curl -X PUT http://localhost:3000/api/items/1 \
  -H "Content-Type: application/json" \
  -d '{"harga":7500000}'

curl -X DELETE http://localhost:3000/api/items/2
```

### Contoh respons

```json
{ "sukses": true, "data": { "id": 3, "nama": "Keyboard", "harga": 300000 } }
```

```json
{ "sukses": false, "pesan": "Item tidak ditemukan" }
```

## Pengujian Postman

Letakkan 5 screenshot (GET all, GET by id, POST, PUT, DELETE) di folder `screenshots/`.
