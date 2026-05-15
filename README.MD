# 📘 RAG Parameter Exploration Assignment

Pada tugas ini kamu akan bereksperimen dengan **6 parameter utama Retrieval-Augmented Generation (RAG)** menggunakan **RAG Playground**.

### 🎯 Tujuan Pembelajaran

Kamu akan:

✅ Memahami **apa fungsi** masing-masing parameter RAG

✅ Mengamati **pengaruh** tuning terhadap kualitas jawaban vs kecepatan

✅ Belajar **trade-off** antara retrieval & generation

✅ Menulis **insight praktis** dari eksperimen yang kamu lakukan

> **Tools sudah disediakan.** Kamu **tidak perlu ngoding**, hanya ubah nilai parameter di file `app.py` & restart server.

### ⚠️ Notes Penting

- **Ikuti video di LMS jika kamu kebingungan.**
- **Sediakan penyimpanan at least 2GB**, akan ada download model yang cukup besar ke laptopmu.
- **Hapus proyek ini kalau sudah selesai**, biar laptop-mu tidak tercekik.
- **Ketika proyek ini sudah diisi & dikerjakan di bawah, upload ke GitHub.**

---

## ⚙️ Parameter yang Diuji

Semua parameter berikut dapat ditemukan di file `app.py`:

```python
# Buka app.py, cari bagian KONFIGURASI INTI
CHUNK_SIZE = 300
TOP_K_INITIAL = 20
FINAL_TOP_M = 5
USE_RERANKER = True
TEMPERATURE = 0.2
GROQ_MODEL = "llama-3.1-8b-instant"
```

---

### 📏 1. CHUNK_SIZE

```python
CHUNK_SIZE = 300  # ubah angka ini
```

**Apa itu CHUNK_SIZE?**

Saat dokumen PDF diupload, teksnya dipotong-potong menjadi bagian kecil (chunk) agar bisa diproses dan dicari. `CHUNK_SIZE` menentukan berapa banyak **kata** per potongan.

**Fungsi:** 

> Jawab: CHUNK_SIZE itu seperti paragraf dalam suatu catatan. Apabila paragraf terlalu singkat, informasi menjadi kurang lengkap. Kalau terlalu panjang, sulit mencari inti pembahasan. Apabila ukuran paragraf pas, informasi mudah dicari dan lengkap. CHUNK_SIZE ini untuk menentukan ukuran potongan teks (chunks). Teks akan dibagi menjadi beberapa potongan kecil supaya sistem RAG mudah mencari informasi. Menentukan ukuran CHUNK_SIZE berpengaruh dalam jumlah konteks yang diberikan untuk model agar model dapat belajar dengan baik. Semakin pas ukuran chunck, maka konteks yang diberikan ke model akan semakin baik dan mudah dipahami.

**Pengaruhnya:**

| Range Nilai | Efek |
| --- | --- |
| **Kecil (100–200)** | Potongan teks menjadi lebih spesifik, membuat informasi yang diberikan jadi lebih presisi. Tetapi, konteks terlalu pendek, sehingga jawabannya menjadi kurang lengkap |
| **Sedang (250–400)** ⭐ Recommended | Ukuran chunk yang seimbang dengan konteks. Mampu menangkap informasi utama, sekaligus menambahkan detail tambahan. |
| **Besar (500–1000)** | Ukuran chunk yang masih terlalu besar, membuat informasi menjadi padat, sehingga proses retrieval menjadi kurang spesifik dan detail penting sulit ditemukan.|

**Pertanyaan Refleksi:**

* Chunk besar atau kecil yang lebih tepat untuk dokumen yang kamu tes? Mengapa?
  > Jawab: Berdasarkan percobaan yang dilakukan, ukuran chunk sedang sebesar 300 lebih cocok digunakan. Hal ini karena jawaban yang dihasilkan lebih lengkap serta tambahan detail lainnya yang masih relevan dengan cerita.

* Apa yang terjadi kalau jawaban terasa "terpotong" atau kurang konteks? Parameter mana yang harus diubah?
  > Jawab: Jika jawaban terasa "terpotong" atau kurang konteks, maka dapat mengatur ukuran CHUNK_SIZE. Biasanya ukuran chunk perlu ditambahkan supaya setiap chunk memiliki konteks yang lebih lengkap.

---

### 🔍 2. TOP_K_INITIAL

```python
TOP_K_INITIAL = 20
```

**Apa itu TOP_K_INITIAL?**

Setelah pertanyaan diubah jadi vektor, sistem mencari chunk yang paling mirip. `TOP_K_INITIAL` menentukan berapa banyak **kandidat awal** yang diambil dari hasil pencarian vektor sebelum di-filter/rerank.

**Fungsi:** 

