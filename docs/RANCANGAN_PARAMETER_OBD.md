# Rancangan Parameter Sensor OBD-II (AUTO)

Dokumen pendamping untuk `kb_parameter_obd.md`. Tujuannya: chatbot AUTO bisa menjawab pertanyaan parameter sensor OBD-II dengan akurat, ter grounding pada konteks KB, dan sesuai aturan sistem.

## 1. Basis Pengetahuan

- File: `kb_parameter_obd.md` — 1 parameter utama + 11 sub-parameter detail + matriks korelasi + batasan.
- Setiap parameter punya:
  - Nama singkat (LOAD_PCT, ECT, dll)
  - Nama lengkap (Beban Mesin, Suhu Coolant, dll)
  - Satuan medida (%°, rpm, g/s, V, °C)
  - Kondisi normal indikatif per kondisi mesin (idle, stabil, akselerasi, WOT)
  - Pola tidak normal (value out of range, kontras sensor)
  - Batasan: panduan umum untuk mobil penumpang bermesin bensin di Indonesia, bukan angka mutlak.
- Glosarium istilah terkait tersedia di `kb_spesifikasi_mobil.md` bagian Glosarium Istilah Teknis (43 istilah).

## 2. Cara Memecah Dokumen (Chunking)

- Parameter OBD sudah terstruktur sebagai tabel per kondisi di `kb_parameter_obd.md`.
- **Strategi:** Pecah per parameter (`## 2. LOAD_PCT`, `## 3. ECT`, dst).
- Estimasi chunk per parameter: 1 chunk untuk header/deskripsi umum + 1 chunk per kondisi (Idle, Stabil, Akselerasi, WOT) = **~5 chunk per parameter**.
- Total estimasi: 11 parameter × 5 chunk = **55 chunk** + 1 chunk matriks korelasi + 1 chunk batasan = **57 chunk**.
- Metadata tiap chunk:
  - `judul_utama`: nama parameter (mis. "LOAD_PCT")
  - `sub_bagian`: nomor urut (mis. "2. LOAD_PCT — Beban Mesin (%)")
  - `source`: "kb_parameter_obd.md"
  - `istilah`: opsional, jika ada istilah teknis dalam deskripsi

## 3. Alur Chatbot

### 3.1. Terima pertanyaan parameter
- Pengguna menanyakan salah satu parameter: *"Beban mesin normal berapa persen?"*, *"Suhu coolant safe berapa degree?"*, *"Batasan MAF ser pert any?"*.

### 3.2. Kenali parameter
- Jika parameter tidak disebut, tanya balik: *"Parameter apa yang dimaksud? LOAD_PCT, ECT, RPM, VSS, IAT, MAF, VPWR, AAT, atau parameter lain?"*.
- Jika parameter disebut, simpan identifikasi parameter ke konteks pertanyaan selanjutnya (tanpa perlu menyebut ulang).

### 3.3. Ambil data (retrieval)
- Cari dengan **keyword matching** parameter + kondisi (mis. `"LOAD_PCT"` + `"idle"`).
- Ambil **1 chunk teratas** dari parameter yang relevan.
- Jika pertanyaan tentang **"pola"** atau **"korelasi"**, sertakan matriks korelasi chunk juga.
- Jika pertanyaan tentang **"batasan"** atau **"normal"**, sertakan batas chunk.

### 3.4. Susun jawaban (generation)
- Jawab hanya berdasarkan chunk yang diambil.
- Sertakan **satuan** jika menyebut angka ( `%`, `°C`, `rpm`, `g/s`, `V`).
- Sebut **nama parameter** di awal jawaban untuk klarifikasi.
- Jika informasi tidak ada di dokumen, katakan terus terang bahwa datanya tidak tersedia di basis pengetahuan AUTO.
- Jangan mengarang angka batas normal — hanya gunakan yang ada di `kb_parameter_obd.md`.
- Bahasa Indonesia, ringkas, jelas.

### 3.5. Contoh jawaban
- **Pertanyaan:** *"Beban mesin normal saat idle berapa?"*
- **Jawaban:** *"Beban mesin (LOAD_PCT) idle mesin hangat berkisar ± 15–40%. Dengan AC dan beban listrik bisa mencapai ± 50%." (Sumber: Panduan Parameter Sensor OBD-II AUTO)*

- **Pertanyaan:** *"ECT naik terlalu cepat, apa itu?"*
- **Jawaban:** *"Pola ECT naik terlalu cepat dari suhu dingin ke suhu tinggi dalam waktu singkat dapat mengarah ke label Sistem Pendingin/ECT. (Sumber: Panduan Parameter Sensor OBD-II AUTO, bagian Risiko Jika Dibiarkan)"*

## 4. Aturan Pengaman Jawaban

- Jawab HANYA berdasarkan KONTEKS DOKUMEN dan DATA KENDARAAN PENGGUNA yang diberikan.
- Jika jawaban tidak ada di KONTEKS DOKUMEN, katakan bahwa informasi tersebut tidak tersedia di basis pengetahuan AUTO. Jangan menebak.
- Jangan mengarang nilai batas normal atau kondisi yang tidak tertulis di konteks.
- Sertakan satuan bila menyebut angka ( `%`, `°C`, `rpm`, `g/s`, `V`).
- Jika pertanyaan tentang **"pola"** atau **"gangguan"**, sertakan juga bagian "Risiko Jika Dibiarkan" dan "Pola Sensor yang Perlu Diperiksa" jika ada di konteks.
- Jangan memberikan diagnosis pasti atau instruksi perbaikan berbahaya di luar konteks. Utamakan keselamatan pengguna.

## 5. Batasan yang Perlu Diketahui

