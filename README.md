# KOREKSI LJK OTOMATIS — Revisi pembacaan

Pembuat: **Achmad Harun Arrosyid, S.Pd - SMP Negeri 3 Larangan**

## Isi revisi
- Memperbaiki koordinat ROI berdasarkan PDF `template/LJk(3).pdf` (595 × 842 pt). Koordinat lama memang salah posisi.
- Membaca foto dengan registrasi terhadap gambar template referensi (`template-reference.png`), lalu menghitung perbedaan tinta tambahan di dalam area pilihan. Ini membantu menghindari salah baca huruf A/B/C/D dan B/S yang sudah tercetak.
- Deteksi empat marker sudut otomatis sebagai upaya awal.
- Kalibrasi empat sudut manual sebagai fallback jika marker otomatis gagal.
- Transformasi perspektif ke kanvas template 595 × 842.
- ROI terpisah untuk PG tunggal 1–19, PG kompleks 20–24, dan B/S a,b,c nomor 25–30.
- Overlay hasil deteksi, status kosong/ganda/periksa, edit hasil sebelum simpan.
- Kamera belakang, senter ON/OFF jika perangkat/browser mendukung torch.
- Service worker dengan cache build baru.

## Cara menjalankan
1. Ekstrak ZIP.
2. Unggah **seluruh isi folder** ini ke root repositori GitHub Pages.
3. Aktifkan GitHub Pages pada branch/folder yang sesuai.
4. Buka melalui HTTPS. Izinkan akses kamera.
5. Cetak template pada ukuran asli dan jangan mengubah skala/format.

## Cara scan
1. Foto seluruh kertas, termasuk marker hitam di keempat sudut.
2. Tekan **Luruskan & Baca Jawaban**.
3. Jika marker otomatis tidak ditemukan, tekan **Atur 4 sudut manual**, lalu ketuk marker sudut kiri atas, kanan atas, kanan bawah, kiri bawah pada foto.
4. Periksa overlay dan semua jawaban. Status **Periksa** wajib diperiksa manual.
5. Isi identitas, atur kunci jawaban, lalu simpan hasil.

## Batasan yang harus diketahui
- Deteksi marker otomatis adalah pendekatan berbasis komponen hitam dan dapat gagal jika marker terpotong, tertutup, blur, terlalu kecil, atau latar belakang sangat ramai.
- Registrasi template dan pembacaan silang adalah algoritme heuristik berbasis selisih gambar. Hasil dapat dipengaruhi perubahan skala cetak, printer, jenis kertas, ketebalan tinta, bayangan, blur, kompresi foto, serta pergeseran/rotasi yang tidak terkoreksi sempurna.
- Empat titik manual dapat membantu koreksi perspektif tetapi bukan jaminan kalibrasi sub-piksel.
- **Belum ada dataset uji berlabel dan belum ada angka akurasi yang tervalidasi.** Jangan gunakan hasil mentah sebagai nilai resmi tanpa pemeriksaan guru.
- Pengolahan foto dilakukan di browser pada perangkat; aplikasi ini tidak mengunggah foto ke server.

## Uji yang disarankan sebelum penggunaan
Siapkan setidaknya 30–50 lembar yang sudah diberi kunci jawaban acuan, mencakup silang tipis/tebal, kecil/besar, miring, tidak simetris, kosong, ganda, beberapa pilihan kompleks, dan B/S. Catat confusion matrix per tipe soal dan perbaiki ROI/ambang hanya berdasarkan hasil uji tersebut.

## Struktur
- `index.html`, `style.css`, `app.js`
- `template/LJk(3).pdf` — PDF acuan
- `template-reference.png` — raster acuan dari PDF 595 × 842
- `manifest.webmanifest`, `sw.js`, `icons/`