> Jawab: TOP_K_INITIAL seperti petugas perpustakaan yang mencari di banyak halaman buku untuk menemukan pertanyaan yang kita berikan. Misal, nilai TOP_K_INITIAL sebesar 5, petugas mencari jawaban melalui 5 halaman. Kalau nilainya sebesar 50, maka pertugas mengambil 50 halaman. Setelah itu, akan diperiksa lagi untuk menemukan mana halaman yang paling relevan oleh parameter reranker. TOP_K_INITIAL berfungsi untuk menentukan jumlah kandidat chunk awal yang diambil dari hasil vektor, sebelum diperiksa lagi oleh reranker. Semakin besar nilai TOP_K_INITIAL, semakin banyak kemungkinan informasi relevan yang bisa ditemukan oleh model.

**Pengaruhnya:**

| Range Nilai | Efek |
| --- | --- |
| **Kecil (5–10)** | Proses pencarian lebih cepat, tetapi ada kemungkinan bagian chunk berisi informasi penting tidak diambil, sehingga membuat jawaban menjadi kurang lengkap. |
| **Sedang (15–25)** ⭐ Recommended | jumlah kandidat dalam angka yang cukup untuk mendapatkan informasi yang relevan tanpa proses yang lambat.  |
| **Besar (30–50)** | recall lebih tinggi karena model mengambil lebih banyak kandidat chunk. Tetapi, proses reranker akan menjadi lebih lambat karena lebih banyak lagi yang harus diperiksa ulang. |

> 💡 **Catatan:** Nilai ini hanya berpengaruh signifikan jika `USE_RERANKER = True`. Tanpa reranker, yang dipakai langsung hanya `FINAL_TOP_M` teratas.

**Pertanyaan Refleksi:**

* Apakah top-k kecil (5–10) cukup untuk dataset kamu? Jelaskan alasannya.
  > Jawab: untuk dataset cerita pendek yang digunakan, top-k dalam ukuran kecil sudah cukup karena informasi di dalam dokumen juga tidak begitu banyak.

* Apa hubungan antara `TOP_K_INITIAL` dan `USE_RERANKER`?
  > Jawab: TOP_K_INITIAL menentukan jumlah awal kandidat, sedangkan USE_RERANKER bertugas dalam memilih ulang kandidat agar urutannya menjadi lebih relevan. Semakin besar jumlah TOP_K_INITIAL, maka reranker membutuhkan proses lebih lama dalam menemukan kandidat (chunk) terbaik.

---

### 📋 3. FINAL_TOP_M

```python
FINAL_TOP_M = 5
```

**Apa itu FINAL_TOP_M?**

Dari sekian banyak kandidat yang ditemukan, hanya **M teratas** (setelah reranking) yang dikirim ke LLM sebagai konteks untuk menjawab pertanyaan.

**Fungsi:** 

> Jawab: FINAL_TOP_M berfungsi untuk menentukan berapa banyak jumlah chunk terbaik untuk dikirim ke LLM setelah proses retrieval dan reranking selesai. Chunk terbaik inilah yang menjadi konteks utama bagi model untuk menghasilkan jawaban yang baik ke pengguna.

**Pengaruhnya:**

| Range Nilai | Efek |
| --- | --- |
| **Sedikit (2–3)** | Jawaban menjadi lebih singkat dan relevan ke inti cerita. Namun, ada risiko beberapa detail cerita yang tidak ikut dibawa karena konteks terlalu sedikit.|
| **Sedang (4–6)** ⭐ Recommended | Jawaban yang diberikan detail karena jumlah konteks yang diberikan cukup lengkap dan relevan.|
| **Banyak (7–10)** | Informasi yang diberikan lebih banyak, sehingga detail tambahan bisa muncul. Namun, proses menjadi lebih lambat karena model menjadi bingung dalam menghasilkan jawaban yang terlalu banyak konteks serupa.|

> 💡 **Catatan:** Semakin banyak konteks = semakin banyak token yang dikirim ke LLM = latency lebih tinggi. Jaga agar tetap efisien.

**Pertanyaan Refleksi:**

* Benarkah "semakin banyak konteks semakin bagus"? Jelaskan berdasarkan eksperimenmu.
  > Jawab: Tidak selalu. Berdasarkan eksperimen, jumlah konteks yang terlalu banyak justru membingungkan model terhadap inti cerita. Jawaban malah menjadi lebih umum, tidak terikat dengan cerita asli. Berbeda dengan jumlah konteks yang seimbang dapat lebih efektif daripada memperbanyak konteks.

* Apa yang terjadi kalau konteks yang dikirim ke LLM saling bertentangan?
  > Jawab: Jika konteks saling bertentangan, model dapat menjadi bingung, sehingga jawaban yang diberikan menjadi kurang konsisten, membingungkan, bahkan tercampur dengan informasi yang berbeda.

