# ImbasKomp YOLO: cara guna

## Isi folder
- `web/`: halaman pengesan YOLO. Salin keseluruhan folder ini ke repositori GitHub ImbasKomp (contohnya sebagai folder `yolo/`).
  - `index.html`: halaman (kamera + muat naik gambar, dengan pilihan model v2 atau v3)
  - `model.onnx`: model v2 (12 MB) untuk mod tanpa internet. `model.json` ialah salinan sandaran yang sama.
  - `ort.min.js`, `ort-wasm-simd-threaded.wasm`, `ort-wasm-simd-threaded.mjs`: enjin untuk menjalankan model v2 dalam pelayar
- `model_v2_final.pt`: model v2 asal (PyTorch)
- `CATATAN_PRA_HACKATHON.md`: rekod pra-hackathon, penggunaan AI, keputusan ujian v1/v2/v3 dan kredit set data
- `confusion_matrix_v2.png`: matriks kekeliruan v2

## Pasang di GitHub Pages
1. Muat naik folder `web/` ke repositori `rekabentuk_elektronik`, dan namakannya `yolo`.
2. Buka `https://wanjer266.github.io/rekabentuk_elektronik/yolo/`.

## Dua pilihan model dalam halaman
| | v2 dalam pelayar | v3 Roboflow |
|---|---|---|
| Internet | Tidak perlu | Perlu |
| Kamera | Mengesan secara langsung | Tekan "Imbas sekarang" untuk setiap imbasan |
| Kos | Percuma | Kredit Roboflow (0.125 kredit untuk 1,000 imbasan) |
| Kekuatan | Servo, motor AT, ultrasonik | Lebih baik untuk perintang dan LED |

## Guna v3 Roboflow (sekali sahaja bagi setiap komputer)
1. Di Roboflow, buka **Settings → API Keys** dan salin **Private API Key**.
2. Di halaman ImbasKomp YOLO, pilih **v3 Roboflow**, tampal kunci dalam kotak, dan klik **Simpan di komputer ini**.
3. Kunci disimpan dalam pelayar komputer itu sahaja, bukan dalam kod GitHub.

Amaran:
- Jangan sesekali letak kunci dalam fail di GitHub.
- Jangan simpan kunci di komputer yang digunakan murid tanpa pengawasan. Sesiapa yang menggunakan pelayar itu boleh menggunakan kunci tersebut.
- Selepas kelas, klik **Urus kunci API → Padam kunci**.
- Kalau kunci terdedah, buat kunci baharu di Roboflow (Settings → API Keys → Revoke).

## Had model (beritahu murid)
- Gunakan satu atau dua komponen sahaja dalam gambar, latar kosong, cahaya terang dan kamera yang dekat.
- Sahkan jawapan dengan guru.
