# ImbasKomp AI: Catatan kerja sebelum hackathon

Pasukan: JUST IN (Ketua: Muhammad Ridhwan bin Abd Rahman)
Acara: Global Innovation Hackathon Malaysia 2027 (23–24 Januari 2027)
Catatan ini dibuat untuk memenuhi syarat "terangkan dengan jelas apa yang sudah wujud sebelum hackathon".

## 1. Apa yang sudah wujud sebelum hackathon

| Tarikh | Perkara | Keterangan |
|---|---|---|
| Sebelum Dis 2026 | App web ImbasKomp AI | wanjer266.github.io/rekabentuk_elektronik (Platinum, AIMIX IID 2026). Mengenal satu komponen bagi setiap imbasan. |
| 20 Dis 2026 | Set gambar klasifikasi | 8 kelas, 57–97 gambar setiap kelas, dari carian Google Images, ditapis secara manual. |
| 20 Dis 2026 | Model Teachable Machine | Klasifikasi imej (satu jawapan bagi setiap gambar). |
| 20 Dis 2026 | Model YOLO versi 1 | YOLOv8n, dilatih dengan gambar breadboard sintetik sahaja. |
| 20 Dis 2026 | Model YOLO versi 2 | YOLOv8n, dilatih dengan gambar sebenar (Roboflow Universe) dan gambar sintetik. |
| 20 Dis 2026 | Halaman ujian web | Mengesan beberapa komponen dalam satu gambar dan melukis kotak di sekelilingnya. |

## 2. Di mana AI digunakan, dan bagaimana output disemak

| Kerja | Alat AI | Cara semakan |
|---|---|---|
| Mengumpul dan menapis gambar | Claude (melalui Chrome) | Lembaran semakan visual: setiap gambar dilihat, 159 gambar ditolak (rajah, carta, logo). |
| Label kotak automatik dan potongan komponen | Skrip Python oleh Claude | Lembaran semakan visual; potongan yang salah dibuang secara manual. |
| Penjana breadboard sintetik | Skrip Python oleh Claude | Sampel diperiksa secara visual sebelum latihan. |
| Pemadanan kelas set data Roboflow | Skrip Python oleh Claude | Kotak dilukis semula dan diperiksa secara visual. |
| Latihan model | Ultralytics YOLOv8 | Diuji pada **set ujian bebas** (330 gambar sebenar yang tidak digunakan semasa latihan). |

## 3. Keputusan pengesahan (set ujian bebas: 330 gambar sebenar)

| Model | Data latihan | mAP50 (semua kelas) |
|---|---|---|
| Versi 1 | Sintetik sahaja | 0.134 |
| Versi 2 | Sebenar (2,002) + sintetik (1,000) + produk (201) | 0.505 |

mAP50 versi 2 mengikut komponen (set ujian bebas):

| Komponen | mAP50 | Catatan |
|---|---|---|
| Motor AT | 0.946 | Sangat baik |
| Motor servo | 0.876 | Sangat baik |
| Sensor ultrasonik | 0.877 | Sangat baik |
| LED | 0.393 | Kerap mengesan "LED" di tempat kosong |
| LDR | 0.318 | Sederhana |
| Pembaz | 0.319 | 27% tertukar dengan butang |
| Butang | 0.224 | 43% tidak dikesan langsung |
| Perintang | 0.087 | 84% tidak dikesan; set ujian ada longgokan perintang yang padat |

Matriks kekeliruan: lihat `confusion_matrix_v2.png`.

### Versi 3 (Roboflow, YOLO26 Nano, 640×640)
- Projek awam: https://universe.roboflow.com/wanjes-workspace/imbaskomp (1,359 gambar berlabel; pembahagian 1,013 / 168 / 178)
- Kos latihan: 0.44 kredit Roboflow
- Metrik penuh dan muat turun berat model tidak tersedia pada pelan Public, jadi perbandingan dibuat pada 4 gambar ujian sahaja (had keyakinan 50%):

| Gambar ujian | Sebenar | Versi 2 | Versi 3 |
|---|---|---|---|
| LED + ultrasonik | 10 LED, 1 ultrasonik | 6 LED, 1 ultrasonik | 8 LED, 1 ultrasonik |
| Longgokan perintang | 8 perintang | 0 | 8 |
| Butang + LDR | 2 butang, 2 LDR | 2 butang, 2 LDR | 2 butang, 2 LDR |
| Pembaz + servo | 1 pembaz, 1 servo | 1 pembaz, 1 servo | 1 pembaz, 1 servo |

Petunjuk awal: saiz gambar 640 membantu komponen kecil (perintang, LED). Sampel 4 gambar terlalu kecil untuk membuat kesimpulan; ujian penuh perlukan berat model (pelan Free Tier atau berbayar).

Pengajaran utama: model yang mempunyai bentuk besar dan unik (servo, motor, ultrasonik) dikesan dengan baik. Komponen kecil dan nipis (perintang, LED, butang) masih lemah pada resolusi 416 piksel. Langkah seterusnya: latih pada resolusi 640 (perlukan GPU) dan tambah gambar makmal sekolah sendiri yang dilabel.

Pengajaran kedua: model yang dilatih dengan gambar sintetik sahaja kelihatan bagus pada data sintetik (mAP50 0.875) tetapi gagal pada gambar sebenar (0.134). Ini ialah contoh jelas "jurang simulasi ke dunia sebenar".

## 4. Kerja baharu yang dirancang semasa hackathon

- Hari 1: tutor AI (BM) dalam ImbasKomp.
- Hari 2: kajian kegagalan dan pengesahan model. Contohnya, kumpul gambar breadboard makmal sekolah, uji model versi 2, catat kes gagal (komponen kecil, cahaya malap, komponen bertindih), dan cadangkan pembaikan.

## 5. Sumber data dan lesen (wajib diberi kredit)

- "Our IoT Augmented Dataset", FA23AI02 ObjDetection 2, Roboflow Universe, 2023. Lesen CC BY 4.0. https://universe.roboflow.com/fa23ai02-objdetection-2/our-iot-augmented
- "Motor_recognition Dataset", Esteban Quintero Gómez, Roboflow Universe, 2024. Lesen CC BY 4.0. https://universe.roboflow.com/esteban-quintero-gmez/motor_recognition
- Gambar produk dari carian Google Images: hak cipta milik pemilik asal (kebanyakannya kedai komponen). Digunakan untuk latihan model sahaja dan tidak diterbitkan semula. Sumber setiap gambar tidak direkodkan, jadi untuk penerbitan, lebih selamat menggantikannya dengan gambar sendiri.

## 6. Perisian dan lesen

- Ultralytics YOLOv8: lesen AGPL-3.0. Kod projek yang menggunakannya secara terbuka perlu dikongsi secara terbuka juga (repositori GitHub awam memenuhi syarat ini).
- onnxruntime-web: lesen MIT.
