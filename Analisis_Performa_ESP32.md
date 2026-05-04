# Analisis Performa ESP32: EKF dan Transmisi IoT

Berdasarkan pengujian sistem yang mengintegrasikan algoritma *Extended Kalman Filter* (EKF) dan transmisi data *Internet of Things* (IoT) menggunakan Firebase, berikut adalah hasil analisis performa mikrokontroler ESP32 untuk menjawab rumusan masalah skripsi.

## 1. Utilisasi Memori Flash (Program Memory)
Besarnya algoritma matriks EKF yang disertai library konektivitas WiFi dan Firebase memberikan dampak signifikan terhadap memori Flash ESP32. 
Berdasarkan log kompilasi sistem:

| Konfigurasi Partisi | Kapasitas Total | Memori Terpakai | Persentase | Status Kompilasi |
| :--- | :---: | :---: | :---: | :---: |
| Default (Bawaan) | 1.310.720 Bytes | 1.499.489 Bytes | 114.4% | ❌ Gagal (*Overload*) |
| `huge_app.csv` | 3.145.728 Bytes | 1.499.489 Bytes | 47.7% | ✅ Berhasil |

* **Solusi & Utilisasi Final:** Masalah *overload* berhasil diatasi dengan memodifikasi alokasi partisi sistem menjadi `huge_app.csv` (menyediakan ruang aplikasi sebesar ~3 MB). Dengan konfigurasi ini, utilisasi memori Flash mencapai **47.7%** dari total ruang partisi aplikasi. Hal ini menunjukkan bahwa algoritma EKF dan IoT cukup berat secara ukuran statik, namun ESP32 masih memiliki sisa ruang penyimpanan yang sangat memadai (lebih dari 50%).

![Grafik Utilisasi Statik Memori ESP32](grafik_pie_memori.png)

## 2. Utilisasi Memori SRAM (Data Memori / Heap)
SRAM digunakan untuk menyimpan variabel secara statik dan alokasi memori dinamis (Heap) selama ESP32 beroperasi.

| Kondisi Operasional | Alokasi Memori Terpakai | Persentase Utilisasi | Keterangan |
| :--- | :---: | :---: | :--- |
| Statik (Kompilasi) | 57.168 Bytes | 17.40% | Variabel global & *library* |
| Dinamik (EKF Normal) | ~137.724 Bytes | ~43.53% | Alokasi operasional stabil |
| Dinamik (Transmisi IoT) | ~139.748 Bytes | ~44.17% | Terjadi *spike* saat kirim payload Firebase |

* Analisis pada Serial Monitor menunjukkan performa Heap Memory yang stabil namun responsif terhadap proses *background*. Saat terjadi *event* transmisi data IoT (Firebase) setiap 60 detik atau kondisi darurat, terjadi lonjakan utilisasi SRAM sebesar **~0.64% hingga 1.0%**. Lonjakan (*spike*) ini disebabkan oleh alokasi memori dinamis *buffer* jaringan yang dibutuhkan untuk mengonstruksi payload dan mengirimkan paket HTTP/HTTPS ke *server* cloud Firebase.

![Grafik Dinamika Utilisasi SRAM (Heap) ESP32](grafik_sram.png)

## 3. Beban Prosesor (CPU Load) dan Waktu Eksekusi
Mikrokontroler ESP32 memiliki prosesor *dual-core* dengan kapabilitas 240MHz. Algoritma EKF melibatkan operasi perkalian dan inversi matriks titik kambang (*floating-point*) yang membebani komputasi secara intensif.

| Parameter Kinerja | Nilai Rata-rata | Analisis Kestabilan |
| :--- | :---: | :--- |
| Waktu Eksekusi (*Execution Time*) | ~516 ms per *loop* | Berjalan konstan, kebutuhan *real-time* terpenuhi |
| Beban CPU (*CPU Load*) | ~51.5% | Beban optimal, tidak menyebabkan *bottleneck* atau *freeze* |

* Angka utilisasi ~51% ini mengindikasikan kinerja ESP32 bekerja secara optimal tanpa terjadi kondisi macet (*freeze/hang*). Meskipun secara bersamaan terjadi transmisi IoT, tidak diamati adanya interupsi signifikan yang menyebabkan eksekusi algoritma *delay* drastis (hanya fluktuasi minor ~1-2%).

![Grafik Beban CPU Load ESP32](grafik_cpu.png)

---

### Kesimpulan Jawaban Rumusan Masalah
Eksekusi algoritma EKF bersamaan dengan transmisi IoT memakan memori **Flash statik sebesar ~1.49 MB (47.7%** pada partisi `huge_app`). Penggunaan memori dinamis **(SRAM) berkisar di 43.53% (~137 KB)** secara normal dan melonjak tipis hingga **44.17% (~139 KB) saat terjadinya transmisi data payload Firebase**. Beban komputasi prosesor (**CPU Load**) untuk keseluruhan sistem berada di titik keseimbangan sekitar **51.5%** dengan *execution time* rata-rata **516 ms**. Hal ini membuktikan bahwa ESP32 sangat *capable* (mampu) dan stabil dalam mengeksekusi filter estimasi matematis yang berat sekaligus bertindak sebagai *node* IoT *real-time*.