---

### 🎯 4. USE_RERANKER

```python
USE_RERANKER = True  # atau False
```

**Apa itu Reranker?**

Reranker adalah model tambahan (Cross-Encoder) yang mengevaluasi ulang pasangan `[pertanyaan, chunk]` untuk mengurutkan relevansi lebih akurat daripada hanya cosine similarity biasa.

**Fungsi:**

> Jawab: USE_RERANKER digunakan untuk melakukan proses evaluasi pada kandidat chunk yang ditemukan oleh vector search. Reranker membantu mengurutkan konteks berdasarkan relevansi yang lebih akurat supaya dapat memberikan jawaban yang sesuai dengan pertanyaan pengguna.

**Pengaruhnya:**

| Mode | Efek |
| --- | --- |
| `True` | Konteks yang dipilih lebih relevan dan presisi karena dilakukan evaluasi ulang oleh cross-encoder. Namun, proses retrieval menjadi lebih lambat. |
| `False` | Proses menjadi lebih cepat ketika hanya mengandalkan cosine similarity. Namun, ada kemungkinan chunk yang dipilih kurang relevan. |

> 💡 **Catatan:** Untuk dokumen teknis atau pertanyaan yang ambigu, reranker sangat membantu. Untuk kecepatan maksimal, matikan.

**Pertanyaan Refleksi:**

* Pada query jenis apa reranker paling terasa manfaatnya? Berikan contoh.
  > Jawab: Reranker paling terasa manfaatnya dengan pertanyaan ambigu, panjang, atau dokumen yang ada istilah teknis yang mirip. Contohnya, pertanyaan seperti "apa alasan seekor burung membantu kancil walaupun ia sombong pada cerita fabel tersebut?". Dengan begitu, sistem perlu memahami hubungan antar konteks, bukan kata yang mirip saja.

* Berapa kira-kira tambahan latency saat reranker dinyalakan di eksperimenmu?
  > Jawab: Berdasarkan eksperimen, tambahan latency tidak terlalu besar (sekitar puluhan hingga ratusan milisecond). Namun, hasil jawaban menjadi lebih relevan dan lebih terikat pada konteks dokumen.

---

### 🌡️ 5. TEMPERATURE

```python
TEMPERATURE = 0.2  # range: 0.0 - 1.0
```

**Apa itu Temperature?**

Temperature mengatur distribusi probabilitas saat LLM memilih kata berikutnya. Semakin rendah, semakin "pasti" dan konsisten jawabannya.

**Fungsi:** 

> Jawab: TEMPERATURE berfungsi untuk mengatur variasi dan kreativitas jawaban yang dapat dihasilkan LLM. Semakin rendah nilainya, maka jawaban semakin konsisten dan sesuai dengan pada konteks dokumen.

**Pengaruhnya:**

| Range Nilai | Efek |
| --- | --- |
| **0.0–0.2** ⭐ Recommended untuk RAG | Jawaban menjadi lebih konsisten, stabil dan sesuai dengan fakta karena model memilih kata yang paling relevan dengan dokumen. |
| **0.3–0.5** | Jawaban mulai lebih fleksibel dan natural, tetapi masih relevan dengan konteks dokumen. |
| **0.6–0.8** | Jawaban menjadi lebih variatif dan kreatif, bahkan ada tambahan dari model |
| **0.9–1.0** | Jawaban lebih acak dan berisiko mengalami halusinasi karena model terlalu bebas dalam memilih kata semaunya. |

> ⚠️ **Catatan:** Untuk RAG (jawaban berdasarkan dokumen), gunakan temperature rendah (0.1–0.3) agar jawaban tetap *grounded* pada konteks yang diberikan.

**Pertanyaan Refleksi:**

* Untuk QA berbasis dokumen perusahaan, temperatur ideal berapa? Jelaskan alasannya.
  > Jawab: Untuk QA berbasis dokumen perusahaan, idealnya menggunakan temperature rendah, seperti 0.0-0.2 karena jawaban yang dihasilkan lebih faktual sesuai dengan dokumen perusahaan. Nilai temperature yang rendah juga mengurangi risiko model menambahkan informasi yang tidak sesuai dengan konteks asli dokumen.

* Apa yang terjadi pada jawaban saat kamu naikkan temperature ke 0.9?
  > Jawab: Saat temperature dinaikkan, jawaban menjadi lebih variatif dan acak. Selain itu, model juga menambahkan elaborasi sendiri, sehingga menimbulkan risiko jawaban menjadi membingungkan dan tidak sesuai dengan dokumen.

---

### 🤖 6. GROQ_MODEL

