# CVMaker30 - Pembuat CV ATS-Friendly & Perencana Dokumen Karir

CVMaker30 adalah platform berbasis web modern dan intuitif yang dirancang untuk membantu para pencari kerja membuat **Curriculum Vitae (CV) ATS-Friendly** secara instan. Selain pembuatan CV profesional dengan tata letak standar HRD, platform ini juga dilengkapi generator **Surat Pengunduran Diri (Resignation Letter)**, **Perencana Jadwal Kerja Mingguan (Weekly Schedule)**, serta **Formulir Lamaran Pekerjaan (Job Application Form)**.

Untuk memaksimalkan pengalaman pengguna, CVMaker30 mengintegrasikan **AI Chatbot Karir** dan **AI Profile Summary Generator** yang ditenagai oleh model AI canggih melalui backend serverless.

> [!NOTE]
> Aplikasi CVMaker30 telah berhasil dideploy di **Cloudflare Pages** dan dapat diakses di: **[https://cvmaker30.pages.dev/](https://cvmaker30.pages.dev/)**

---

## Daftar Isi
- [Preview Halaman Aplikasi](#preview-halaman-aplikasi)
- [Fitur Utama](#fitur-utama)
- [Arsitektur & Cara Kerja Sistem](#arsitektur--cara-kerja-sistem)
- [Panduan Environment Variables](#panduan-environment-variables)
- [Cara Menjalankan di Localhost](#cara-menjalankan-di-localhost)
- [Cara Deploy ke Cloudflare Pages](#cara-deploy-ke-cloudflare-pages)
- [Tech Stack](#tech-stack)
- [Struktur Proyek](#struktur-proyek)
- [Praktik Terbaik (Best Practices)](#praktik-best-praktis-best-practices)
- [Lisensi & Kontribusi](#lisensi--kontribusi)

---

## Preview Halaman Aplikasi

Berikut adalah visualisasi antarmuka dari empat modul utama yang tersedia pada platform CVMaker30:

### 1. Pembuat Curriculum Vitae (CV)
Halaman untuk membuat CV ATS-friendly dengan masukan data diri, pengalaman kerja, proyek, keahlian, dan pratinjau langsung secara real-time.
![Curriculum Vitae Preview](https://i.ibb.co.com/HTR3xFcr/cv-ss.png)

---

### 2. Surat Pengunduran Diri (Resignation Letter)
Modul untuk menggenerasi draf surat pengunduran diri formal dalam Bahasa Indonesia yang rapi dan terstruktur.
![Surat Pengunduran Diri Preview](https://i.ibb.co.com/xSY9RDrP/resign-ss.png)

---

### 3. Perencana Jadwal Mingguan (Weekly Schedule)
Tabel interaktif berwarna untuk memetakan pembagian shift kerja, tugas, atau jadwal mingguan secara visual.
![Jadwal Mingguan Preview](https://i.ibb.co.com/QF1fgkDs/schedule-ss.png)

---

### 4. Surat Lamaran Pekerjaan (Job Application Form)
Formulir input data profil lengkap beserta generator draf surat lamaran formal yang terstruktur.
![Surat Lamaran Pekerjaan Preview](https://i.ibb.co.com/xPq7t7t/lp-ss.png)

---

## Fitur Utama

### 1. ATS-Friendly CV Builder
* **Dynamic Input Form:** Mengisi informasi kontak, profil sosial media (GitHub, LinkedIn, dll.), riwayat pendidikan, riwayat pekerjaan, proyek, bahasa, keahlian, dan sertifikasi.
* **Drag & Drop Reordering:** Mengurutkan ulang item riwayat pekerjaan, proyek, sertifikasi, atau daftar keahlian secara instan menggunakan `react-beautiful-dnd`.
* **Inline Rich Text Toolbar:** Memformat deskripsi CV dengan tebal (bold), miring (italic), garis bawah (underline), ukuran font, dan perataan teks secara langsung menggunakan floating editor.
* **Ekspor & Impor Data (JSON):** Menyimpan progres pengisian CV ke file JSON lokal dan mengimpornya kembali kapan saja untuk diedit ulang tanpa database.

### 2. AI Summary Generator & Career Chatbot
* **AI Profile Summary:** Menghasilkan ringkasan profil "Tentang Saya" formal secara otomatis berdasarkan posisi dan durasi kerja menggunakan model kecerdasan buatan (AI).
* **Interactive Chatbot:** Konsultasi karir interaktif di pojok kanan bawah (mirip UI WhatsApp), lengkap dengan saran interview, pembuatan deskripsi kerja, *emoji picker*, lampiran gambar (*base64*), dan riwayat percakapan.

### 3. Dokumen Karir Tambahan
* **Resignation Letter Generator:** Mengisi data tanggal keluar, nama perusahaan, posisi, dan alasan keluar untuk menghasilkan draf surat resign yang siap cetak.
* **Weekly Work Scheduler:** Mengatur jadwal mingguan visual, warna shift kustom, input nama anggota tim, dan cetak jadwal dalam ukuran A4.
* **Job Application Form:** Lembar isian data diri lengkap yang digabungkan menjadi draf surat lamaran terstandarisasi.

### 4. Output Cetak Teroptimasi
* Dukungan penuh print stylesheet CSS untuk memastikan hasil cetak (PDF) ramah kertas A4.
* Fitur ekspor halaman CV langsung menjadi gambar PNG menggunakan `html2canvas` dan proxy serverless untuk mengatasi masalah CORS gambar.

---

## Arsitektur & Cara Kerja Sistem

Aplikasi ini menggunakan arsitektur **Next.js Jamstack** dengan model deployment modern:

```mermaid
graph TD
    Client[Browser Pengguna / Frontend React]
    Recaptcha[Google reCAPTCHA v3]
    CF_Edge[Cloudflare Pages Edge Router]
    CF_Func[Cloudflare Pages Functions / Backend Serverless]
    AI_APIs[Penyedia Layanan AI / API Engine]

    Client -->|1. Request Token + reCAPTCHA Token| CF_Edge
    CF_Edge -->|Forward| CF_Func
    CF_Func -->|2. Validasi Token reCAPTCHA| Recaptcha
    CF_Func -->|3. Kirim Signed Auth Token| Client
    Client -->|4. Request API + Auth Token & Signature| CF_Edge
    CF_Edge -->|Forward| CF_Func
    CF_Func -->|5. Verifikasi Signature via TOKEN_SECRET| CF_Func
    CF_Func -->|6. Panggil API dengan Credentials| AI_APIs
    AI_APIs -->|7. Respon Data| CF_Func
    CF_Func -->|8. Kirim Data Hasil Akhir| Client
```

### Penjelasan Komponen Utama:
1. **Frontend (Next.js Pages Router - Static Export):** Seluruh antarmuka dikompilasi menjadi file HTML/CSS/JS statis (`output: 'export'`) sehingga dimuat dengan sangat cepat langsung dari edge network Cloudflare Pages.
2. **Backend Serverless (Cloudflare Pages Functions):** Terletak pada folder `functions/api/`. Bertugas sebagai proxy API backend yang aman untuk memproses data sensitif, berkomunikasi dengan layanan kecerdasan buatan, dan menangani upload gambar.
3. **Middleware Keamanan (`_middleware.js` & `get-token.js`):**
   * Mencegah eksploitasi API secara ilegal dari pihak luar.
   * Klien harus meminta token bertanda tangan (*HMAC-SHA256*) di `/api/get-token` dengan menyertakan reCAPTCHA v3 token.
   * `_middleware.js` memverifikasi stempel waktu (*timestamp*) dan tanda tangan menggunakan rahasia `TOKEN_SECRET` sebelum meneruskan permintaan ke fungsi API `/api/summary` atau `/api/chat`.

---

## Panduan Environment Variables

Untuk menjalankan fitur AI dan perlindungan token secara penuh, Anda memerlukan konfigurasi variabel lingkungan (*environment variables*).

### Variabel yang Digunakan di Backend

| Nama Variabel | Lokasi Penggunaan | Deskripsi & Nilai |
|---|---|---|
| `TOKEN_SECRET` | `_middleware.js`, `get-token.js` | Kunci rahasia untuk menandatangani signature token. Wajib diisi string acak panjang dan aman. |
| `RECAPTCHA_SECRET_KEY` | `get-token.js` | Google reCAPTCHA v3 Secret Key untuk memverifikasi keabsahan request dari bot. (Opsional, jika kosong verifikasi dilewati). |
| `NEXT_PUBLIC_RECAPTCHA_SITE_KEY` | `lib/fetchWithAuth.js` (Client) | Google reCAPTCHA v3 Site Key yang dapat diekspos ke publik untuk rendering widget reCAPTCHA. |
| `AI_API_KEY` / `AI_API_TOKEN` | Fungsi Backend | Token autentikasi atau kunci API untuk menghubungkan backend serverless dengan layanan penyedia model AI yang digunakan. |

---

### Cara Mendapatkan Variabel Lingkungan

#### 1. Kunci Rahasia Token (`TOKEN_SECRET`)
Gunakan terminal Anda untuk membuat string acak 32-karakter heksadesimal yang sangat aman:
```bash
# Menggunakan Node.js
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```
Salin hasilnya dan jadikan nilai `TOKEN_SECRET`.

#### 2. Google reCAPTCHA v3
1. Buka [Google reCAPTCHA Admin Console](https://www.google.com/recaptcha/admin).
2. Daftarkan situs Anda (pilih tipe **reCAPTCHA v3**).
3. Tambahkan domain localhost (`localhost`, `127.0.0.1`) dan domain Cloudflare Pages Anda (`cvmaker30.pages.dev`).
4. Salin **Site Key** (untuk `NEXT_PUBLIC_RECAPTCHA_SITE_KEY`) dan **Secret Key** (untuk `RECAPTCHA_SECRET_KEY`).

#### 3. Kredensial & Kunci API Layanan AI
Untuk mengaktifkan fitur chatbot dan pembuat ringkasan, Anda dapat memasukkan kunci API atau token akses yang valid dari penyedia model kecerdasan buatan pilihan Anda ke dalam variabel lingkungan yang sesuai di Cloudflare Pages Dashboard atau berkas `.env.local` lokal.

---

## Cara Menjalankan di Localhost

Ikuti salah satu metode di bawah ini untuk menjalankan CVMaker30 di komputer lokal Anda:

### Persiapan Berkas Environment (.env.local)
Buat file bernama `.env.local` di direktori utama (root) proyek, isi sebagai berikut:
```env
NEXT_PUBLIC_RECAPTCHA_SITE_KEY=MASUKKAN_SITE_KEY_RECAPTCHA_DI_SINI
TOKEN_SECRET=MASUKKAN_STRING_HMAC_RAHASIA_DI_SINI
AI_API_KEY=MASUKKAN_KUNCI_API_AI_ANDA
```

---

### Metode A: Menggunakan Docker & Compose (Direkomendasikan)
Metode ini adalah cara tercepat karena seluruh dependensi (Node, TypeScript) telah dibungkus di dalam kontainer terisolasi.

#### Prasyarat:
* Pastikan [Docker Desktop](https://www.docker.com/products/docker-desktop/) sudah terpasang dan berjalan di sistem Anda.

#### Langkah-Langkah:
```bash
# 1. Kloning repositori
git clone https://github.com/Dumpxrepo/cvmaker30.git
cd cvmaker30

# 2. Jalankan docker compose
docker compose up -d
```
Tunggu beberapa menit untuk proses pengunduhan dan kompilasi pertama. Setelah selesai, buka alamat **[http://localhost:3000](http://localhost:3000)** di browser Anda.
* **Auto-reload:** Anda dapat mengubah kode file lokal dan kontainer Docker akan memperbarui halamannya secara otomatis.
* **Mematikan kontainer:** Jalankan perintah `docker compose down`.

---

### Metode B: Menggunakan Node.js & npm (Manual)

#### Prasyarat:
* Node.js versi 18.x atau yang lebih baru.
* npm (bawaan dari instalasi Node.js).

#### Langkah-Langkah:
```bash
# 1. Kloning repositori
git clone https://github.com/Dumpxrepo/cvmaker30.git
cd cvmaker30

# 2. Instalasi dependensi dengan mengabaikan konflik peer
npm install --legacy-peer-deps

# 3. Jalankan server pengembangan Next.js
npm run dev
```
Buka browser dan akses **[http://localhost:3000](http://localhost:3000)**.

> [!TIP]
> **Menjalankan Cloudflare Pages Functions Secara Lokal:**
> Perintah `npm run dev` di atas hanya menjalankan frontend Next.js. Jika Anda ingin menguji API backend `/api/*` secara penuh di lokal, jalankan dengan emulator **Wrangler**:
> ```bash
> # Build frontend statis terlebih dahulu
> npm run build
> 
> # Jalankan Wrangler Pages emulator
> npx wrangler pages dev out --binding TOKEN_SECRET="kunci_rahasia_lokal" --binding AI_API_KEY="kunci_api_ai" --compatibility-date=2023-08-01
> ```
> Buka port lokal yang diberikan oleh Wrangler (biasanya `http://localhost:8788`).

---

## Cara Deploy ke Cloudflare Pages

### Metode A: Hubungkan Git (Rekomendasi untuk Integrasi CI/CD)
Cara ini paling disukai karena Cloudflare akan memicu build otomatis setiap kali Anda melakukan push ke GitHub.

1. Masuk ke [Cloudflare Dashboard](https://dash.cloudflare.com/).
2. Masuk ke menu **Workers & Pages** -> Klik **Create Application** -> Pilih tab **Pages**.
3. Hubungkan akun GitHub Anda dan pilih repositori `cvmaker30`.
4. Konfigurasikan build setting:
   * **Project name:** `cvmaker30`
   * **Production branch:** `main`
   * **Framework preset:** `None` (atau pilih Next.js)
   * **Build command:** `npm run build`
   * **Build output directory:** `out`
5. Masuk ke **Settings** -> **Environment variables** di dalam proyek Cloudflare Pages Anda, kemudian masukkan seluruh variabel lingkungan yang diperlukan (`TOKEN_SECRET`, `AI_API_KEY`).
6. Klik **Save and Deploy**.

---

### Metode B: Menggunakan Wrangler CLI (Manual Langsung dari Terminal)
Gunakan metode ini jika Anda ingin melakukan deploy instan tanpa melalui GitHub commit.

```bash
# 1. Login ke akun Cloudflare Anda
npx wrangler login

# 2. Compile aplikasi Next.js ke berkas statis (out/)
npm run build

# 3. Deploy folder hasil ekspor ke Cloudflare Pages
npx wrangler pages deploy out --project-name=cvmaker30

# 4. Tambahkan environment variable yang dibutuhkan ke Cloudflare
npx wrangler pages secret put TOKEN_SECRET --project-name=cvmaker30
npx wrangler pages secret put AI_API_KEY --project-name=cvmaker30
```

Setiap pembaruan kode selanjutnya cukup dengan menjalankan:
```bash
npm run build && npx wrangler pages deploy out --project-name=cvmaker30
```

---

## Tech Stack

CVMaker30 dibangun menggunakan teknologi modern yang andal untuk pengembangan web statis dan serverless:

* **Frontend Framework:** `Next.js` (v16.1.1) menggunakan skema Pages Router dengan Static Export (`output: 'export'`).
* **UI Library:** `React` (v19.2.3) untuk pembuatan antarmuka berbasis komponen modular.
* **Pemrograman:** `TypeScript` & `JavaScript` dengan dukungan type-safety.
* **Desain & Styling:** `Tailwind CSS` (v3.2.4) untuk visualisasi cepat, responsif, dan layout modern, ditambah Custom Vanilla CSS untuk kustomisasi khusus.
* **Animasi Drag & Drop:** `react-beautiful-dnd` (v13.1.1) untuk pengaturan ulang urutan item data CV yang responsif dan mulus.
* **Ekspor Dokumen:** `html2canvas` (v1.4.1) untuk mengonversi layout DOM HTML menjadi gambar canvas untuk diekspor.
* **Serverless Backend:** `Cloudflare Pages Functions` sebagai penampung API serverless dan middleware keamanan.
* **Autentikasi & Keamanan:** Integrasi tanda tangan digital *HMAC-SHA256* dan Google reCAPTCHA v3.
* **Paket Kontainer:** `Docker` & `Docker Compose` untuk kemudahan replikasi lingkungan lokal.

---

## Struktur Proyek

Berikut adalah peta struktur folder dan file proyek CVMaker30 beserta penjelasannya:

```text
cvmaker30/
├── .agents/                 # Folder konfigurasi agen AI & plugin workspace
├── .deploy/                 # Folder bantu untuk file deployment
├── .github/                 # File alur GitHub Actions & konfigurasi CI/CD
├── components/              # Komponen modular aplikasi React
│   ├── chatbot/             # Komponen visual & stylesheet AI Chatbot
│   ├── form/                # Komponen formulir pengisian data (kiri)
│   │   ├── Header.jsx       # Pilihan tipe dokumen (CV, Resign, Jadwal, Lamaran)
│   │   ├── PersonalInformation.jsx  # Formulir data profil & upload foto
│   │   ├── Summary.jsx      # Editor ringkasan profil dengan generator AI
│   │   ├── WorkExperience.jsx       # Formulir riwayat kerja (Drag & Drop)
│   │   ├── Projects.jsx     # Formulir riwayat proyek (Drag & Drop)
│   │   ├── Skill.jsx        # Formulir daftar keahlian berdasarkan kategori
│   │   └── ...              # Komponen form input penunjang lainnya
│   ├── preview/             # Komponen pratinjau dokumen siap cetak (kanan)
│   │   ├── Preview.jsx      # Pratinjau layout CV utama
│   │   ├── ResignationPreview.jsx   # Pratinjau surat resign formal
│   │   ├── WeeklySchedulePreview.jsx # Pratinjau tabel shift mingguan
│   │   └── JobApplicationPreview.jsx # Pratinjau surat lamaran terstruktur
│   ├── meta/                # Komponen SEO (Meta.js) & schema JSON-LD
│   └── utility/             # Kumpulan data templat awal (default data) & fungsionalitas cetak
│       ├── Chatbot.jsx      # Logika interaksi dengan API chat bot karir
│       └── WinPrint.js      # Script pemicu print dialog bawaan browser
├── functions/               # Folder backend serverless Cloudflare Pages Functions
│   └── api/                 # Endpoint penanganan API request backend
│       ├── _middleware.js   # Interceptor autentikasi request berbasis HMAC signature
│       ├── get-token.js     # Endpoint pembuatan token request dengan validasi reCAPTCHA
│       ├── summary.js       # Proxy API untuk AI Summary Generator
│       ├── upload-image.js  # API upload gambar profil terintegrasi layanan penyimpanan gambar
│       └── ...              # API router backend untuk chatbot
├── hooks/                   # Custom Hooks buatan (seperti useKeyboardShortcut)
├── lib/                     # Utilitas fungsi client-side (fetchWithAuth)
├── pages/                   # Folder struktur rute halaman Next.js
│   ├── api/                 # API lokal bawaan Next.js (Image Proxy)
│   ├── _app.jsx             # Konfigurasi pembungkus Context & State global
│   ├── index.jsx            # Halaman utama (langsung merender builder)
│   └── builder.jsx          # Logika pengontrol pertukaran data form-preview
├── public/                  # Asset gambar, favicon, dan berkas statis
├── styles/                  # File stylesheet global CSS dan inisialisasi Tailwind
├── Dockerfile               # Konfigurasi multi-stage Docker build
├── docker-compose.yml       # Konfigurasi container development hot-reload
├── next.config.js           # Konfigurasi Next.js (menetapkan output: 'export')
├── package.json             # File daftar dependensi dan skrip proyek
├── tailwind.config.js       # Konfigurasi framework CSS Tailwind
└── README-GENERIC.md        # Berkas panduan dokumentasi alternatif tanpa penyedia AI spesifik
```

---

## Praktik Terbaik (Best Practices)

CVMaker30 dikembangkan dengan mematuhi standar pengembangan web modern:

1. **Keamanan Kunci API:** Rahasia API (seperti kunci token AI) disimpan di lingkungan backend serverless Cloudflare Pages. Tidak ada kunci API yang diekspos ke sisi klien (browser) untuk mencegah kebocoran credentials.
2. **Kompilasi Statis Teroptimasi (Jamstack):** Frontend diekspor menjadi HTML/CSS statis untuk performa pemuatan yang cepat dan efisien di edge server CDN.
3. **Dynamic Import Tanpa SSR:** Komponen berat seperti `react-beautiful-dnd` dan script cetak dimuat secara dinamis dengan opsi `ssr: false` agar tidak menghambat pemuatan awal halaman utama.
4. **State Management Tersentralisasi:** Penggunaan Context API di `builder.jsx` menghindari transfer properti bertingkat (*prop-drilling*) yang membingungkan.
5. **Aksesibilitas & SEO:** Halaman dilengkapi metadata dinamis (Open Graph & JSON-LD) serta pelabelan elemen ramah pembaca layar (*screen-reader friendly*).

---

## Lisensi & Kontribusi

* **Lisensi:** Didistribusikan di bawah lisensi MIT. Lihat file `LICENSE.md` untuk detail lebih lanjut.
* **Kontribusi:** Jika Anda menemukan bug, ingin menyarankan peningkatan fitur, silakan buat *Pull Request* atau laporkan pada halaman *issue* repositori GitHub.

**Pengembang Utama:**
* [Fawzi Feriyanto Akbar](https://github.com/Dumpxrepo) (March 2025)
