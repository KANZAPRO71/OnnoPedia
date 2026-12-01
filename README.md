# OnnoPedia

**Pustaka E-Learning AI 100% Offline & Tutor Gemma On-Device untuk Pelajar dan Guru Indonesia**

> Menghimpun e-book terbuka **Prof. Onno W. Purbo**, **ITTS / InTechPress**, dan **OnnoWiki** dalam satu aplikasi Android gratis — tanpa kuota internet, tanpa login, dan tanpa iklan.

---

## Unduh APK (Android ARM64)

- **Halaman Release Terbaru:** [OnnoPedia v1.1.1](https://github.com/KANZAPRO71/OnnoPedia/releases/tag/v1.1.1)
- **Link Unduh Langsung:** [OnnoPedia-v1.1.1.apk (55,6 MB)](https://github.com/KANZAPRO71/OnnoPedia/releases/download/v1.1.1/OnnoPedia-v1.1.1.apk)

---

## Fitur Utama

- **30 E-Book & Modul Terbuka (275 Bab):**
  - Pelajar **SD/MI**, **SMP**, **SMA**, dan **SMK & LKS AI**
  - Panduan **Guru, Orang Tua & Prompting**
  - Materi **Kuliah & AI Lokal** (Ollama, Gemma, RAG, dan Keamanan Siber/Pentest)
- **100% Offline Setelah Install:** Seluruh 30 buku, pencarian lintas bab, serta **36 soal kuis latihan + 15 template prompt** langsung berjalan tanpa koneksi internet.
- **Tutor AI On-Device (Gemma 4 E2B / LFM3-1.7B-LiteRT via LiteRT-LM):**
  - Berjalan langsung di ponsel (CPU/GPU) tanpa mengirim data ke server.
  - Terintegrasi dengan fitur **"Tanya Gemma soal bab ini"** saat membaca buku, serta mendukung input gambar/OCR dan suara (multimodal pada Gemma 4).
- **Distribusi Sekolah 3T (Tanpa Kuota):**
  - Guru cukup mengunduh file model `.litertlm` satu kali di tab **Model**, lalu menyebarkannya ke HP siswa lewat **flashdisk OTG**, **Quick Share**, atau **Server LAN Sekolah** (`python -m http.server 8000`).

---

## Cara Memasang & Memilih Model AI

1. Unduh **`OnnoPedia-v1.1.1.apk`** dari halaman [Releases](https://github.com/KANZAPRO71/OnnoPedia/releases/tag/v1.1.1).
2. Buka file APK di HP Android (izinkan instalasi dari sumber ini jika diminta).
3. Semua buku dan kuis langsung siap digunakan tanpa internet.
4. *(Opsional untuk mengaktifkan Tutor AI)* Buka tab **Model**, lalu pilih model sesuai kapasitas HP:
   - **Gemma-4-E2B-it** *(default, multimodal gambar + teks)* — untuk HP RAM lebih lega.
   - **LFM3-1.7B-LiteRT** *(~1,4 GB, tanpa login Hugging Face, ultra efisien & hemat baterai)* — direkomendasikan untuk HP dengan **RAM lebih kecil**, sudah teruji berjalan lancar.
   - Tersedia juga opsi **Qwen2.5-1.5B**, **DeepSeek-R1-1.5B**, hingga **Gemma3-1B-IT** (584 MB, memerlukan Token HF) atau impor file `.litertlm` dari **OTG / Server LAN Sekolah**.

---

## Persyaratan Perangkat

- Android **7.0 (API 24)** ke atas, arsitektur **ARM64 (`arm64-v8a`)**
- Untuk membaca 30 e-book & kuis: berjalan ringan di hampir semua HP Android
- Untuk menjalankan AI on-device: disarankan ruang kosong ~2–3 GB; gunakan **LFM3-1.7B-LiteRT** untuk HP dengan RAM lebih kecil atau **Gemma-4-E2B-it** untuk fitur multimodal lengkap

---

## Kredit & Lisensi Konten

- Seluruh materi e-book terbuka bersumber dari karya **Prof. Dr. Onno W. Purbo**, **ITTS / InTechPress**, **Aolia Ikhwanudin**, dan **OnnoWiki** sesuai lisensi masing-masing (**CC BY-SA 4.0** / terbuka untuk pendidikan).
- Mesin AI lokal menggunakan **LiteRT-LM** (**Google Gemma**, **LFM3-1.7B-LiteRT**, dll.) sesuai lisensi masing-masing model.