```python
GROQ_MODEL = "llama-3.1-8b-instant"  # model default
```

**Model lain yang bisa dicoba:**

```python
# Ganti value GROQ_MODEL ke salah satu di bawah:
GROQ_MODEL = "openai/gpt-oss-120b"
GROQ_MODEL = "llama-3.3-70b-versatile"
```

**Apa bedanya tiap model?**

Setiap model punya ukuran parameter dan kemampuan yang berbeda. Isi tabel di bawah berdasarkan eksperimenmu:

| Model | Ukuran | Pengaruh terhadap Kecepatan & Kualitas |
| --- | --- | --- |
| `llama-3.1-8b-instant` (Default) | 8B parameter | *Memberikan respon yang paling cepat dan ringan. Namun, jawaban cenderung lebih singkat dan kurang detail. Cocok untuk eksperimen awal atau suatu aplikasi yang membutuhkan latency yang rendah |
| `openai/gpt-oss-120b` | 120B parameter | Memberikan kualitas jawaban yang lebih baik dan lebih detail, serta lebih memahami konteks dokumen. Namun, membutuhkan waktu yang lebih lama. Cocok untuk kebutuhan QA yang membutuhkan akurasi dan penjelasan yang lebih baik. |
| `llama-3.3-70b-versatile` | 70B parameter | Memberikan jawaban yang cukup detail dengan pemahaman konteks yang cukup baik. Kecepatannya berada di tengah-tengah (antara model 8B dengan 120B), sehingga cukup seimbang antara kualitas dan latency. |

> 💡 **Tips:** Mulai dengan `llama-3.1-8b-instant` untuk development. Saat butuh akurasi tinggi, switch ke `llama-3.3-70b-versatile` atau `openai/gpt-oss-120b`.

**Pertanyaan Refleksi:**

* Apakah peningkatan kualitas jawaban dari model besar sebanding dengan penambahan waktu? Jelaskan.
  > Jawab: Berdasarkan eksperimen, model yang lebih besar memang menghasilkan jawaban yang lebih lengkap dan sesuai dengan konteks, serta lebih baik dibandingkan model kecil. Namun, waktu prosesnya juga meningkat. Untuk dokumen yang sederhana (seperti yang digunakan pada eksperimen ini), peningkatan kualitas belum terlalu signifikan. Namun, apabila digunakan untuk dokumen kompleks, impact dari model akan lebih terasa.

* Model mana yang paling cocok untuk use-case dokumenmu? Mengapa?
  > Jawab: Untuk dokumen cerita pendek yang digunakan pada eksperimen ini, model "llama-3.3-70b-versatile" cukup cocok karena mampu memberikan jawaban yang detail dengan latency yang cukup cepat. Sementara itu, model 8B memberikan jawaban yang terlalu singkat dan model 120B terasa lebih berat untuk dokumen sederhana.

---

## ⚙️ Parameter Tambahan (Non-Tunable)

Parameter ini sudah di-set optimal. Ubah hanya jika paham dampaknya.

```python
CHUNK_OVERLAP = 60     # overlap antar chunk (kata)
SCORE_THRESHOLD = 0.30 # skor minimum cosine similarity
```

**Penjelasan:**

| Parameter | Nilai Default | Fungsi |
| --- | --- | --- |
| `CHUNK_OVERLAP` | 60 | Berfungsi untuk mengulan sebagian dari isi chunk sebelumnya ke chunk berikutnya agar dapat menyambung konteks antar potongan teks. Apabila terlalu kecil, konteks dapat terpotong. Jika terlalu besar, banyak informasi yang terduplikat dan retrieval menjadi kurang efisien. |
| `SCORE_THRESHOLD` | 0.30 | Berfungsi sebagai batas minimum untuk similarity score agar sebuah chunk dapat dianggap relevan. Jika threshold ditingkatkan, hanya chunck yang relevan yang dipakai, sehingga presisi dapat meningkat. Namun, jika terlalu tinggi, beberapa konteks penting bisa terbuang. Jika terlalu rendah, chunk menjadi kurang relevan. |

---

## 📝 Tips Eksperimen

* Pakai PDF minimal 1 halaman, maksimal 10 halaman, biar gak berat
* Coba berbagai jenis pertanyaan: **definisi**, **konteks**, dan **reasoning**
* Catat kapan sistem salah & mengapa
* Ubah **satu parameter pada satu waktu** agar bisa melihat pengaruhnya secara jelas
* Prioritaskan kualitas insight dalam laporan

---

## 🔗 Referensi

* Dokumentasi lengkap parameter: buka `docs.html` di browser atau akses via menu **📖 Dokumentasi** di RAG Playground
* Source code: `app.py` — semua parameter ada di bagian `KONFIGURASI INTI`
