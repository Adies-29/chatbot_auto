# Rancangan Chatbot RAG Spesifikasi Mobil

Dokumen pendamping untuk `spesifikasi_mobil.md`. Tujuannya: chatbot bisa menjawab pertanyaan spesifikasi mobil (contoh: "mobil saya pakai bahan bakar apa?") berdasarkan dokumen tersebut, tanpa mengarang.

## 1. Basis Pengetahuan

- File: `spesifikasi_mobil.md` — 15 entri mobil, satu H1 per mobil.
- Setiap mobil punya 4 bagian H2: Identitas Mobil, Spesifikasi Teknis (termasuk Jenis Bahan Bakar & Rekomendasi BBM), Fitur Teknis Relevan untuk Indonesia, Sumber Data.
- Tiap heading H2 sudah memuat nama mobil, contoh: `## 2. Spesifikasi Teknis — Toyota Avanza 1.3 G MT (2013)`.
- Glosarium istilah teknis ada satu kali di akhir dokumen (`# Glosarium Istilah Teknis`, 43 istilah).

## 2. Cara Memecah Dokumen (Chunking)

- Pecah per bagian H2 (satu chunk = satu tabel/bagian dari satu mobil). Estimasi: 15 mobil x 4 bagian = 60 chunk + 1 chunk glosarium.
- Pertahankan baris header tabel di tiap chunk; kalau tabel terpaksa dipecah, ulangi header tabel.
- Simpan metadata tiap chunk: `merek`, `model`, `tahun`, `varian`, `jenis_bahan_bakar`, `transmisi`, `bagian` (identitas/spesifikasi/fitur/sumber). Metadata diambil dari bagian Identitas Mobil.
- Chunk glosarium dipakai untuk pertanyaan istilah ("apa itu DOHC?", "apa itu RON?").

## 3. Alur Chatbot

1. **Terima pertanyaan + riwayat percakapan.**
2. **Kenali mobil yang dimaksud.**
   - Jika pengguna menyebut model/tahun/varian (mis. "Avanza 2013"), pakai itu.
   - Jika pengguna bilang "mobil saya" tanpa menyebut model dan belum ada di sesi, tanya balik dulu: "Mobil kamu merek dan model apa, tahun berapa?" Jangan menebak.
   - Setelah disebut, simpan pilihan mobil di sesi agar pertanyaan lanjutan tidak perlu menyebut model lagi.
3. **Ambil data (retrieval).**
   - Cari dengan campuran kata kunci + vektor (hybrid search), dibatasi filter metadata mobil yang dimaksud.
   - Ambil 3–5 chunk teratas; utamakan bagian Spesifikasi Teknis untuk pertanyaan angka/spesifikasi.
   - Jika pertanyaan tentang istilah, ikut sertakan chunk Glosarium.
4. **Susun jawaban (generation).**
   - Jawab hanya berdasarkan chunk yang diambil. Jika informasinya tidak ada di dokumen, katakan terus terang bahwa datanya tidak ada di dokumen.
   - Sebutkan mobil yang dijawab (merek, model, varian, tahun) supaya pengguna tahu asumsinya.
   - Bahasa Indonesia, ringkas, satuan ikut disebut (km/liter, liter, mm).
   - Sertakan sumber singkat: nama mobil + bagian dokumen.
5. **Contoh jawaban.**
   - Pertanyaan: "Mobil saya Avanza 2013 pakai bahan bakar apa?"
   - Jawaban: "Toyota Avanza 1.3 G MT (2013) menggunakan bensin. Minimal RON 90 (Pertalite), dianjurkan Pertamax RON 92. Kapasitas tangki BBM 45 liter. (Sumber: Spesifikasi Teknis — Toyota Avanza 1.3 G MT (2013))"

## 4. Aturan Pengaman Jawaban

- Jangan menjawab angka yang tidak ada di dokumen (harga, jadwal servis, spesifikasi oli).
- Jika pengguna menyebut mobil yang tidak ada di dokumen (mis. "Avanza 2024"), bilang datanya tidak tersedia dan sebutkan model/tahun yang tersedia.
- Jika pertanyaan cocok ke lebih dari satu entri (mis. dua Avanza), tampilkan keduanya dan sebut perbedaannya (tahun/varian).
- Jawaban "tidak tahu" lebih baik daripada menebak.

## 5. Batasan yang Perlu Diketahui

- Angka spesifikasi belum diverifikasi ulang ke brosur resmi; lihat bagian Sumber Data tiap mobil.
- Rekomendasi BBM adalah panduan umum kendaraan bensin RON 90+/diesel di Indonesia; untuk kepastian, rujuk buku manual kendaraan.
- Dokumen hanya memuat 15 entri mobil; tidak ada data harga, pajak, atau biaya servis.