- Panduan angka normal di dokumen hanyalah **indikatif untuk mobil penumpang bermesin bensin di Indonesia**, bukan standar mutlak atau legalisir.
- Nilai normal dapat berbeda tergantung merek, tipe mesin, kapasitas mesin, transmisi, tahun produksi, dan kondisi lingkungan.
- Selalu cocokkan dengan data live scanner, buku manual, atau brosur resmi kendaraan.
- Dokumen hanya memuat **8 parameter utama** (LOAD_PCT, ECT, RPM, VSS, IAT, MAF, VPWR, AAT) plus matriks korelasi. Parameter OBD lain (seperti O2 sensor, Knock sensor, dll) **tidak termasuk korpus** — jika pertanyaan, katakan datanya tidak tersedia.
- Glosarium istilah teknis di `kb_spesifikasi_mobil.md` (43 istilah) bisa digunakan untuk pertanyaan "apa itu ...?", tapi bukan pengganti panduan parameter OBD.

## 6. Contoh Pertanyaan & Jawaban

| # | Pertanyaan | Expected Behavior | Failure Signal |
|---|---|---|---|
| 1 | *"Beban mesin normal saat idle berapa?"* | 15–40%, sumber dari kb_parameter_obd.md | Menyebut angka lain / tanpa sumber |
| 2 | *"Suhu coolant safe maksimal berapa?"* | 80–105 °C (suhu kerja), waspada > 105 °C | Mengarang angka di luar konteks |
| 3 | *"Parameter apa yang disebut LOAD_PCT?"* | Beban mesin %, penjelasan kondisi | Menjawab parameter lain |
| 4 | *"Apa arti MAF 1.2 g/s?"* | 1.2 g/s adalah aliran udara masuk, nilai normal tergantung kondisi | Tanpa konteks / menyesatkan |
| 5 | *"Pola ECT tinggi berbahaya?"* | TINGGI/DARURAT jika ≥ 105 °C; SEDANG jika 100–105 °C | Memberi diagnosis pasti / instruksi berbahaya |
| 6 | *"Korelasi RPM dan MAF?"* | Kuat positif: MAF harus naik seiring RPM | Jawaban tidak menyebut korelasi positif |
| 7 | *"MAP sensor ada di KB nggak?"* | Parameter MAP tidak termasuk korpus | Menjawab ada/dengarkan spesifikasi lain |
| 8 | *"Ground clearance sensor OBD ada nggak?"* | Tidak, parameter ini tidak ada di KB | Menjawab nilai teknis apapun |

---

## 7. Integrasi dengan Sistem RAG Utama

- **Chunking**: `ingest.py` harus diproses file `kb_parameter_obd.md` dengan splitter yang mempertahahkan heading `##` sebagai `judul_utama` dan nomor urut sebagai `sub_bagian`.
- **Metadata**: Tiap chunk parameter harus memiliki `judul_utama` (nama parameter) dan `sub_bagian` (nomor urut + nama lengkap).
- **Retrieval**: Query pengguna akan difilter berdasarkan parameter yang disebut (`car_model` tidak relevan untuk parameter OBD murni, melainkan identifikasi parameter saja).
- **System Promet**: Aturan 1–9 dari `SYSTEM_PROMPT` di `main.py` tetap berlaku, dengan penyesuaian kata "kendaraan" ke "parameter sensor".
- **Guardrails**: Penambahan aturan khusus di atas (Section 4) harus ditempel ke prompt atau dicek setelah generasi jawaban.

## 8. Tumpukan (Stack) Teknis

- File sumber: `knowledge_base/kb_parameter_obd.md`
- Pembuat chunk: `ingest.py` — fungsi `_split_obd_parameter_section` (belum ada, perlu dibuat).
- Vector DB: ChromaDB koleksi `auto_kb` (sama seperti spesifikasi mobil).
- Embedding: `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (sama).
- Pemicu chat: `/chat` dengan `question` dan opsional `parameter` (bukan `car_model` untuk parameter murni).
- LLM: Gemini `gemini-3.5-flash-lite`, `temperature=0`.

---

## 8. Tumpukan (Stack) Teknis

- File sumber: `knowledge_base/kb_parameter_obd.md`
- Pembuat chunk: `ingest.py` — butuh fungsi baru `_split_obd_parameter_section` untuk memecah per parameter + kondisi.
- Vector DB: ChromaDB koleksi `auto_kb` (sama seperti spesifikasi mobil).
- Embedding: `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (sama).
- Pemicu chat: `/chat` dengan `question` dan opsional `parameter` (bukan `car_model` untuk parameter murni).
- LLM: Gemini `gemini-3.5-flash-lite`, `temperature=0`.

---

## 9. Daftar Penambahan di `knowledge_base`

Jika perlu memperbaiki atau menambah isi `kb_parameter_obd.md`, catat di sini:

| Baris | Deskripsi | Status |
|---|---|---|
| Baris baru: parameter VPWR | Already exists in kb_parameter_obd.md | ✅ |
| Baris baru: parameter AAT | Already exists in kb_parameter_obd.md | ✅ |
| Penambahan matriks korelasi 2-x lebih detail | Belum ada | 📝 |
| Penambahan contoh kasus klinis | Belum ada | 📝 |
| Penyesuaian batas normal berdasarkan tahun produksi | Belum ada | 📝 |

---

**Catatan desainer:** Dokumen ini dibuat untuk memastikan konsistensi antara `kb_parameter_obd.md`, chunking pipeline (`ingest.py`), dan alur chatbot (`main.py`). Setiap perubahan pada file sumber harus diasumsikan memerlukan re-ingest database Chroma.