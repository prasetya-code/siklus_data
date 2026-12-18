# Riset dan Validasi Masalah (Problem Validation)

1. identifikasi masalah: kurikulum yang tidak relevan dengan real case industri dimana terdapat beberapa poin yakni:
    - problem dan metrics terkadang kurang jelas dan ambigu membuat analisis kebingungan saat harus menerjemahkan tujuan bisnis menjadi kebutuhan data
    - data yang diberikan seringnya sudah bersih. Namun pada real case industri, data kebanyakan masih kotor dan acak-acakan yang tidak bisa dipakai langsung untuk analisa data
    - bingung menggunakan data yang sudah bersih dan rapih untuk analisa model atau forecasting bisnis atau permasalahan yang sedang dihadapi
    - bingung menyampaikan hasil data (storytelling) dan model data kepada stackholder dalam membuat visualisasi dan deck (presentasi)

2. target: setiap orang yang mau belajar tentang data serta penggunaan dan penerapan yang bisa dilakukan dengna data, jika dijabarkan maka target pasar meliputi:
    - orang yang baru belajar
    - switching career
    - korporat
    - pemerintahan
    - tenaga pendidik
    - professional


# Strategi Startup Edutech Tahap Awal (Low-Cost & Interaktif)

1. Format Belajar **Micro-Interactive**: **simulasi berbasis kasus nyata** yang bisa dimainkan dalam 5–15 menit sehari
    - **Belajar lewat `Debugging` & `Fixing`**: Berikan studi kasus rusak (misal: *query* SQL lambat, *dataset* kotor, atau *prompt* RAG yang berhalusinasi) dan minta mereka memperbaikinya
    - **Gunakan sistem level `game` atau `quest`**: berbasis studi kasus lokal atau global (misal: analisis data UMKM, prediksi stok warung, atau klasifikasi sentimen ulasan ojol)
    - **AI Tutor sebagai "Teman Diskusi" (24/7)**: Integrasikan asisten AI yang *tidak langsung memberi jawaban*, tetapi bertindak sebagai mentor dengan metode *Socratic* (memancing logika pengguna lewat petunjuk bertahap)

2. Strategi Menyisir "Pemula hingga Akhir" Tanpa Membakar Uang (Pecah pendekatannya menjadi satu jalur vertikal yang ramping):
    - **Fase Pemula (Fondasi)**: Gunakan visualisasi interaktif dan analogi sehari-hari tanpa *setup* rumit—cukup di *browser* (misal memanfaatkan teknologi *WebAssembly/Pyodide* agar kode Python/SQL berjalan di perangkat pengguna, **biaya server hampir Rp0**)
    - **Fase Menengah hingga Akhir (*Production-Ready*)**: —ajarkan pengguna menggunakan *free tier* (GitHub Actions, Hugging Face Spaces, atau Docker lokal) dengan *checklist* verifikasi otomatis

3. Model Bisnis Ramah Kantong (Low-Cost & Sustainable):
    - **Pay-Per-Quest / Eceran (Rp15 rb – Rp50 rb):** Hindari mengunci pengguna dengan langganan bulanan mahal. Biarkan mereka membeli satu paket studi kasus spesifik (misal: *"Studi Kasus Pipeline Data E-Commerce"*)
    - **Komunitas *Peer-to-Peer*:** Untuk menekan biaya mentor manusia, terapkan sistem di mana pengguna tingkat lanjut (*advanced*) mendapatkan *badge*, akses gratis, atau komisi kecil ketika me-*review* kode pengguna pemula.
    - B2B: Lisensi untuk sekolah, kampus, atau program pelatihan perusahaan (*corporate training*) BAGAIMANA CARA MEMBUAT MODEL BISNIS UNTUK B2B SERTA LEGALITASNYA
    - B2G: Kemitraan dengan dinas pendidikan atau instansi pemerintah - BAGAIMANA CARA MEMBUAT MODEL BISNIS UNTUK B2B SERTA LEGALITASNYA

# Pengembangan MVP (*Minimum Viable Product*)

1. **Alur Belajar Terstruktur:**
  - *Problem Framing* (Menentukan tujuan & pertanyaan utama).
  - *Data Scoping* (Memilih data & metrik yang relevan).
  - *Data Wrangling* (Membersihkan data yang kurang/inkonsisten).
  - *Analysis & Modeling* (Mencari pola & menerapkan model data).
  - *Decision Making* (Menarik kesimpulan & rekomendasi).
2. **Kurasi 1 Jalur Spesifik Dulu**: Pilih satu *niche* yang paling dicari tapi minim kompetisi lokal interaktif (misalnya: *Data Cleaning & SQL Praktis* untuk pemula, atau *Evaluasi & Deployment LLM Lokal* untuk tingkat lanjut)
3. **Validasi Retensi, Bukan Jumlah Pendaftar:** Targetkan 30–50 pengguna pertama. Ukur apakah mereka benar-benar menyelesaikan *quest* sampai hari ke-7 karena merasa seru, bukan karena dipaksa. Setelah retensi terbukti bagus, barulah bangun *frontend* platform mandiri

# Penyusunan Tim, Kolaborasi, dan struktur organisasi

1. **Pendidikan/Pedagogi:** Ahli kurikulum atau pengajar yang memastikan kualitas materi.
2. **Teknologi:** *Developer* atau *engineer* yang membangun platform.
3. **Bisnis & Operasional:** Pengelola pemasaran, kemitraan sekolah, dan keuangan.

# Perencanaan Legalitas dan Regulasi

1. **Pahami regulasi pendidikan:** Cek standar kurikulum, perlindungan data pribadi (terutama jika targetnya adalah anak di bawah umur/siswa), serta sertifikasi atau akreditasi yang diperlukan jika menawarkan ijazah/sertifikat resmi.
2. **Siapkan badan hukum:** Setelah konsep tervalidasi dan siap masuk ke tahap kemitraan resmi (terutama B2B/B2G), siapkan legalitas usaha seperti PT atau CV beserta perizinan terkait.

# Perhitungan Finansial Awal

1. **Estimasi modal awal:** Hitung biaya operasional minimum untuk 6–12 bulan pertama (biaya *server*/hosting, pembuatan konten, pemasaran, dan operasional tim)
2. **Tentukan metrik keberhasilan:** Selain keuntungan, Edutech sangat bergantung pada metrik dampak seperti *completion rate* (tingkat penyelesaian belajar), *retention rate*, dan peningkatan pemahaman pengguna