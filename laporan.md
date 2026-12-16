# LAPORAN TUGAS BESAR — APLIKASI BERBASIS SERVICE

# Evaluasi Ketahanan dan Efisiensi Sumber Daya *Microservices* Berbasis Rust dengan *Redis Distributed Locking* pada Platform *Ticketing Event* FARNOVIX

*(Evaluation of Resilience and Resource Efficiency of Rust-Based Microservices with Redis Distributed Locking in Event Ticketing Platform FARNOVIX)*

---

**Disusun Oleh:**
- **Muhamad Faridzqi Suryadi** — NIM: `[Isi NIM]`
- **Novianti Ramadhani** — NIM: `[Isi NIM]`

**Dosen Pengampu:** `[Isi Nama Dosen Pengampu]`  
**Program Studi:** Teknik Informatika  
**Fakultas:** Fakultas Teknik dan Ilmu Komputer  
**Institusi:** Universitas Nahdlatul Ulama Indonesia (UNUSIA)  
**Mata Kuliah:** Aplikasi Berbasis Service (*Service-Based Application*)  
**URL Produksi:** https://farnovix.web.id  
**Tahun:** 2026

---

## ABSTRAK

Sistem pemesanan tiket *event* menghadapi tantangan lonjakan permintaan pengguna secara bersamaan (*ticket war*) yang berisiko memicu *race condition* dan *overselling* kuota tiket, sekaligus menuntut ketersediaan layanan ketika terjadi kegagalan parsial komponen. Ketergantungan antarkomponen pada arsitektur monolitik menyebabkan kegagalan satu fungsi berdampak pada keseluruhan sistem (*cascading failure*), sementara *runtime* berbasis *garbage collector* berpotensi menimbulkan lonjakan *tail latency* dan konsumsi memori tinggi saat beban puncak. Penelitian dan perancangan sistem ini bertujuan mengevaluasi ketahanan (*resilience*), konsistensi kuota tiket, dan efisiensi sumber daya arsitektur *microservices* berbasis bahasa pemrograman Rust dengan mekanisme *Redis Distributed Locking* pada platform *ticketing event* **FARNOVIX** mengacu pada standar kualitas perangkat lunak **ISO/IEC 25010:2023**.

Sistem dirancang berlapis melalui *edge proxy* Cloudflare dan Nginx menuju *API Gateway* (verifikasi JWT *stateless*) serta enam layanan Rust independen—*User*, *Event*, *Booking*, *Payment*, *Ticket*, dan *Notification Service*—yang beroperasi sebagai proses layanan terisolasi (`systemd`) dengan pola *database-per-service* pada enam basis data PostgreSQL terpisah, komunikasi sinkron REST API, dan pertukaran pesan asinkron melalui RabbitMQ dengan pola *Transactional Outbox*. Keamanan dan integrasi transaksi inti didukung verifikasi Email OTP (*Resend*), autentikasi *Google OAuth 2.0*, proteksi anti-bot *Cloudflare Turnstile*, pembayaran *Midtrans Snap* ber-signature SHA-512, serta *e-ticket* QR ISO/IEC 18004 bertanda tangan HMAC-SHA256. *Redis Distributed Locking* berbasis *Time-To-Live* (TTL) diterapkan pada reservasi kuota kategori tiket untuk mencegah *overselling* dan menghindari *deadlock*.

Berdasarkan evaluasi **ISO/IEC 25010:2023** pada server VPS 4 vCPU dan 7,8 GiB RAM, hasil eksperimen menunjukkan bahwa pada aspek *Performance Efficiency* arsitektur *microservices* FARNOVIX berbasis Rust mampu melayani beban hingga **500 pengguna konkuren** dengan *throughput* puncak **2.118,04 req/detik**, rata-rata latensi **41,81 ms**, *p95 latency* **179,39 ms**, *p99 tail latency* **257,23 ms**, dan **0,00% *error rate***, serta konsumsi memori sangat efisien dengan rata-rata hanya **11,95 MB per layanan saat *idle*** (total **83,65 MB**) dan **25,26 MB per layanan pada beban puncak** (total **176,82 MB**). Pada aspek *Functional Correctness*, pengujian *ticket war* **200 pengguna konkuren** memperebutkan **50 kuota tiket** membuktikan penerapan *Redis Distributed Locking* mempertahankan akurasi **100%** dengan **0 insiden *overselling*** (tepat 50 sukses dan 150 ditolak `HTTP 409`) serta **0 duplikasi** pada uji *idempotency* (10 permintaan paralel identik) dengan *overhead* latensi rata-rata **145,71 ms**. Pada aspek *Reliability*, pengujian *fault injection* membuktikan penghentian layanan hilir (`notification-service` dan `ticket-service`) mempertahankan keberhasilan transaksi pemesanan dan pembayaran sebesar **100%** (20/20 transaksi) tanpa kehilangan pesan pada RabbitMQ (**0% *message loss***), waktu pemulihan rata-rata (**MTTR**) **0,33 detik**, serta pelepasan otomatis kunci TTL Redis 5.000 ms dalam **5.064 ms** tanpa *deadlock*.

**Kata kunci:** *Microservices*, *Rust*, *Redis Distributed Locking*, *ISO/IEC 25010:2023*, *Resilience*, *Resource Efficiency*, *Event Ticketing*.

---

## ABSTRACT

Event ticketing systems face severe concurrent traffic spikes (*ticket wars*) that can trigger race conditions and ticket quota overselling, while requiring high service availability under partial component failures. Tightly coupled monolithic architectures risk system-wide outages (*cascading failures*) when a single module fails, whereas garbage-collected runtimes often incur higher memory footprints and tail-latency spikes under peak concurrency. This study aims to design and evaluate the resilience, quota consistency, and resource efficiency of a Rust-based microservices architecture integrated with Redis Distributed Locking on the **FARNOVIX** event ticketing platform, guided by the **ISO/IEC 25010:2023** software product quality standard.

The system is structured across a Cloudflare and Nginx edge layer, a stateless JWT-verifying API Gateway, and six independent Rust services—User, Event, Booking, Payment, Ticket, and Notification Services—running as isolated `systemd` processes backed by six separate PostgreSQL databases (*database-per-service*), combining synchronous REST APIs with asynchronous event-driven messaging via RabbitMQ and the Transactional Outbox pattern. Core security and transactional integrations include Email OTP verification (Resend), Google OAuth 2.0 authentication, Cloudflare Turnstile bot protection, SHA-512 signed Midtrans Snap payment webhooks, and HMAC-SHA256 signed ISO/IEC 18004 QR e-tickets. A Time-To-Live (TTL)-based Redis Distributed Locking mechanism is enforced during ticket category quota reservation to prevent overselling and avoid deadlocks.

Based on the **ISO/IEC 25010:2023** evaluation on a 4-vCPU, 7.8 GiB RAM VPS, experimental results demonstrate that under *Performance Efficiency*, the Rust-based FARNOVIX microservices architecture sustained up to **500 concurrent virtual users** at a peak throughput of **2,118.04 req/s**, **41.81 ms** average latency, **179.39 ms** p95 latency, **257.23 ms** p99 tail latency, and **0.00% error rate**, while maintaining a remarkably low memory footprint averaging **11.95 MB per service at idle** (**83.65 MB** total) and **25.26 MB per service under peak load** (**176.82 MB** total). Under *Functional Correctness*, a 200-VU concurrent ticket-war test competing for 50 tickets confirmed that Redis Distributed Locking enforced **100% quota accuracy** with **0 overselling incidents** (50 succeeded, 150 rejected with HTTP 409) and **0 duplicate orders** under concurrent idempotency testing, incurring an average lock serialization overhead of **145.71 ms**. Under *Reliability*, fault-injection experiments stopping downstream services (`notification-service` and `ticket-service`) preserved a **100% booking and payment success rate** (20/20 transactions) with **0% RabbitMQ message loss**, an average Mean Time to Recovery (**MTTR**) of **0.33 seconds**, and automatic 5,000 ms Redis TTL lock release within **5,064 ms** without deadlocks.

**Keywords:** *Microservices*, *Rust*, *Redis Distributed Locking*, *ISO/IEC 25010:2023*, *Resilience*, *Resource Efficiency*, *Event Ticketing*.

---

## KATA PENGANTAR

Puji syukur ke hadirat Tuhan Yang Maha Esa atas rahmat dan karunia-Nya sehingga laporan tugas besar mata kuliah **Aplikasi Berbasis Service** berjudul *"Evaluasi Ketahanan dan Efisiensi Sumber Daya Microservices Berbasis Rust dengan Redis Distributed Locking pada Platform Ticketing Event FARNOVIX"* ini dapat diselesaikan dengan baik.

Laporan ini disusun untuk mendokumentasikan secara menyeluruh tahapan analisis kebutuhan, perancangan arsitektur layanan (*microservices*), kontrak komunikasi sinkron dan asinkron, desain basis data terisolasi (*database-per-service*), antarmuka pengguna (*wireframe*), implementasi produksi, hingga pengujian empiris berbasis standar **ISO/IEC 25010:2023** di lingkungan server VPS.

Penulis menyadari masih terdapat ruang untuk penyempurnaan pada penelitian dan implementasi ini. Oleh karena itu, kritik dan saran yang membangun sangat diharapkan untuk pengembangan sistem di masa mendatang.

Jakarta, Desember 2026  
**Tim Penulis**

---

## DAFTAR ISI

- **ABSTRAK / ABSTRACT**
- **KATA PENGANTAR**
- **BAB I — PENDAHULUAN**
  - 1.1 Latar Belakang
  - 1.2 Rumusan Masalah
  - 1.3 Batasan Masalah
  - 1.4 Tujuan Penelitian
  - 1.5 Manfaat Penelitian
- **BAB II — LANDASAN TEORI**
  - 2.1 *Service-Oriented Architecture* (SOA) dan *Microservices*
  - 2.2 Bahasa Pemrograman Rust dan Ekosistem *Async*
  - 2.3 Konkurensi, *Redis Distributed Locking* (`SET NX PX` + TTL), dan *Idempotency*
  - 2.4 *Event-Driven Messaging* dengan RabbitMQ dan Pola *Transactional Outbox*
  - 2.5 Keamanan Aplikasi Berbasis Layanan
  - 2.6 Standar Kualitas Perangkat Lunak ISO/IEC 25010:2023
  - 2.7 Penelitian Terdahulu (*State of the Art*)
- **BAB III — ANALISIS DAN PERANCANGAN SISTEM**
  - 3.1 Analisis Kebutuhan Sistem (Fungsional, Non-Fungsional, & Aktor)
  - 3.2 *Use Case Diagram*
  - 3.3 Perancangan Arsitektur *Microservices* (5 Layer)
  - 3.4 Perancangan Komunikasi dan Kontrak Layanan (*Service Contract*)
  - 3.5 *Activity Diagram* Alur Proses Sistem dan Pemulihan Kegagalan
  - 3.6 *Sequence Diagram* & *State Diagram* Alur Transaksi Kritis
  - 3.7 Perancangan Basis Data (*Database-per-Service*)
  - 3.8 Perancangan Infrastruktur (*Deployment Diagram*)
  - 3.9 Perancangan Antarmuka (*Wireframe* 9 Layar)
- **BAB IV — IMPLEMENTASI DAN PENGUJIAN SISTEM**
  - 4.1 Lingkungan Implementasi dan Pengujian (VPS)
  - 4.2 Implementasi Sistem dan Antarmuka Produksi
  - 4.3 Skenario Pengujian Berbasis ISO/IEC 25010:2023
  - 4.4 Hasil Pengujian dan Analisis Pembahasan
  - 4.5 Rekapitulasi Evaluasi ISO/IEC 25010:2023
- **BAB V — PENUTUP**
  - 5.1 Kesimpulan
  - 5.2 Saran Pengembangan Selanjutnya
- **DAFTAR PUSTAKA**
- **LAMPIRAN**

---

## DAFTAR GAMBAR

- **Gambar 3.1** *Use Case Diagram* Sistem *Ticketing Event* FARNOVIX
- **Gambar 3.2** Arsitektur *Microservices* 5-Layer Platform FARNOVIX
- **Gambar 3.3** Topologi *Event-Driven Messaging* RabbitMQ & *Transactional Outbox*
- **Gambar 3.4** *Activity Diagram* Pemesanan Tiket, Penguncian Kuota Terdistribusi, dan Pemulihan Antrean Pesan
- **Gambar 3.5** *Activity Diagram* Registrasi dan Autentikasi Pengguna
- **Gambar 3.6** *Activity Diagram* Pemindaian dan Validasi Tiket Elektronik
- **Gambar 3.7** *Sequence Diagram* Checkout, *Redis Distributed Lock*, Midtrans Snap, & Penerbitan E-Ticket Asinkron
- **Gambar 3.8** *Sequence Diagram* Verifikasi & *Check-in* QR Code HMAC-SHA256 (Staff)
- **Gambar 3.9** *State Diagram* Siklus Hidup Pesanan & Pelepasan Kuota
- **Gambar 3.10** Diagram ERD Entitas Inti *Database-per-Service* (6 Basis Data Terisolasi)
- **Gambar 3.11** *Deployment Diagram* Infrastruktur Produksi FARNOVIX pada VPS Ubuntu
- **Gambar 4.1** Grafik *Throughput* FARNOVIX pada Peningkatan Beban Konkuren (50–500 VU)
- **Gambar 4.2** Grafik Latensi *p95* vs *p99 Tail Latency* pada Beban 50–500 VU (ms)
- **Gambar 4.3** Grafik Konsumsi Memori RAM per *Microservice*: *Idle* vs *Peak* 500 VU (MB)

---

## DAFTAR TABEL

- **Tabel 2.1** Pemetaan Karakteristik dan Sub-Karakteristik Evaluasi ISO/IEC 25010:2023
- **Tabel 2.2** Perbandingan Penelitian Terdahulu (*State of the Art*) dengan FARNOVIX
- **Tabel 3.1** Identifikasi Aktor dan Hak Akses RBAC Platform FARNOVIX
- **Tabel 3.2** Pembagian Tanggung Jawab, Port, dan Basis Data 7 Layanan Rust
- **Tabel 3.3** Kontrak Layanan Sinkron (REST API melalui *API Gateway*)
- **Tabel 3.4** Kontrak *Event* Asinkron (*Routing Key* RabbitMQ & Konsumen)
- **Tabel 3.5** Pemetaan 6 Basis Data Terisolasi (*Database-per-Service*) dan Tabel Aktual
- **Tabel 3.6** Daftar 9 Layar *Wireframe* Hitam-Putih Editable (SVG)
- **Tabel 4.1** Spesifikasi Lingkungan Produksi & Pengujian VPS DigitalOcean
- **Tabel 4.2** Daftar Tangkapan Layar Antarmuka Produksi (`https://farnovix.web.id`)
- **Tabel 4.3** Pemetaan 5 Tahap Skenario Pengujian ke Standar ISO/IEC 25010:2023
- **Tabel 4.4** Hasil Uji Beban Bertahap (*Progressive Load*) 50–500 VU
- **Tabel 4.5** Perbandingan Konsumsi RAM & CPU 7 *Microservices*: *Idle* vs *Peak* 500 VU
- **Tabel 4.6** Perbandingan Hasil *Ticket War* (`LOCK_MODE=none` vs `LOCK_MODE=redis`)
- **Tabel 4.7** Hasil Uji *Fault Injection*, *MTTR*, dan Integritas Antrean RabbitMQ
- **Tabel 4.8** Hasil Uji Pelepasan Otomatis TTL *Redis Distributed Lock* (5.000 ms)
- **Tabel 4.9** Hasil Verifikasi Keamanan Produksi Platform FARNOVIX
- **Tabel 4.10** Matriks Rekapitulasi Evaluasi Kualitas Perangkat Lunak ISO/IEC 25010:2023

---

# BAB I — PENDAHULUAN

## 1.1 Latar Belakang

Pertumbuhan industri hiburan, konser musik, konferensi teknologi, olahraga, dan acara komunitas mendorong kebutuhan akan platform *ticketing event* digital yang mampu melayani lonjakan permintaan ekstrem secara serentak (*high-concurrency flash sales* atau *ticket war*). Pada momen pembukaan penjualan tiket, ratusan hingga ribuan pengguna mengirimkan permintaan pemesanan terhadap kategori tiket yang sama dalam hitungan milidetik. Tanpa mekanisme kontrol konkurensi yang tepat, pola baca-ubah-tulis (*read-modify-write*) pada stok kuota tiket dapat menimbulkan *race condition* yang berujung pada **overselling** (jumlah tiket terjual melebihi kapasitas fisik venue) serta duplikasi transaksi akibat pengiriman ulang permintaan (*retry* jaringan atau klik ganda pengguna) [1], [2].

Di sisi arsitektur perangkat lunak, aplikasi *ticketing* yang dibangun secara **monolitik** menggabungkan seluruh modul—autentikasi, katalog *event*, reservasi kuota, pemrosesan pembayaran, penerbitan QR *e-ticket*, hingga pengiriman email—dalam satu proses tunggal dan satu basis data bersama (*shared database*). Keterikatan erat (*tight coupling*) tersebut memunculkan risiko *single point of failure*: apabila layanan pengiriman email mengalami gangguan atau latensi tinggi dari penyedia eksternal, *thread pool* utama dapat ikut terblokir sehingga seluruh proses pemesanan tiket ikut lumpuh (*cascading failure*) [3], [4].

Selain isolasi kegagalan, pemilihan bahasa pemrograman dan *runtime* layanan sangat memengaruhi efisiensi biaya infrastruktur. Arsitektur *microservices* yang memecah satu aplikasi menjadi banyak proses independen sering kali menyebabkan pembengkakan konsumsi memori RAM ketika dibangun menggunakan *runtime* berbasis *Garbage Collector* (GC) seperti JVM atau Node.js. Pada beban puncak, fase *stop-the-world* pada GC juga berpotensi memicu lonjakan *tail latency* (*p95* dan *p99*) yang menurunkan pengalaman pengguna saat *checkout* [5], [6].

Untuk menjawab permasalahan tersebut, dikembangkan platform *ticketing event* **FARNOVIX** menggunakan arsitektur **microservices berbasis bahasa pemrograman Rust** (*Axum*, *Tokio*, dan *SQLx*) yang dikompilasi menjadi *binary native* tanpa *Garbage Collector*. Sistem didekomposisi menjadi **7 layanan independen** (1 *API Gateway* dan 6 *domain microservices*) dengan pola **database-per-service** pada 6 basis data PostgreSQL terpisah, komunikasi sinkron REST API, pertukaran pesan asinkron melalui **RabbitMQ** dan pola **Transactional Outbox**, serta penguncian terdistribusi **Redis Distributed Locking** (`SET NX PX` dengan TTL) dan *Idempotency Key* pada proses reservasi kuota tiket. Evaluasi menyeluruh dilakukan secara empiris pada lingkungan server VPS produksi mengacu pada standar kualitas perangkat lunak **ISO/IEC 25010:2023** [7].

## 1.2 Rumusan Masalah

Berdasarkan latar belakang di atas, rumusan masalah dalam laporan ini adalah:
1. Bagaimana merancang dan mengimplementasikan arsitektur *microservices* platform *ticketing event* **FARNOVIX** berbasis Rust dengan pola *database-per-service*, *API Gateway* terverifikasi JWT *stateless*, serta komunikasi sinkron (REST) dan asinkron (*RabbitMQ Transactional Outbox*)?
2. Seberapa efektif mekanisme *Redis Distributed Locking* berbasis TTL dan *Idempotency Key* dalam menjaga konsistensi kuota tiket (*0% overselling*), mencegah duplikasi transaksi, dan menghindari *deadlock* pada skenario *ticket war* konkuren?
3. Bagaimana performa (*Performance Efficiency*: *time behaviour*, *capacity*, *resource utilization*) dan ketahanan (*Reliability*: *fault tolerance*, *recoverability*) arsitektur *microservices* Rust FARNOVIX ketika dievaluasi di lingkungan VPS mengacu pada standar **ISO/IEC 25010:2023**?

## 1.3 Batasan Masalah

Agar pembahasan tetap terarah dan terukur, ruang lingkup tugas ini dibatasi pada hal-hal berikut:
1. Arsitektur sistem terdiri dari **7 proses layanan Rust independen** (`api-gateway`, `user-service`, `event-service`, `booking-service`, `payment-service`, `ticket-service`, `notification-service`) dan **6 basis data PostgreSQL terisolasi**, berjalan pada satu server VPS produksi (DigitalOcean 4 vCPU, 7,8 GiB RAM, Ubuntu 22.04.5 LTS) menggunakan manajemen proses `systemd`.
2. Evaluasi kualitas perangkat lunak mengacu pada **3 karakteristik utama dan 6 sub-karakteristik ISO/IEC 25010:2023**: *Performance Efficiency* (*Time Behaviour*, *Capacity*, *Resource Utilization*), *Functional Suitability* (*Functional Correctness*), dan *Reliability* (*Fault Tolerance*, *Recoverability*).
3. Pengujian beban (*load testing*) dilakukan langsung menuju *origin API Gateway* (`http://127.0.0.1:8080`) menggunakan Grafana **k6** hingga 500 *Virtual Users* (VU) guna mengukur kapasitas murni sistem *microservices* tanpa distorsi latensi jaringan publik maupun *rate-limiting* Cloudflare WAF.
4. Untuk mencegah *spam* ke API pihak ketiga selama *benchmark*, mode simulasi pembayaran (`PAYMENT_PROVIDER=mock`) dan pencatatan email lokal digunakan khusus selama tahap pengujian beban, sedangkan mode produksi penuh (Midtrans Snap, Resend Email OTP, Google OAuth 2.0, Cloudflare Turnstile) dipulihkan dan diverifikasi kembali pada tahap akhir.

## 1.4 Tujuan Penelitian

1. Membangun arsitektur *microservices* berbasis Rust pada platform *ticketing event* FARNOVIX dengan isolasi proses, isolasi basis data (*database-per-service*), dan keamanan transaksi berlapis.
2. Mengimplementasikan dan memvalidasi efektivitas *Redis Distributed Locking* + TTL serta *Idempotency Key* dalam mencegah *overselling*, duplikasi transaksi, dan *deadlock* saat *ticket war*.
3. Memperoleh bukti empiris mengenai efisiensi sumber daya (CPU/RAM), kapasitas *throughput*, *tail latency* (*p95*/*p99*), isolasi kegagalan (*fault isolation*), keutuhan pesan (*0% message loss*), dan waktu pemulihan (*MTTR*) sesuai standar **ISO/IEC 25010:2023**.

## 1.5 Manfaat Penelitian

- **Manfaat Akademis:** Memberikan referensi desain empiris dan data pengukuran nyata mengenai penerapan *microservices* berbasis Rust, *Transactional Outbox*, dan *Redis Distributed Locking* dalam domain transaksi berkonkurensi tinggi.
- **Manfaat Praktis:** Menghasilkan platform *ticketing event* siap pakai (`https://farnovix.web.id`) yang hemat biaya infrastruktur VPS (total konsumsi memori 7 layanan < 180 MB pada beban puncak 500 VU) namun tetap tangguh, aman, dan akurat untuk penyelenggara acara.

---

# BAB II — LANDASAN TEORI

## 2.1 *Service-Oriented Architecture* (SOA) dan *Microservices*

*Microservices* merupakan evolusi modern dari *Service-Oriented Architecture* (SOA) yang memecah satu sistem aplikasi besar menjadi sekumpulan layanan kecil yang berfokus pada satu kapabilitas bisnis (*bounded context*), berjalan pada proses independen, dapat dikembangkan dan diterapkan (*deploy*) secara mandiri, serta berkomunikasi melalui mekanisme ringan seperti HTTP/REST atau *message broker* [3], [4].

Berdasarkan tinjauan sistematis pola *deployment* dan komunikasi *microservices* oleh Aksakalli *et al.* [8], arsitektur layanan terdistribusi yang matang menerapkan pola-pola kunci berikut:
1. **API Gateway Pattern:** Menjadi pintu masuk tunggal (*single entry point*) bagi klien untuk menangani *routing*, autentikasi JWT di tepi (*edge*), agregasi status kesehatan (*health check*), dan perlindungan layanan internal.
2. **Database-per-Service Pattern:** Setiap *microservice* memiliki skema atau basis data sendiri yang tidak boleh diakses langsung oleh layanan lain guna menjaga *loose coupling* dan mencegah konflik skema lintas domain [4].
3. **Hybrid Communication (Sinkron & Asinkron):** Komunikasi sinkron (*REST/HTTP*) digunakan untuk operasi baca atau validasi yang membutuhkan respons langsung, sedangkan komunikasi asinkron berbasis *event* (*message broker*) digunakan untuk memisahkan operasi hilir (seperti penerbitan tiket dan pengiriman email) agar kegagalan layanan hilir tidak menghentikan transaksi utama [8].

## 2.2 Bahasa Pemrograman Rust dan Ekosistem *Async*

**Rust** adalah bahasa pemrograman sistem modern yang menawarkan keamanan memori (*memory safety*) dan keamanan konkurensi (*data-race freedom*) pada waktu kompilasi (*compile-time*) melalui sistem kepemilikan (*ownership*) dan peminjaman (*borrowing*) tanpa memerlukan *Garbage Collector* [5]. Ketiadaan GC menghasilkan dua keuntungan kritis untuk *microservices*:
- **Jejak Memori (*Memory Footprint*) Sangat Rendah:** Layanan dapat beroperasi dalam ukuran belasan megabita RAM, jauh lebih hemat dibandingkan *runtime* ber-VM.
- ***Tail Latency* Stabil dan Prediktif:** Tidak terdapat jeda *GC pause* (*stop-the-world*) yang menyebabkan lonjakan latensi persentil atas (*p95* dan *p99*) saat melayani ratusan koneksi serentak [6].

Pada FARNOVIX, ekosistem *async* Rust yang digunakan meliputi:
- **Tokio:** *Asynchronous runtime* berbasis *work-stealing* untuk menangani ribuan *task* I/O non-bloking secara efisien.
- **Axum:** *Web framework* ergonomis di atas *Tower* dan *Hyper* dengan performa routing tinggi dan sistem *middleware* modular.
- **SQLx:** *Async SQL driver* PostgreSQL murni Rust dengan *connection pooling* dan migrasi skema otomatis tersemat (*embedded migrations*).

## 2.3 Konkurensi, *Redis Distributed Locking* (`SET NX PX` + TTL), dan *Idempotency*

Pada skenario *ticket war*, beberapa permintaan pemesanan datang secara bersamaan untuk memeriksa dan mengurangi sisa kuota tiket yang sama. Tanpa sinkronisasi terdistribusi, dua transaksi dapat membaca sisa kuota yang sama sebelum salah satunya melakukan *commit*, menyebabkan *overselling* [1], [2].

**Redis Distributed Locking** menyelesaikan masalah ini dengan mengunci sumber daya kuota tiket (`lock:quota:<ticket_category_id>`) secara atomik di memori Redis menggunakan perintah tunggal:

```text
SET lock:quota:<ticket_category_id> <unique_owner_token> NX PX <ttl_ms>
```

- **`NX` (*Not Exists*):** Kunci hanya diberikan jika belum dipegang *worker* lain (*mutual exclusion*).
- **`PX <ttl_ms>` (*Time-To-Live*):** Menjamin kunci otomatis terlepas jika pemegang kunci mengalami *crash* sebelum sempat memanggil `DEL`, sehingga mencegah ***deadlock* permanen** [9].
- **Pelemparan Aman (*Safe Release* via Lua Script):** Pelepasan kunci memverifikasi kecocokan `<unique_owner_token>` terlebih dahulu secara atomik agar satu proses tidak pernah menghapus kunci milik proses lain.

Sebagai komplemen, pola **Idempotency Key** (`Header: Idempotency-Key`) menyimpan pasangan kunci permintaan dan hasil respons pesanan di basis data. Apabila klien mengirim permintaan identik berulang kali akibat jaringan lambat atau klik ganda, sistem mengembalikan pesanan yang sama tanpa memotong kuota dua kali [2]. Di FARNOVIX, mekanisme ini diperkuat dengan **Defense-in-Depth** melalui *check constraint* di PostgreSQL (`chk_quota_bounds CHECK (reserved + sold <= quota)`).

## 2.4 *Event-Driven Messaging* dengan RabbitMQ dan Pola *Transactional Outbox*

Ketika pembayaran telah terkonfirmasi (*settled*), layanan pembayaran harus memperbarui status pesanan dan memicu penerbitan *e-ticket* QR serta pengiriman email. Jika pembaruan basis data lokal dan penerbitan pesan ke RabbitMQ dilakukan terpisah, kegagalan jaringan di antara keduanya dapat menyebabkan *dual-write inconsistency* (uang sudah terbayar tetapi *e-ticket* tidak pernah terbit) [4].

Pola **Transactional Outbox** mengatasi masalah ini dengan menyimpan *event* domain ke tabel `outbox_events` **di dalam transaksi ACID PostgreSQL yang sama** dengan perubahan status transaksi bisnis. Sebuah *background relay worker* kemudian membaca baris `outbox_events` yang belum terkirim, mempublikasikannya ke *durable topic exchange* RabbitMQ (`farnovix.events`) dengan *publisher confirm*, dan menandainya telah terpublikasi. Di sisi penerima (*consumer*), mekanisme **manual ACK**, tabel deduplikasi `processed_events` (*idempotent consumer*), *requeue* untuk kesalahan sementara, serta *Dead-Letter Exchange* (`farnovix.events.dlx`) menjamin **0% *message loss*** meskipun layanan hilir sempat mati (*downtime*) [4], [10].

## 2.5 Keamanan Aplikasi Berbasis Layanan

Arsitektur *microservices* memerlukan pengamanan berlapis (*zero-trust defense*) pada setiap batas layanan:
1. **JWT *Stateless* (HS256) di API Gateway:** Token autentikasi diverifikasi langsung di *API Gateway* tanpa *database lookup* (`0 ms DB hit`), lalu klaim identitas (`user_id`, `role`, `organizer_id`, `staff_id`) diteruskan ke layanan internal.
2. **Argon2id Password Hashing:** Algoritma pemenang *Password Hashing Competition* yang tahan serangan *GPU cracking* dan *side-channel* untuk menyimpan kredensial pengguna [11].
3. **Verifikasi Identitas & Anti-Bot:** Registrasi dilindungi **Cloudflare Turnstile** (verifikasi server-side terhadap bot) dan **6-digit Email OTP** melalui API *Resend*, serta mendukung **Google OAuth 2.0** (*Authorization Code Flow*).
4. **Integritas Pembayaran (Midtrans Webhook SHA-512):** Setiap notifikasi pembayaran *Midtrans Snap* diverifikasi tanda tangan kriptografinya menggunakan `SHA512(order_id + status_code + gross_amount + server_key)` sebelum mengubah status menjadi `paid`.
5. **Integritas E-Ticket (ISO/IEC 18004 QR + HMAC-SHA256):** Setiap satu tiket fisik/digital memiliki kode unik berformat `FNX|<ticket_code>|<event_id>|<hmac_hex>` yang ditandatangani HMAC-SHA256 sehingga mustahil dipalsukan dan hanya dapat di-*check-in* satu kali secara atomik.

## 2.6 Standar Kualitas Perangkat Lunak ISO/IEC 25010:2023

**ISO/IEC 25010:2023** (*Systems and software Quality Requirements and Evaluation / SQuaRE — Product quality model*) merupakan standar internasional terbaru (pembaruan dari ISO/IEC 25010:2011) yang mendefinisikan model kualitas produk perangkat lunak ke dalam sembilan karakteristik [7]. Untuk mengevaluasi arsitektur *microservices* transaksi berkonkurensi tinggi, penelitian ini memfokuskan evaluasi kuantitatif pada **3 karakteristik dan 6 sub-karakteristik** inti:

**Tabel 2.1** Pemetaan Karakteristik dan Sub-Karakteristik Evaluasi ISO/IEC 25010:2023

| Karakteristik ISO/IEC 25010:2023 | Sub-Karakteristik | Definisi Ringkas dalam Konteks FARNOVIX |
| :--- | :--- | :--- |
| **1. *Performance Efficiency*** | *Time Behaviour* | Kecepatan waktu respons sistem (*avg*, *p95*, *p99 latency*) dan *throughput* (req/s) saat memproses permintaan. |
| **1. *Performance Efficiency*** | *Capacity* | Batas maksimum pengguna konkuren (*Virtual Users*) yang dapat dilayani dengan *error rate* tetap rendah (< 1%). |
| **1. *Performance Efficiency*** | *Resource Utilization* | Efisiensi penggunaan CPU (%) dan jejak memori RAM (MB) per layanan saat *idle* maupun beban puncak. |
| **2. *Functional Suitability*** | *Functional Correctness* | Tingkat ketepatan hasil transaksi: **0 *overselling*** kuota tiket dan **0 duplikasi** pesanan pada pemesanan serentak. |
| **3. *Reliability*** | *Fault Tolerance* | Kemampuan layanan inti tetap beroperasi normal (`200 OK`) meskipun layanan hilir mengalami kegagalan (*fault isolation*). |
| **3. *Reliability*** | *Recoverability* | Kecepatan pemulihan layanan (*MTTR*), keutuhan pesan antrean (*0% message loss*), dan pelepasan otomatis *lock* TTL (*anti-deadlock*). |

## 2.7 Penelitian Terdahulu (*State of the Art*)

Untuk memosisikan kontribusi dan kebaruan (*novelty*) rancangan platform **FARNOVIX**, dilakukan perbandingan terhadap empat studi rujukan terkait arsitektur *microservices*, efisiensi bahasa pemrograman, dan evaluasi kualitas berbasis standar ISO/IEC 25010:

**Tabel 2.2** Perbandingan Penelitian Terdahulu (*State of the Art*) dengan FARNOVIX

| Peneliti & Tahun | Fokus Kajian | Teknologi / Metode | Kelebihan Utama | Kesenjangan (*Gap*) yang Dijawab FARNOVIX |
| :--- | :--- | :--- | :--- | :--- |
| **Aksakalli *et al.* (2021)** [8] | Tinjauan sistematis pola *deployment* & komunikasi *microservices* | *Systematic Literature Review* (REST, Broker, *Database-per-Service*) | Memetakan taksonomi pola komunikasi sinkron–asinkron secara komprehensif | Bersifat konseptual/tinjauan; tidak menguji implementasi empiris pada skenario *ticket war* berkonkurensi tinggi |
| **Pereira *et al.* (2021)** [6] | Pemeringkatan efisiensi memori, waktu eksekusi, & energi bahasa pemrograman | *Benchmark* 27 bahasa (*Rust, C, Java, Go, Node.js*, dll.) | Membuktikan **Rust** berada di peringkat teratas efisiensi waktu, energi, dan memori tanpa GC | Berfokus pada *micro-benchmark* algoritmik, belum mengevaluasi sistem *microservices* terdistribusi nyata |
| **Blinowski *et al.* (2022)** [16] | Evaluasi performa & skalabilitas arsitektur Monolitik vs *Microservices* | *Spring Boot / .NET*, pengujian beban konkuren (*response time & throughput*) | Menunjukkan *trade-off* latensi jaringan & *overhead* memori *microservices* ber-GC | Menggunakan *runtime* ber-GC dengan jejak RAM tinggi; belum menguji *distributed locking* dan *fault injection* pesan asinkron |
| **Estdale & Georgiadou (2018)** [17] | Penerapan model kualitas ISO/IEC 25010 pada evaluasi produk perangkat lunak | Pemetaan karakteristik & sub-karakteristik *SQuaRE* | Menyediakan kerangka pemetaan metrik kualitas perangkat lunak yang terstandar | Menggunakan edisi 2011 dan belum memetakan metrik *distributed lock TTL*, *MTTR*, dan *zero message loss* pada *ticketing* |
| **FARNOVIX (Penelitian Ini, 2026)** | Ketahanan, anti-*overselling*, & efisiensi sumber daya *ticketing microservices* | **7 Rust Services**, 6 PostgreSQL DB, **Redis Lock TTL**, **RabbitMQ Outbox**, k6 | **RAM 11,95 MB/service**, **2.118 req/s**, **0% oversell**, **MTTR 0,33s**, **0% message loss** | Menggabungkan *native* Rust tanpa GC, *Redis Distributed Locking*, *Transactional Outbox*, dan evaluasi **ISO/IEC 25010:2023** di VPS produksi |

Dari **Tabel 2.2** terlihat bahwa kebaruan penelitian ini terletak pada integrasi menyeluruh antara **efisiensi *native* Rust** untuk 7 *microservices* produksi, **mekanisme *defense-in-depth* anti-*overselling*** (*Redis Distributed Locking* + *Idempotency Key* + *PostgreSQL Check Constraint*), **ketahanan asinkron *Transactional Outbox* RabbitMQ**, serta **validasi empiris kuantitatif pada 6 sub-karakteristik ISO/IEC 25010:2023**.

---

# BAB III — ANALISIS DAN PERANCANGAN SISTEM

## 3.1 Analisis Kebutuhan Sistem

### 3.1.1 Identifikasi Aktor Sistem

Platform **FARNOVIX** melayani empat peran pengguna dengan pembatasan hak akses berbasis *Role-Based Access Control* (RBAC) yang diverifikasi secara *stateless* melalui JWT:

**Tabel 3.1** Identifikasi Aktor dan Hak Akses RBAC Platform FARNOVIX

| Aktor | Hak Akses & Peran Utama |
| :--- | :--- |
| **1. Pelanggan (*Customer*)** | Melakukan registrasi dan login akun, menjelajahi katalog acara, memesan dan membayar tiket melalui *Midtrans Snap*, menerapkan kode *voucher*, mengelola tiket elektronik (*melihat, mengunduh, mencetak Multi-QR*), serta mengajukan pengembalian dana (*refund*). *(Pengunjung tanpa akun tetap dapat menjelajahi katalog dan mencari pesanan tamu).* |
| **2. Penyelenggara Acara (*Event Organizer*)** | Melakukan registrasi dan login penyelenggara (`PT Farnovix Ticketing`), mengelola data acara dan kuota kategori tiket, mengelola *voucher* promosi dan tiket undangan, mengelola akun staf pemeriksa tiket, memantau laporan penjualan, serta mengajukan pencairan dana (*withdrawal*). |
| **3. Staf Pemeriksa Tiket (*Check-in Staff*)** | Melakukan login ke antarmuka pemindai *mobile*, memindai dan memvalidasi kode QR tiket elektronik menggunakan tanda tangan kriptografi HMAC-SHA256 secara atomik sekali pakai, memantau riwayat pemeriksaan tiket, serta memperbarui kata sandi akun. |
| **4. Administrator** | Melakukan login konsol administrasi, mengelola pengguna, penyelenggara, acara, kategori, serta konten *storefront* dan blog, memverifikasi pengembalian dana dan pencairan saldo, memeriksa *audit log*, serta memantau kesehatan dan topologi *microservices* secara *real-time* (`/arct`). |

### 3.1.2 Kebutuhan Fungsional & Non-Fungsional

- **Kebutuhan Fungsional Inti:**
  1. Autentikasi multi-metode (Email + Password Argon2id, verifikasi 6-digit Email OTP via Resend, Google OAuth 2.0) dengan proteksi anti-bot Cloudflare Turnstile.
  2. Manajemen katalog *event*, kategori tiket, pencarian populer, dan aset *storefront* dinamis (Hero Carousel, Promo Banners, Farnovix Screen, Featured Cities, Payment Methods).
  3. Reservasi kuota tiket berkonkurensi tinggi dengan penguncian *Redis Distributed Lock*, *hold* 10 menit, *Idempotency Key*, validasi *voucher*, serta pelepasan kuota otomatis saat pembatalan atau kedaluwarsa.
  4. Pembayaran terintegrasi *Midtrans Snap* (QRIS, Virtual Account, E-Wallet, Kartu) dengan verifikasi *webhook* SHA-512 dan penerbitan asinkron 1 QR unik bertanda tangan HMAC-SHA256 untuk setiap tiket.
  5. Pengiriman email E-Ticket HTML berpola yang konsisten dengan tampilan web dan gambar PNG *portrait* unduhan, serta *check-in* atomik anti-duplikasi.
- **Kebutuhan Non-Fungsional (Target ISO/IEC 25010:2023):**
  1. *Time Behaviour & Capacity:* *p95 latency* < 500 ms, *p99 latency* < 1.000 ms, *error rate* < 1% hingga 500 VU konkuren.
  2. *Resource Utilization:* Konsumsi memori rata-rata < 50 MB per *microservice* pada beban puncak.
  3. *Functional Correctness:* **0 *overselling*** dan **0 duplikasi** pesanan pada simulasi *ticket war* konkuren.
  4. *Fault Tolerance & Recoverability:* **0% *cascading failure*** saat layanan hilir berhenti, **MTTR < 5 detik**, **0% *message loss*** di RabbitMQ, dan bebas *deadlock* TTL.

---

## 3.2 *Use Case Diagram*

Pemodelan fungsional sistem **FARNOVIX** disusun mengikuti standar *Unified Modeling Language* (UML 2.5), di mana setiap *use case* direpresentasikan menggunakan frasa kata kerja aktif transitif di dalam batas sistem (*system boundary*). Seluruh keempat aktor (**Pelanggan**, **Penyelenggara Acara**, **Staf Pemeriksa Tiket**, dan **Administrator**) terhubung secara terpusat pada *use case* **Melakukan Login** untuk mengakses fitur sesuai hak akses RBAC masing-masing, dilengkapi relasi ketergantungan wajib (`«include»`) dan perluasan opsional (`«extend»`):

```mermaid
flowchart LR
    CUST["Pelanggan (Customer)"]
    ORG["Penyelenggara Acara (Event Organizer)"]
    STAFF["Staf Pemeriksa Tiket (Check-in Staff)"]
    ADMIN["Administrator"]

    subgraph SYS["Sistem Ticketing Event FARNOVIX"]
        UC01(["Melakukan Login"])
        UC02(["Melakukan Registrasi Akun"])
        UC02A(["Memverifikasi Kode OTP Email"])

        UC03(["Menjelajahi Katalog Acara"])
        UC04(["Memesan Tiket Acara"])
        UC04A(["Melakukan Pembayaran Tiket"])
        UC04B(["Menerapkan Kode Voucher"])
        UC05(["Mengelola Tiket Elektronik"])
        UC06(["Mengajukan Pengembalian Dana"])

        UC07(["Mengelola Data Acara dan Kuota Tiket"])
        UC08(["Mengelola Voucher dan Tiket Undangan"])
        UC09(["Mengelola Akun Staf Pemeriksa"])
        UC10(["Memantau Penjualan dan Pencairan Dana"])

        UC11(["Memindai dan Memvalidasi Kode QR Tiket"])
        UC12(["Memantau Riwayat Pemeriksaan Tiket"])

        UC13(["Mengelola Pengguna, Acara, dan Konten"])
        UC14(["Memverifikasi Pengembalian dan Pencairan Dana"])
        UC15(["Memantau Kesehatan dan Arsitektur Layanan"])
    end

    %% Seluruh empat aktor terhubung ke Melakukan Login
    CUST --- UC01
    ORG --- UC01
    STAFF --- UC01
    ADMIN --- UC01

    %% Asosiasi Pelanggan
    CUST --- UC02
    CUST --- UC03
    CUST --- UC04
    CUST --- UC05
    CUST --- UC06

    %% Asosiasi Penyelenggara Acara
    ORG --- UC02
    ORG --- UC07
    ORG --- UC08
    ORG --- UC09
    ORG --- UC10

    %% Asosiasi Staf Pemeriksa Tiket
    STAFF --- UC11
    STAFF --- UC12

    %% Asosiasi Administrator
    ADMIN --- UC13
    ADMIN --- UC14
    ADMIN --- UC15

    %% Relasi Standar UML «include» dan «extend»
    UC02 -.->|"«include»"| UC02A
    UC04 -.->|"«include»"| UC04A
    UC04B -.->|"«extend»"| UC04
```

*Gambar 3.1 Use Case Diagram Sistem Ticketing Event FARNOVIX.*

Keterangan relasi fungsional pada **Gambar 3.1**:
1. **Autentikasi Terpusat (`Melakukan Login`):** Diakses oleh seluruh empat aktor (mendukung kredensial kata sandi terenkripsi *Argon2id* maupun autentikasi *Google OAuth 2.0* untuk pelanggan), yang selanjutnya menerbitkan token JWT *stateless* sesuai peran pengguna.
2. **Relasi `«include»`:** Proses *Melakukan Registrasi Akun* secara wajib menyertakan tahapan *Memverifikasi Kode OTP Email*, sedangkan proses *Memesan Tiket Acara* secara wajib menyertakan tahapan *Melakukan Pembayaran Tiket* agar tiket elektronik dapat diterbitkan.
3. **Relasi `«extend»`:** *Use case* *Menerapkan Kode Voucher* bersifat opsional yang memperluas alur *Memesan Tiket Acara* apabila pelanggan memasukkan kode potongan harga yang valid.

---

## 3.3 Perancangan Arsitektur *Microservices* (5 Layer)

Sistem **FARNOVIX** menerapkan arsitektur *microservices* berlapis (*5-layer service architecture*) yang memisahkan gerbang masuk, layanan domain bisnis, penyimpanan data terisolasi (*database-per-service*), infrastruktur *broker/cache*, serta layanan eksternal pihak ketiga:

```mermaid
flowchart TD
    subgraph L1["Layer 1 — Client & Edge Security"]
        SPA["Web Client SPA (React 18 + Vite + Tailwind)"]
        EDGE["Cloudflare TLS/WAF + Nginx Reverse Proxy (:443)"]
    end

    subgraph L2["Layer 2 — Gateway & Observability"]
        GW["API Gateway — Rust Axum (:8080) | Stateless JWT Verify · Routing · SSE /arct"]
    end

    subgraph L3["Layer 3 — Enam Domain Microservices Rust (systemd farnovix@*)"]
        S1["user-service (:8081) | Auth · OTP · OAuth · RBAC"]
        S2["event-service (:8082) | Events · CMS · Blog · Cache"]
        S3["booking-service (:8083) | Quota Lock · Hold · Voucher"]
        S4["payment-service (:8084) | Midtrans · SHA-512 · Outbox"]
        S5["ticket-service (:8085) | HMAC QR · Atomic Check-in"]
        S6["notification-service (:8086) | Resend Email · Contact"]
    end

    subgraph L4["Layer 4 — Database-per-Service, Distributed Lock & Event Broker"]
        DB1[("farnovix_user_db")]
        DB2[("farnovix_event_db")]
        DB3[("farnovix_booking_db")]
        DB4[("farnovix_payment_db")]
        DB5[("farnovix_ticket_db")]
        DB6[("farnovix_notification_db")]
        REDIS[("Redis 6 (:6379) | SET NX PX Lock + Read Cache")]
        RMQ[["RabbitMQ 3.9 (:5672) | Topic farnovix.events + DLX"]]
    end

    subgraph L5["Layer 5 — Integrasi Eksternal Inti"]
        EXT1["Google OAuth 2.0 & Cloudflare Turnstile"]
        EXT2["Midtrans Snap Payment Gateway"]
        EXT3["Resend Transactional Email API"]
    end

    SPA --> EDGE --> GW
    GW --> S1
    GW --> S2
    GW --> S3
    GW --> S4
    GW --> S5
    GW --> S6

    S1 --> DB1
    S2 --> DB2
    S3 --> DB3
    S4 --> DB4
    S5 --> DB5
    S6 --> DB6

    S2 -.-> REDIS
    S3 <--> REDIS

    S2 -.->|"Outbox: ticket_quota.synced"| RMQ
    S4 -.->|"Outbox: payment.completed"| RMQ
    S5 -.->|"Outbox: ticket.issued"| RMQ
    RMQ -.->|"Consume"| S3
    RMQ -.->|"Consume"| S5
    RMQ -.->|"Consume"| S6

    S1 --> EXT1
    S4 <--> EXT2
    S6 --> EXT3
```

*Gambar 3.2 Arsitektur Microservices 5-Layer Platform FARNOVIX.*

### Tabel Pembagian Tanggung Jawab 7 Layanan Rust

**Tabel 3.2** Pembagian Tanggung Jawab, Port, dan Basis Data 7 Layanan Rust

| No | Layanan (*Unit systemd*) | Port | Basis Data Terisolasi | Tanggung Jawab Utama |
| :---: | :--- | :---: | :--- | :--- |
| 1 | `api-gateway` | `:8080` | — *(Stateless)* | *Reverse proxy* internal, verifikasi JWT *stateless*, *health aggregation*, pemantauan `/proc`, & stream SSE `/arct`. |
| 2 | `user-service` | `:8081` | `farnovix_user_db` | Registrasi Argon2id, Email OTP, Google OAuth 2.0, Cloudflare Turnstile, profil organizer/staf, RBAC, & *audit log*. |
| 3 | `event-service` | `:8082` | `farnovix_event_db` | Katalog *event*, kategori tiket, *storefront CMS*, blog, pencarian populer, Redis read cache, & *outbox* sinkronisasi kuota. |
| 4 | `booking-service` | `:8083` | `farnovix_booking_db` | Reservasi kuota atomik via *Redis Distributed Lock*, *hold* 10 menit, *Idempotency Key*, validasi *voucher*, & pembatalan. |
| 5 | `payment-service` | `:8084` | `farnovix_payment_db` | Pembuatan transaksi *Midtrans Snap*, verifikasi *webhook* SHA-512, *Transactional Outbox*, *wallet ledger*, *refund*, & *withdrawal*. |
| 6 | `ticket-service` | `:8085` | `farnovix_ticket_db` | Konsumen `payment.completed`, penerbitan 1 QR unik per tiket bertanda tangan HMAC-SHA256, & *check-in* atomik gerbang. |
| 7 | `notification-service` | `:8086` | `farnovix_notification_db` | Konsumen `payment.completed` & `ticket.issued`, pengiriman email HTML E-Ticket ber-QR CID via Resend, & pesan kontak. |

---

## 3.4 Perancangan Komunikasi dan Kontrak Layanan (*Service Contract*)

### 3.4.1 Komunikasi Sinkron (REST API melalui API Gateway)

Seluruh permintaan klien melewati *prefix* `/api/v1` pada `api-gateway:8080` dengan format respons JSON terstandarisasi (`{ "success": true|false, "data": ..., "error": ... }`):

**Tabel 3.3** Kontrak Layanan Sinkron (REST API melalui *API Gateway*)

| Domain | Method & Endpoint | Layanan Tujuan | Autentikasi / Proteksi | Fungsi Utama |
| :--- | :--- | :--- | :--- | :--- |
| **Auth** | `POST /api/v1/auth/register` | `user-service` | Turnstile + Email OTP | Mendaftarkan akun baru & mengirim 6-digit OTP |
| **Auth** | `POST /api/v1/auth/login` | `user-service` | Turnstile + Argon2id | Autentikasi kredensial & menerbitkan JWT |
| **Auth** | `GET /api/v1/auth/google/redirect` | `user-service` | OAuth 2.0 Code Flow | Masuk/daftar instan dengan akun Google |
| **Event** | `GET /api/v1/events` & `/events/slug/:slug` | `event-service` | Publik (+ Redis Cache) | Menampilkan katalog & detail *event* aktif |
| **Event** | `GET /api/v1/storefront` | `event-service` | Publik (+ Redis Cache) | Memuat banner, Farnovix Screen, kota, & logo bayar |
| **Booking** | `POST /api/v1/bookings` | `booking-service` | `Idempotency-Key` + Redis Lock | Reservasi kuota tiket (hold 10 menit) anti-*oversell* |
| **Booking** | `POST /api/v1/vouchers/validate` | `booking-service` | Publik / JWT | Validasi kode promo & perhitungan diskon nyata |
| **Booking** | `POST /api/v1/bookings/:code/cancel` | `booking-service` | JWT / Order Code | Membatalkan pesanan *pending* & melepas kuota |
| **Payment** | `POST /api/v1/payments/charge` | `payment-service` | `Idempotency-Key` + Signature | Membuat transaksi *Midtrans Snap* (`snap_token`) |
| **Payment** | `POST /api/v1/payments/webhook/midtrans` | `payment-service` | Verifikasi **SHA-512** | Menerima *settlement* Midtrans & memicu *Outbox* |
| **Ticket** | `GET /api/v1/tickets/order/:code` | `ticket-service` | JWT / Guest Lookup | Mengambil daftar E-Ticket & payload QR HMAC |
| **Ticket** | `POST /api/v1/tickets/scan` | `ticket-service` | JWT Role `Staff`/`Organizer` | Verifikasi HMAC-SHA256 & *check-in* atomik 1x |
| **Health** | `GET /api/v1/health/services` | `api-gateway` | Publik | Agregasi status kesehatan 7 *microservices* |

### 3.4.2 Komunikasi Asinkron (*Event-Driven* RabbitMQ & *Transactional Outbox*)

Untuk memutus ketergantungan waktu-nyata antar layanan dan menjamin *zero message loss*, FARNOVIX menggunakan *durable topic exchange* **`farnovix.events`** dan *dead-letter exchange* **`farnovix.events.dlx`** dengan mekanisme *publisher confirm* serta *manual ACK*:

```mermaid
flowchart LR
    subgraph PUB["Producers (Transactional Outbox Relay)"]
        P_EV["event-service"]
        P_PAY["payment-service"]
        P_TKT["ticket-service"]
        P_USR["user-service"]
    end

    EX[["Topic Exchange: farnovix.events (durable)"]]
    DLX[["Direct DLX: farnovix.events.dlx"]]

    subgraph QUEUES["Durable Queues + Dead-Letter Queues"]
        Q1["booking.events_sync (+ .dlq)"]
        Q2["ticket.payment_events (+ .dlq)"]
        Q3["notification.dispatch (+ .dlq)"]
    end

    subgraph SUB["Idempotent Consumers (processed_events + Manual ACK)"]
        C_BK["booking-service"]
        C_TKT["ticket-service"]
        C_NTF["notification-service"]
    end

    P_EV -->|"ticket_quota.synced"| EX
    P_PAY -->|"payment.completed / refund.approved"| EX
    P_TKT -->|"ticket.issued / invitation.sent"| EX
    P_USR -->|"auth.reset_password"| EX

    EX -->|"ticket_quota.synced / payment.completed / refund.approved"| Q1 --> C_BK
    EX -->|"payment.completed / refund.approved"| Q2 --> C_TKT
    EX -->|"payment.completed / ticket.issued / invitation.sent / auth.reset_password"| Q3 --> C_NTF

    Q1 -.->|"Poison Message (Reject)"| DLX
    Q2 -.->|"Poison Message (Reject)"| DLX
    Q3 -.->|"Poison Message (Reject)"| DLX
```

*Gambar 3.3 Topologi Event-Driven Messaging RabbitMQ & Transactional Outbox.*

**Tabel 3.4** Kontrak *Event* Asinkron (*Routing Key* RabbitMQ & Konsumen)

| Routing Key | Producer | Consumer Queue | Tujuan Bisnis |
| :--- | :--- | :--- | :--- |
| `ticket_quota.synced` | `event-service` | `booking.events_sync` | Sinkronisasi replika kuota tiket lokal di `booking_db` |
| `payment.completed` | `payment-service` | `ticket.payment_events`, `booking.events_sync`, `notification.dispatch` | Konversi *reserved* → *sold*, terbitkan QR HMAC, & kirim bukti bayar |
| `ticket.issued` | `ticket-service` | `notification.dispatch` | Mengirim email HTML E-Ticket Portrait + lampiran QR PNG (CID) |
| `refund.approved` | `payment-service` | `booking.events_sync`, `ticket.payment_events` | Membatalkan tiket terkait & mengembalikan kuota bila berlaku |
| `invitation.sent` | `ticket-service` | `notification.dispatch` | Mengirim email E-Ticket undangan VIP dari penyelenggara |
| `auth.reset_password` | `user-service` | `notification.dispatch` | Mengirim tautan aman pengaturan ulang kata sandi |

---

## 3.5 *Activity Diagram* Alur Proses Sistem dan Pemulihan Kegagalan

Pemodelan *Activity Diagram* disusun mengacu pada standar UML 2.5 dengan membagi aktivitas ke dalam partisi tanggung jawab (*swimlane*), menggunakan frasa kata kerja aktif yang seragam pada setiap *action node*, serta menggunakan notasi *guard condition* (`[kondisi]`) pada setiap percabangan *decision node*.

### 3.5.1 *Activity Diagram* Pemesanan Tiket, Penguncian Kuota Terdistribusi, dan Pemulihan Antrean Pesan

```mermaid
flowchart TD
    subgraph SW_CUST["Pelanggan (Customer)"]
        START(("Mulai")) --> A1["Memilih Acara, Kategori, dan Jumlah Tiket"]
        A1 --> A2["Mengisi Data Pembeli, Peserta, dan Kode Voucher"]
        A2 --> A3["Mengirimkan Permintaan Reservasi Tiket"]
        P_UI["Menyelesaikan Pembayaran pada Antarmuka Pembayaran"]
        T_VIEW["Mengakses, Mengunduh, atau Mencetak Tiket Elektronik"]
        END_NODE(("Selesai"))
    end

    subgraph SW_BOOK["Layanan Pemesanan (Booking Service & Redis)"]
        A3 --> B1["Memeriksa Kunci Idempotensi Transaksi"]
        B1 --> D1{"Permintaan Pernah Diproses?"}
        D1 -->|"[Sudah Ada]"| R_IDEM["Mengembalikan Data Pesanan Sebelumnya"]
        D1 -->|"[Belum Ada]"| B2["Mengakuisisi Kunci Terdistribusi Kuota Tiket pada Redis"]
        B2 --> D2{"Kunci Berhasil Diperoleh?"}
        D2 -->|"[Gagal]"| E_BUSY["Mengembalikan Penolakan Antrean Sibuk"]
        D2 -->|"[Berhasil]"| B3["Memvalidasi Sisa Kuota Tiket dan Kode Voucher"]
        B3 --> D3{"Kuota Tiket Mencukupi?"}
        D3 -->|"[Tidak Mencukupi]"| B4["Melepaskan Kunci Terdistribusi dan Menolak Pesanan"]
        D3 -->|"[Mencukupi]"| B5["Menahan Kuota Sementara (10 Menit), Menyimpan Pesanan, dan Melepaskan Kunci"]
    end

    subgraph SW_PAY["Layanan Pembayaran (Payment Service & Midtrans)"]
        B5 --> P1["Membuat Transaksi Pembayaran dan Token Pembayaran"]
        P1 --> P_UI
        P_UI --> D4{"Status Pembayaran Sebelum Batas Waktu?"}
        D4 -->|"[Dibatalkan / Kedaluwarsa]"| P_REL["Membatalkan Pesanan dan Mengembalikan Kuota Tiket"]
        D4 -->|"[Terbayar]"| P2["Menerima Notifikasi Pembayaran dan Memverifikasi Tanda Tangan Digital"]
        P2 --> D5{"Tanda Tangan Digital Valid?"}
        D5 -->|"[Tidak Valid]"| E_SIG["Menolak Notifikasi Pembayaran Tidak Sah"]
        D5 -->|"[Valid]"| P3["Memperbarui Status Lunas dan Mencatat Pesan pada Tabel Outbox"]
    end

    subgraph SW_ASYNC["Layanan Tiket & Notifikasi (RabbitMQ Consumer)"]
        P3 --> M1["Mempublikasikan Kejadian Pembayaran Selesai ke Antrean Pesan"]
        M1 --> D6{"Layanan Hilir Aktif?"}
        D6 -->|"[Tidak Aktif]"| M2["Menahan Pesan pada Antrean Persisten Hingga Layanan Pulih"] --> D6
        D6 -->|"[Aktif]"| T1["Menerbitkan Tiket Elektronik dan Kode QR Bertanda Tangan Digital"]
        T1 --> N1["Mengirimkan Surat Elektronik Tiket Elektronik kepada Pelanggan"]
    end

    R_IDEM --> END_NODE
    E_BUSY --> END_NODE
    B4 --> END_NODE
    P_REL --> END_NODE
    E_SIG --> END_NODE
    N1 --> T_VIEW --> END_NODE
```

*Gambar 3.4 Activity Diagram Pemesanan Tiket, Penguncian Kuota Terdistribusi, dan Pemulihan Antrean Pesan.*

### 3.5.2 *Activity Diagram* Registrasi dan Autentikasi Pengguna

```mermaid
flowchart TD
    subgraph SW_USR["Pengguna (Aktor Sistem)"]
        S(("Mulai")) --> U1["Membuka Halaman Autentikasi"]
        U1 --> D_METH{"Metode Autentikasi?"}
        U_FORM["Mengisi Formulir Kredensial dan Verifikasi Keamanan"]
        U_OTP["Memasukkan Kode Verifikasi OTP Enam Digit"]
        U_DASH["Masuk ke Halaman Utama Sesuai Hak Akses Peran"]
        E(("Selesai"))
    end

    subgraph SW_AUTH["Layanan Pengguna (API Gateway & User Service)"]
        A_OAUTH["Memproses Kode Otorisasi dan Memuat Profil Akun"]
        A_TURN["Memeriksa Token Verifikasi Anti-Bot"]
        D_TURN{"Verifikasi Anti-Bot Valid?"}
        E_BOT["Menolak Permintaan Otomatis"]
        D_MODE{"Jenis Permintaan?"}

        L1["Memverifikasi Kecocokan Kata Sandi Terenkripsi"]
        D_CRED{"Kredensial Valid?"}
        E_CRED["Menampilkan Pesan Kesalahan Kredensial"]

        R1["Mengenkripsi Kata Sandi dan Membuat Kode OTP (Masa Berlaku 5 Menit)"]
        R2["Memvalidasi Kecocokan dan Masa Berlaku Kode OTP"]
        D_OTP{"Kode OTP Valid?"}
        R_ERR["Menampilkan Pesan Kode Tidak Valid atau Opsi Kirim Ulang"]
        R_ACT["Mengaktifkan Status Verifikasi Akun Pengguna"]

        A_JWT["Menerbitkan Token Akses JWT"]
    end

    subgraph SW_EXT["Penyedia Eksternal (Google OAuth, Turnstile, & Resend)"]
        X_GOOG["Mengautentikasi Akun Google Pengguna"]
        X_CF["Memvalidasi Tantangan Keamanan Cloudflare Turnstile"]
        X_MAIL["Mengirimkan Surat Elektronik Berisi Kode OTP"]
    end

    D_METH -->|"[Google OAuth 2.0]"| X_GOOG --> A_OAUTH --> A_JWT
    D_METH -->|"[Email dan Kata Sandi]"| U_FORM --> A_TURN --> X_CF --> D_TURN

    D_TURN -->|"[Tidak Valid]"| E_BOT --> E
    D_TURN -->|"[Valid]"| D_MODE

    D_MODE -->|"[Login]"| L1 --> D_CRED
    D_CRED -->|"[Tidak Valid]"| E_CRED --> E
    D_CRED -->|"[Valid]"| A_JWT

    D_MODE -->|"[Registrasi]"| R1 --> X_MAIL --> U_OTP --> R2 --> D_OTP
    D_OTP -->|"[Tidak Valid]"| R_ERR --> U_OTP
    D_OTP -->|"[Valid]"| R_ACT --> A_JWT

    A_JWT --> U_DASH --> E
```

*Gambar 3.5 Activity Diagram Registrasi dan Autentikasi Pengguna.*

### 3.5.3 *Activity Diagram* Pemindaian dan Validasi Tiket Elektronik

```mermaid
flowchart TD
    subgraph SW_STF["Staf Pemeriksa Tiket (Check-in Staff)"]
        S(("Mulai")) --> ST1["Memilih Acara yang Ditugaskan pada Antarmuka Pemindai"]
        ST1 --> ST2["Memindai Kode QR Tiket atau Memasukkan Kode Tiket"]
        ST_RES["Menerima Status Validasi Pemeriksaan Tiket"]
        END_SCAN(("Selesai"))
    end

    subgraph SW_GW["Gerbang Layanan (API Gateway)"]
        ST2 --> G1["Memverifikasi Token Akses JWT dan Hak Akses Peran"]
        G1 --> D_ROLE{"Token dan Peran Valid?"}
        D_ROLE -->|"[Tidak Valid]"| G_DENY["Menolak Permintaan Tanpa Otorisasi"]
    end

    subgraph SW_TKT["Layanan Tiket (Ticket Service & Basis Data)"]
        D_ROLE -->|"[Valid]"| T1["Memverifikasi Tanda Tangan Kriptografi Kode QR dan Identitas Acara"]
        T1 --> D_HMAC{"Tanda Tangan dan Acara Sesuai?"}
        D_HMAC -->|"[Tidak Sesuai]"| R_INV["Mencatat Riwayat Pemindaian Tidak Sah"]
        D_HMAC -->|"[Sesuai]"| T2["Memperbarui Status Kehadiran Tiket Secara Atomik"]
        T2 --> D_USED{"Tiket Belum Pernah Digunakan?"}
        D_USED -->|"[Sudah Digunakan]"| R_DUP["Mencatat Riwayat Pemindaian Duplikat dan Menolak Akses"]
        D_USED -->|"[Belum Digunakan]"| R_OK["Mencatat Riwayat Kehadiran Valid dan Mengizinkan Akses Masuk"]
    end

    G_DENY --> ST_RES
    R_INV --> ST_RES
    R_DUP --> ST_RES
    R_OK --> ST_RES
    ST_RES --> END_SCAN
```

*Gambar 3.6 Activity Diagram Pemindaian dan Validasi Tiket Elektronik.*

---

## 3.6 *Sequence Diagram* & *State Diagram* Alur Transaksi Kritis

### 3.6.1 *Sequence Diagram* Checkout, *Redis Distributed Lock*, Midtrans Snap, & Penerbitan E-Ticket Asinkron

```mermaid
sequenceDiagram
    autonumber
    actor User as Customer (React SPA)
    participant GW as API Gateway (:8080)
    participant BK as booking-service (:8083)
    participant RD as Redis 6 (:6379)
    participant PAY as payment-service (:8084)
    participant MID as Midtrans Snap
    participant RMQ as RabbitMQ (farnovix.events)
    participant TKT as ticket-service (:8085)
    participant NTF as notification-service (:8086)

    User->>GW: POST /api/v1/bookings (Idempotency-Key)
    GW->>BK: Forward Request + Verified Claims
    BK->>RD: SET lock:quota:{id} {token} NX PX 5000
    alt Lock Gagal / Kuota Habis
        RD-->>BK: nil / quota exceeded
        BK-->>User: HTTP 409 Conflict (Stok Habis)
    else Lock Diperoleh
        RD-->>BK: OK
        BK->>BK: Cek Idempotency + TX PostgreSQL (reserved += qty, hold 10m)
        BK->>RD: Lua Safe-DEL lock:quota:{id}
        BK-->>User: HTTP 201 Created (orderCode + paymentSignature)
    end

    User->>GW: POST /api/v1/payments/charge
    GW->>PAY: Forward Charge Request
    PAY->>MID: Create Snap Transaction (gross_amount, order_id)
    MID-->>PAY: snap_token + redirect_url
    PAY-->>User: Buka Popup Midtrans Snap (QRIS / VA / E-Wallet)

    User->>MID: Selesaikan Pembayaran
    MID->>GW: POST /api/v1/payments/webhook/midtrans
    GW->>PAY: Forward Webhook
    PAY->>PAY: Verifikasi Signature SHA-512 + TX Update PAID + Insert outbox_events
    PAY-->>MID: HTTP 200 OK

    PAY--)RMQ: Outbox Relay Publish (payment.completed)
    RMQ--)TKT: Deliver payment.completed
    TKT->>TKT: Generate 1 QR Unik per Tiket (HMAC-SHA256) + Manual ACK
    TKT--)RMQ: Publish (ticket.issued)
    RMQ--)NTF: Deliver ticket.issued
    NTF->>NTF: Render HTML Portrait E-Ticket + Kirim via Resend API + Manual ACK
```

*Gambar 3.7 Sequence Diagram Checkout, Redis Distributed Lock, Midtrans Snap, & Penerbitan E-Ticket Asinkron.*

### 3.6.2 *Sequence Diagram* Verifikasi & *Check-in* QR Code HMAC-SHA256 (Staff)

```mermaid
sequenceDiagram
    autonumber
    actor Staff as Check-in Staff (Mobile WebRTC)
    participant GW as API Gateway (:8080)
    participant TKT as ticket-service (:8085)
    participant DB as farnovix_ticket_db

    Staff->>Staff: Scan QR ISO/IEC 18004 (FNX|TKT-XXXX|event_id|hmac)
    Staff->>GW: POST /api/v1/tickets/scan (Bearer JWT Staff)
    GW->>GW: Verifikasi JWT Stateless & Role Staff/Organizer
    GW->>TKT: Forward Scan Payload
    TKT->>TKT: Validasi Tanda Tangan HMAC-SHA256 + Cocokkan event_id
    alt HMAC Tidak Valid / Salah Event
        TKT-->>Staff: INVALID (Tiket palsu atau bukan untuk event ini)
    else HMAC Valid
        TKT->>DB: UPDATE tickets SET checked_in=TRUE WHERE code=$1 AND checked_in=FALSE
        alt 0 Baris Terpengaruh (Sudah Dipakai)
            DB-->>TKT: 0 rows
            TKT->>DB: INSERT scan_logs (status='duplicate')
            TKT-->>Staff: DUPLICATE (Tiket sudah digunakan sebelumnya)
        else 1 Baris Terpengaruh (Sukses Atomik)
            DB-->>TKT: 1 row updated
            TKT->>DB: INSERT scan_logs (status='valid')
            TKT-->>Staff: VALID (Check-in berhasil tercatat)
        end
    end
```

*Gambar 3.8 Sequence Diagram Verifikasi & Check-in QR Code HMAC-SHA256 (Staff).*

### 3.6.3 *State Diagram* Siklus Hidup Pesanan & Pelepasan Kuota

```mermaid
stateDiagram-v2
    [*] --> PENDING : POST /bookings (Redis Lock + Hold 10 Menit)
    PENDING --> PAID : Midtrans Webhook SHA-512 (Settlement)
    PENDING --> CANCELLED : User Batalkan Pesanan (Lepas Kuota)
    PENDING --> EXPIRED : Countdown 10 Menit Habis (Sweeper Lepas Kuota)
    PAID --> TICKET_ISSUED : RabbitMQ payment.completed -> Terbit Multi-QR HMAC
    TICKET_ISSUED --> CHECKED_IN : Staff Scan QR Valid (Atomik 1x)
    TICKET_ISSUED --> REFUND_REQUESTED : Customer Ajukan Refund
    REFUND_REQUESTED --> REFUNDED : Admin Setujui Refund (RabbitMQ refund.approved)
    CANCELLED --> [*]
    EXPIRED --> [*]
    CHECKED_IN --> [*]
    REFUNDED --> [*]
```

*Gambar 3.9 State Diagram Siklus Hidup Pesanan & Pelepasan Kuota.*

---

## 3.7 Perancangan Basis Data (*Database-per-Service*)

Menerapkan pola **Database-per-Service**, tidak ada relasi *foreign key* lintas basis data; setiap layanan hanya mengakses basis data PostgreSQL miliknya sendiri (total **6 basis data terisolasi**):

**Tabel 3.5** Pemetaan 6 Basis Data Terisolasi (*Database-per-Service*) dan Tabel Aktual

| Basis Data | Pemilik Layanan | Daftar Tabel Aktual |
| :--- | :--- | :--- |
| **`farnovix_user_db`** | `user-service` | `users`, `organizers`, `staff_members`, `staff_event_assignments`, `email_otps`, `password_reset_tokens`, `audit_logs` |
| **`farnovix_event_db`** | `event-service` | `categories`, `events`, `ticket_categories`, `storefront_assets`, `blog_posts`, `search_queries`, `outbox_events`, `processed_events` |
| **`farnovix_booking_db`** | `booking-service` | `ticket_quotas` *(dengan `CHECK (reserved + sold <= quota)`)*, `bookings`, `booking_participants`, `vouchers`, `processed_events` |
| **`farnovix_payment_db`** | `payment-service` | `payments`, `payment_webhook_logs`, `organizer_wallets`, `wallet_ledgers`, `withdrawals`, `refunds`, `platform_settings`, `outbox_events`, `processed_events` |
| **`farnovix_ticket_db`** | `ticket-service` | `tickets`, `scan_logs`, `processed_events` |
| **`farnovix_notification_db`** | `notification-service` | `notification_logs`, `contact_messages`, `processed_events` |

### Diagram ERD Entitas Inti per Layanan

```mermaid
erDiagram
    USERS {
        uuid id PK
        varchar email UK
        varchar password_hash
        varchar role
        boolean email_verified
    }
    ORGANIZERS {
        uuid id PK
        uuid user_id FK
        varchar company_name
        boolean verified
    }
    STAFF_MEMBERS {
        uuid id PK
        uuid user_id FK
        uuid organizer_id FK
    }
    USERS ||--o| ORGANIZERS : "memiliki (user_db)"
    ORGANIZERS ||--o{ STAFF_MEMBERS : "menugaskan (user_db)"

    EVENTS {
        uuid id PK
        uuid organizer_id
        varchar slug UK
        varchar title
        varchar status
    }
    TICKET_CATEGORIES {
        uuid id PK
        uuid event_id FK
        varchar name
        bigint price
        int quota
        int sold
    }
    EVENTS ||--o{ TICKET_CATEGORIES : "memiliki (event_db)"

    TICKET_QUOTAS {
        uuid ticket_category_id PK
        int quota
        int reserved
        int sold
    }
    BOOKINGS {
        uuid id PK
        varchar order_code UK
        varchar idempotency_key UK
        uuid ticket_category_id FK
        int qty
        bigint total_amount
        varchar status
        timestamptz expires_at
    }
    BOOKING_PARTICIPANTS {
        uuid id PK
        uuid booking_id FK
        varchar participant_name
    }
    TICKET_QUOTAS ||--o{ BOOKINGS : "mengunci (booking_db)"
    BOOKINGS ||--o{ BOOKING_PARTICIPANTS : "memuat (booking_db)"

    PAYMENTS {
        uuid id PK
        varchar order_code UK
        varchar provider
        varchar snap_token
        bigint gross_amount
        varchar status
    }
    OUTBOX_EVENTS {
        uuid id PK
        varchar event_type
        jsonb payload
        timestamptz published_at
    }
    PAYMENTS ||--o{ OUTBOX_EVENTS : "mencatat TX (payment_db)"

    TICKETS {
        uuid id PK
        varchar ticket_code UK
        varchar order_code
        text qr_payload
        boolean checked_in
    }
    SCAN_LOGS {
        uuid id PK
        uuid ticket_id FK
        varchar scan_status
        timestamptz scanned_at
    }
    TICKETS ||--o{ SCAN_LOGS : "merekam (ticket_db)"
```

*Gambar 3.10 Diagram ERD Entitas Inti Database-per-Service (6 Basis Data Terisolasi).*

---

## 3.8 Perancangan Infrastruktur (*Deployment Diagram*)

Seluruh sistem dideploy pada satu node VPS produksi **DigitalOcean Ubuntu 22.04.5 LTS** (4 vCPU, 7,8 GiB RAM, 155 GB SSD) di balik *Cloudflare Edge* dengan manajemen layanan terisolasi berbasis `systemd` *template unit* (`farnovix@<service>`):

```mermaid
flowchart TD
    INET["Pengguna Internet (Desktop & Mobile Browser)"]
    CF["Cloudflare Edge (DNS · SSL/TLS Full · WAF · Turnstile)"]

    subgraph VPS["DigitalOcean VPS — Ubuntu 22.04.5 LTS (4 vCPU · 7.8 GiB RAM · 155 GB SSD)"]
        NGX["Nginx Reverse Proxy (:80 / :443) | Static SPA + Proxy /api/v1"]

        subgraph SYSTEMD["7 Unit Proses Terisolasi (systemd farnovix@<service>)"]
            U0["farnovix@api-gateway (:8080)"]
            U1["farnovix@user-service (:8081)"]
            U2["farnovix@event-service (:8082)"]
            U3["farnovix@booking-service (:8083)"]
            U4["farnovix@payment-service (:8084)"]
            U5["farnovix@ticket-service (:8085)"]
            U6["farnovix@notification-service (:8086)"]
        end

        subgraph DATA["Stateful Infrastructure Services (127.0.0.1)"]
            PG[("PostgreSQL 14.25 (:5432) | 6 Isolated DBs")]
            RDS[("Redis 6.0.16 (:6379) | Distributed Lock & Cache")]
            RMQ[["RabbitMQ 3.9.27 (:5672) | Durable Queues + DLX"]]
        end
    end

    INET -->|"HTTPS"| CF -->|"HTTPS"| NGX
    NGX -->|"/api/v1/*"| U0
    U0 --> U1
    U0 --> U2
    U0 --> U3
    U0 --> U4
    U0 --> U5
    U0 --> U6

    U1 --> PG
    U2 --> PG
    U3 --> PG
    U4 --> PG
    U5 --> PG
    U6 --> PG
    U2 --> RDS
    U3 --> RDS
    U2 --> RMQ
    U3 --> RMQ
    U4 --> RMQ
    U5 --> RMQ
    U6 --> RMQ
```

*Gambar 3.11 Deployment Diagram Infrastruktur Produksi FARNOVIX pada VPS Ubuntu.*

---

## 3.9 Perancangan Antarmuka (*Wireframe* 9 Layar)

Perancangan antarmuka sistem **FARNOVIX** dibuat dalam format *wireframe* hitam-putih (*low-fidelity* vektor SVG yang 100% selaras dengan implementasi frontend aktual) untuk sembilan layar inti lintas seluruh aktor. Dokumentasi tata letak tekstual rinci tersimpan di [wireframe_farnovix.md](file:///c:/Users/LENOVO/Downloads/farnovix-web-v2/docs/wireframe_farnovix.md) dan galeri vektor lengkap siap impor Figma tersedia di [docs/wireframes-svg/index.html](file:///c:/Users/LENOVO/Downloads/farnovix-web-v2/docs/wireframes-svg/index.html):

**Tabel 3.6** Daftar 9 Layar *Wireframe* Hitam-Putih Editable (SVG)

| No | Layar & Rute | Aktor | File Vektor SVG | Sorotan Desain Antarmuka |
| :---: | :--- | :--- | :--- | :--- |
| 1 | **Home Page (`/`)** | Publik | [01-home-page.svg](file:///c:/Users/LENOVO/Downloads/farnovix-web-v2/docs/wireframes-svg/01-home-page.svg) | Hero Carousel, Event Pilihan, Trending 9:4, Video + Timeline Mingguan, Promo Slider, 9 Kategori, **Farnovix Screen** (4 poster + panel miring maskot), 5 Kota, CTA Organizer, & Footer 16 Metode Pembayaran. |
| 2 | **Event Detail (`/event/:slug`)** | Publik | [02-event-detail.svg](file:///c:/Users/LENOVO/Downloads/farnovix-web-v2/docs/wireframes-svg/02-event-detail.svg) | Dark Hero dengan banner 400px tajam, *sticky tabs* (Deskripsi, Tiket, Galeri, Syarat), *accordion* kategori tiket, serta kartu beli *sticky* kanan. |
| 3 | **Checkout (`/checkout`)** | Customer | [03-checkout-midtrans.svg](file:///c:/Users/LENOVO/Downloads/farnovix-web-v2/docs/wireframes-svg/03-checkout-midtrans.svg) | Stepper 5 langkah, *quantity stepper compact*, penyimpanan nomor WA di `localStorage`, kartu ringkasan kanan model **Ticket-Stub** (banner 16:10 + perforasi), *countdown hold* 10 menit, & popup Midtrans Snap. |
| 4 | **My Ticket (`/my-ticket`)** | Customer | [04-my-ticket.svg](file:///c:/Users/LENOVO/Downloads/farnovix-web-v2/docs/wireframes-svg/04-my-ticket.svg) | Banner pesanan *pending* terkunci, 4 tab status, pencarian tamu, & **Modal E-Ticket Portrait Multi-Ticket** (`1 tiket = 1 QR` besar di bawah, perforasi, unduh PNG per tiket / unduh semua / cetak). |
| 5 | **Auth & OTP (`/register`, `/login`)** | Semua | [05-auth-email-otp.svg](file:///c:/Users/LENOVO/Downloads/farnovix-web-v2/docs/wireframes-svg/05-auth-email-otp.svg) | Header minimal tanpa navbar, Maskot F di kiri dengan jarak lega, kartu form kanan, Cloudflare Turnstile & tombol Google OAuth *flat*, input 6-digit OTP, & modal terverifikasi *auto-redirect*. |
| 6 | **Organizer Studio (`/organizer/dashboard`)** | Organizer | [06-organizer-studio.svg](file:///c:/Users/LENOVO/Downloads/farnovix-web-v2/docs/wireframes-svg/06-organizer-studio.svg) | Sidebar putih 15 menu, 4 *KPI StatCards*, *AreaChart* penjualan 6 bulan, progres performa *event*, serta tabel *event* & transaksi terbaru. |
| 7 | **Staff QR Scanner (`/staff/scanner`)** | Staff | [07-staff-qr-scanner.svg](file:///c:/Users/LENOVO/Downloads/farnovix-web-v2/docs/wireframes-svg/07-staff-qr-scanner.svg) | Layout *mobile-first* (390px), pemilih *event*, kamera WebRTC *live* QR (`html5-qrcode`), input kode manual, kartu hasil validasi HMAC-SHA256, & 5 menu *bottom navigation*. |
| 8 | **Admin Console (`/admin/dashboard`)** | Admin | [08-admin-console.svg](file:///c:/Users/LENOVO/Downloads/farnovix-web-v2/docs/wireframes-svg/08-admin-console.svg) | 6 KPI platform, panel **Live Microservices Health (7/7 OK)** real-time, grafik *ComposedChart* transaksi, CMS Media/Blog, & tautan ke `/arct`. |
| 9 | **Live Architecture (`/arct`)** | Admin | [09-live-architecture-arct.svg](file:///c:/Users/LENOVO/Downloads/farnovix-web-v2/docs/wireframes-svg/09-live-architecture-arct.svg) | Kanvas 2D/3D interaktif *fullscreen*, panel telemetri CPU/RAM/Disk VPS, *node* layanan dapat digeser dengan kabel Bezier live SSE, tombol matikan/restart layanan (*fault injection*), kontrol zoom *auto-hide*, & *dock* simulasi alur. |

---

# BAB IV — IMPLEMENTASI DAN PENGUJIAN SISTEM

## 4.1 Lingkungan Implementasi dan Pengujian (VPS)

Seluruh tujuh layanan *microservices* Rust dan antarmuka SPA React 18 di-*build* dalam mode *release* (`cargo build --release` dan `vite build`) melalui *pipeline* GitHub Actions dan diterapkan pada server produksi **DigitalOcean VPS** (`https://farnovix.web.id`):

**Tabel 4.1** Spesifikasi Lingkungan Produksi & Pengujian VPS DigitalOcean

| Komponen | Spesifikasi Lingkungan Produksi & Pengujian |
| :--- | :--- |
| **Server / CPU** | DigitalOcean Regular (`DO-Regular`), **4 vCPU** (`x86_64`) |
| **Memori (RAM / Swap)** | **7,8 GiB RAM** (~7,0 GiB *available* sebelum uji) + 29 GiB Swap |
| **Penyimpanan (Disk)** | **155 GB SSD** (`/dev/vda1`, terpakai 36 GB / 23%) |
| **Sistem Operasi & Kernel** | **Ubuntu 22.04.5 LTS** — Linux `5.15.0-204-generic` |
| **Backend Stack** | **Rust** (`Axum`, `Tokio`, `SQLx`, `lapin`, `redis-rs`, `argon2`, `hmac`) — 7 *binary native* |
| **Frontend Stack** | **React 18**, TypeScript, Vite, Tailwind CSS, Framer Motion, Three.js, Recharts |
| **Basis Data (*Database-per-Service*)** | **PostgreSQL 14.25** (6 basis data terisolasi) |
| **Distributed Lock & Cache** | **Redis 6.0.16** (`jemalloc-5.2.1`) |
| **Message Broker** | **RabbitMQ 3.9.27** (`farnovix.events` + `farnovix.events.dlx`) |
| **Load Generator** | **Grafana k6 v2.4.0** (`linux/amd64`) |
| **Target Endpoint Uji** | `http://127.0.0.1:8080` (*Origin API Gateway*, tanpa distorsi internet & WAF) |

## 4.2 Implementasi Sistem dan Antarmuka Produksi

Implementasi sistem mencakup keseluruhan fitur produksi (*zero dummy data, zero offline simulation*) dengan rincian pencapaian kunci:
1. **7 Layanan Rust Independen (`systemd farnovix@<service>`):** Seluruh layanan memiliki *health endpoint* (`/health`, `/health/live`, `/health/ready`) yang diagregasi *API Gateway* pada `/api/v1/health/services`, sehingga status tiap proses dapat dipantau langsung di Admin Overview maupun konsol `/arct`.
2. **Standar Industri Multi-Ticket Portrait (Web = PNG = Print = Email):** Pembelian `qty > 1` menerbitkan `qty` tiket terpisah dengan payload QR ISO/IEC 18004 + HMAC-SHA256 unik per peserta. Desain kartu *portrait* biru berpola geometris Farnovix dengan QR besar di bagian bawah konsisten 100% di modal web, gambar PNG unduhan 2x Retina, media cetak (`@media print` terisolasi), serta email Resend berlampiran CID PNG.
3. **4 Akun Peran Produksi Terverifikasi (`PT Farnovix Ticketing`):** Tersedia pemisahan peran jelas untuk `admin@farnovix.web.id`, `organizer@farnovix.web.id`, `staff@farnovix.web.id`, dan `cust@farnovix.web.id`, serta fitur registrasi publik berproteksi Email OTP, Google OAuth 2.0, dan Cloudflare Turnstile.
4. **Live System Architecture Room (`/arct`):** Konsol visualisasi 2D/3D khusus Admin yang memantau CPU/RAM/Disk VPS melalui `/proc` dan menampilkan aliran permintaan antar-service secara *real-time* via *Server-Sent Events* (SSE), dilengkapi tombol kontrol layanan (`OFF`/`Restart`) untuk demonstrasi langsung *fault isolation*.

**Tabel 4.2** Daftar Tangkapan Layar Antarmuka Produksi (`https://farnovix.web.id`) untuk Lampiran Word/PDF

| No | Halaman Produksi | URL Live | Bukti Fungsional yang Ditampilkan |
| :---: | :--- | :--- | :--- |
| 1 | **Beranda & Farnovix Screen** | `https://farnovix.web.id/` | Hero Carousel, Event Pilihan, Promo Slider, 4 poster Farnovix Screen, 5 Kota, & Footer 16 Metode Pembayaran |
| 2 | **Detail Event & Kategori Tiket** | `https://farnovix.web.id/event/jakarta-jazz-night-2027` | Dark Hero 400px, Accordion pilihan kategori tiket, & kartu beli *sticky* |
| 3 | **Checkout 5-Step & Midtrans Snap** | `https://farnovix.web.id/checkout` | *Quantity stepper compact*, kartu ringkasan *Ticket-Stub*, & popup Midtrans Snap |
| 4 | **My Ticket — Modal Portrait Multi-QR** | `https://farnovix.web.id/my-ticket` | Kartu E-Ticket Portrait biru berpola (`1 tiket = 1 QR`), perforasi, & tombol Unduh PNG / Cetak |
| 5 | **Staff QR Scanner (Mobile)** | `https://farnovix.web.id/staff/scanner` | Kamera WebRTC pemindai QR HMAC-SHA256 & hasil verifikasi `VALID`/`DUPLICATE` |
| 6 | **Admin Health & Live Architecture** | `https://farnovix.web.id/arct` | Status 7/7 layanan `ok`, telemetri CPU/RAM VPS, & visualisasi aliran SSE *real-time* |

## 4.3 Skenario Pengujian Berbasis ISO/IEC 25010:2023

Pengujian empiris di VPS dijalankan secara sistematis dalam **lima tahap** yang dipetakan langsung ke tiga karakteristik dan enam sub-karakteristik **ISO/IEC 25010:2023**:

**Tabel 4.3** Pemetaan 5 Tahap Skenario Pengujian ke Standar ISO/IEC 25010:2023

| Tahap | Skenario Eksperimen | Karakteristik & Sub-Karakteristik ISO/IEC 25010:2023 | Metrik yang Diukur |
| :---: | :--- | :--- | :--- |
| **0 & 1** | *Baseline Idle* & *Progressive Load* (`50 → 150 → 300 → 500 VU`, 85 detik/level via k6) | *Performance Efficiency* (*Time Behaviour*, *Capacity*, *Resource Utilization*) | *Throughput* (req/s), *Avg/p95/p99 Latency* (ms), *Error Rate* (%), CPU (%) & RAM RSS (MB) per service |
| **2** | *Ticket War* Konkuren (`200 VU` vs `50 kuota`, `LOCK_MODE=none` vs `redis`) + *Idempotency* (10 req paralel identik) | *Functional Suitability* (*Functional Correctness*) | Sukses `201`, Ditolak `409`, *Oversold* (`0`), *Overhead* latensi lock (ms), Duplikasi pesanan (`0`) |
| **3** | *Fault Injection* (`farnovix stop notification-service` & `ticket-service` saat 20 transaksi E2E berlangsung) | *Reliability* (*Fault Tolerance* & *Recoverability*) | Status layanan inti (`200 OK`), % transaksi sukses saat *down*, antrean RabbitMQ & DLQ, **MTTR** (detik), *Message Loss* (`0%`) |
| **4** | Pelepasan Otomatis TTL *Redis Distributed Lock* (`SET NX PX 5000` + simulasi *worker crash*) | *Reliability* (*Recoverability / Anti-Deadlock*) | Penolakan akuisisi paralel saat lock aktif, waktu pelepasan otomatis (ms), kejadian *deadlock* (`0`) |
| **5** | Pemulihan Mode Produksi & Uji Keamanan Inti | Pendukung Keamanan & Ketersediaan Produksi | HTTP 200 HTTPS, JWT `401`, Midtrans SHA-512 palsu `403`, Turnstile anti-bot, decode QR ZXing |

---

## 4.4 Hasil Pengujian dan Analisis Pembahasan

### 4.4.1 Uji Beban Bertahap (50–500 VU) dan Efisiensi Sumber Daya

#### A. Hasil *Throughput*, *Latency*, dan *Error Rate* (`50 → 500 VU`)

**Tabel 4.4** Hasil Uji Beban Bertahap (*Progressive Load*) 50–500 VU

| Level Beban (Peak VU) | Total Request (85s) | *Throughput* (req/s) | *Avg Latency* (ms) | *p95 Latency* (ms) | *p99 Latency* (ms) | *Error Rate* (%) | Status |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **50 VU** | 28.881 | **339,69** | 2,14 | 4,41 | **7,53** | **0,00%** | LULUS |
| **150 VU** | 83.373 | **979,72** | 3,66 | 10,79 | **24,23** | **0,00%** | LULUS |
| **300 VU** | 146.661 | **1.722,94** | 13,30 | 55,43 | **100,71** | **0,00%** | LULUS |
| **500 VU** | **180.330** | **2.118,04** | **41,81** | **179,39** | **257,23** | **0,00%** | **LULUS** |

```mermaid
xychart-beta
    title "Throughput FARNOVIX pada Peningkatan Beban Konkuren (50 - 500 VU)"
    x-axis ["50 VU", "150 VU", "300 VU", "500 VU"]
    y-axis "Throughput (req/detik)" 0 --> 2300
    bar [339.69, 979.72, 1722.94, 2118.04]
    line [339.69, 979.72, 1722.94, 2118.04]
```

*Gambar 4.1 Grafik Throughput FARNOVIX pada Peningkatan Beban Konkuren (50–500 VU).*

```mermaid
xychart-beta
    title "Latensi p95 vs p99 Tail Latency pada Beban 50 - 500 VU (ms)"
    x-axis ["50 VU", "150 VU", "300 VU", "500 VU"]
    y-axis "Latency (ms)" 0 --> 280
    bar [4.41, 10.79, 55.43, 179.39]
    line [7.53, 24.23, 100.71, 257.23]
```

*Gambar 4.2 Grafik Latensi p95 vs p99 Tail Latency pada Beban 50–500 VU (ms).*

#### B. Jejak Memori RAM dan CPU per Layanan (*Idle* vs Beban Puncak 500 VU)

**Tabel 4.5** Perbandingan Konsumsi RAM & CPU 7 *Microservices*: *Idle* vs *Peak* 500 VU

| Microservice | RAM *Idle* (MB) | Peak RAM @ 500 VU (MB) | Kenaikan RAM | CPU *Idle* (%) | Peak CPU @ 500 VU (%) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `api-gateway` | 6,80 | **56,03** | +49,23 MB | 0,0% | **24,1%** |
| `event-service` | 16,52 | **52,05** | +35,53 MB | 0,1% | **29,6%** |
| `booking-service` | 15,38 | **25,23** | +9,85 MB | 0,0% | **9,7%** |
| `notification-service` | 14,26 | **14,25** | -0,01 MB | 0,0% | **0,0%** |
| `ticket-service` | 14,22 | **14,17** | -0,05 MB | 0,0% | **0,0%** |
| `user-service` | 8,35 | **8,18** | -0,17 MB | 0,0% | **0,0%** |
| `payment-service` | 8,12 | **6,91** | -1,21 MB | 0,1% | **0,1%** |
| **TOTAL (7 Layanan)** | **83,65 MB** | **176,82 MB** | **+93,17 MB** | **0,2%** | **63,5%** *(dari 400% / 4 vCPU)* |
| **RATA-RATA / LAYANAN** | **11,95 MB** | **25,26 MB** | **+13,31 MB** | **0,03%** | **9,07%** |

```mermaid
xychart-beta
    title "Konsumsi Memori RAM per Microservice: Idle vs Peak 500 VU (MB)"
    x-axis ["gateway", "event", "booking", "notif", "ticket", "user", "payment"]
    y-axis "RAM RSS (MB)" 0 --> 65
    bar [6.80, 16.52, 15.38, 14.26, 14.22, 8.35, 8.12]
    line [56.03, 52.05, 25.23, 14.25, 14.17, 8.18, 6.91]
```

*Gambar 4.3 Grafik Konsumsi Memori RAM per Microservice: Idle vs Peak 500 VU (MB).*

**Analisis Pembahasan:**
1. **Skalabilitas *Throughput* & *Tail Latency*:** Pada uji bersih 500 VU, sistem memproses **180.330 permintaan** dalam 85 detik (**2.118,04 req/detik**) dengan **0,00% *error rate***. *Tail latency* `p95` (**179,39 ms**) dan `p99` (**257,23 ms**) berada jauh di bawah ambang batas kualitas (< 500 ms dan < 1.000 ms) berkat tidak adanya jeda *Garbage Collector* pada *runtime* Rust *Tokio*.
2. **Efisiensi Sumber Daya Ekstrem:** Seluruh 7 proses *microservices* secara kolektif hanya mengonsumsi **83,65 MB RAM** saat *idle* (rata-rata **11,95 MB/layanan**) dan naik secara terkendali menjadi **176,82 MB** saat beban puncak 500 VU (< 2,3% dari 7,8 GiB RAM VPS). Isolasi beban juga terbukti nyata: hanya layanan yang menerima trafik uji (`event-service` 29,6%, `api-gateway` 24,1%, `booking-service` 9,7%) yang menunjukkan kenaikan CPU, sementara 4 layanan lain tetap stabil di **0,0%–0,1% CPU**.

---

### 4.4.2 Uji *Ticket War* (200 VU vs 50 Kuota) dan *Idempotency Key*

**Tabel 4.6** Perbandingan Hasil *Ticket War* (`LOCK_MODE=none` vs `LOCK_MODE=redis`)

| Metrik Pengujian (*POST /api/v1/bookings*) | `[2A]` `LOCK_MODE=none` *(DB Check Guard)* | `[2B]` `LOCK_MODE=redis` *(Redis Distributed Lock)* | Selisih (*Overhead* Lock) |
| :--- | :---: | :---: | :---: |
| Konkurensi (*Concurrent VUs*) | 200 VU serentak | 200 VU serentak | — |
| Kuota Awal (`QUOTA`) | 50 tiket | 50 tiket | — |
| Pemesanan Sukses (`201 Created`) | **50** | **50** | 0 |
| Ditolak Kuota Habis (`409 Conflict`) | **150** | **150** | 0 |
| Ditolak Lock Busy (`429`) / Error Lain | 0 / 0 | 0 / 0 | 0 |
| Insiden *Overselling* (`sold + reserved - quota`) | **0 tiket** | **0 tiket** | **0 tiket (100% akurat)** |
| *Avg Latency* (ms) | 291,54 ms | **437,25 ms** | +145,71 ms |
| *p95 Latency* (ms) | 341,09 ms | **656,97 ms** | +315,88 ms |
| *p99 Latency* (ms) | 346,63 ms | **708,89 ms** | +362,26 ms |
| Total Durasi *Burst* 200 VU | 0,4 detik | 0,8 detik | +0,4 detik |

**Hasil Uji *Idempotency Key* (10 Permintaan Paralel Identik):**
- Seluruh **10/10 permintaan paralel** dengan `Idempotency-Key` sama mengembalikan tepat satu kode pesanan identik: **`FNX-3CF047E6`**.
- Kondisi basis data pasca uji: `quota = 50`, **`reserved = 1`**, `available = 49`, **`oversold = 0`** (**0% duplikasi**).

**Analisis Pembahasan (*Defense-in-Depth*):**
- Pada `LOCK_MODE=redis`, serialisasi kunci Redis menghasilkan akurasi **100%** (50 sukses, 150 `HTTP 409`, **0 *overselling***) dengan *overhead* latensi rata-rata hanya **+145,71 ms** dan `p99` tetap di bawah 1 detik (`708,89 ms`).
- Menariknya, pada `LOCK_MODE=none` sistem juga mencatat **0 *overselling*** karena `farnovix_booking_db` menerapkan lapis pengaman kedua (*defense-in-depth*) berupa `CONSTRAINT chk_quota_bounds CHECK (reserved + sold <= quota)`. Meski demikian, *Redis Distributed Locking* tetap krusial untuk mencegah *race condition* lintas tabel (*idempotency*, validasi kuota *voucher*, dan kuota tiket sekaligus) serta melindungi koneksi PostgreSQL dari kejenuhan *row-lock contention* saat skala *multi-instance*.

---

### 4.4.3 Uji *Fault Injection* dan Pemulihan Layanan (*MTTR* & *Zero Message Loss*)

**Tabel 4.7** Hasil Uji *Fault Injection*, *MTTR*, dan Integritas Antrean RabbitMQ

| Skenario *Fault Injection* | Status 5 Layanan Lain & `GET /events` | Transaksi Booking + Payment Sukses Saat Mati | Antrean RabbitMQ Sebelum Pulih (`DLQ`) | Waktu Pemulihan (**MTTR**) | Pesan Diproses Pasca Pulih | *Message Loss* |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Matikan `notification-service`** | 5/5 `ok` · `HTTP 200` | **10 / 10 (100%)** | `notification.dispatch = 20` (`dlq = 0`) | **0,33 detik** | **10 / 10** (`ticket.issued`) | **0 (0,0%)** |
| **Matikan `ticket-service`** | 5/5 `ok` · `HTTP 200` | **10 / 10 (100%)** | `ticket.payment_events = 10` (`dlq = 0`) | **0,32 detik** | **10 / 10** (QR terbit) | **0 (0,0%)** |
| **Total / Rata-rata** | **100% Terisolasi** | **20 / 20 (100%)** | **0 pesan masuk DLQ** | **0,33 detik** | **20 / 20 (100%)** | **0 (0,0%)** |

**Analisis Pembahasan & Temuan Empiris Nyata (*Real-World Resilience Finding*):**
1. **Isolasi Kegagalan 100%:** Menghentikan `notification-service` maupun `ticket-service` sama sekali tidak memengaruhi ketersediaan layanan inti (`api-gateway`, `user`, `event`, `booking`, `payment`). Seluruh 20/20 transaksi pemesanan dan pembayaran tetap selesai sukses.
2. **Temuan Nyata *Requeue* RabbitMQ:** Pada percobaan awal *fault injection* `notification-service` ketika `RESEND_API_KEY` dikosongkan (mode *fallback* lokal), `notification-service` mencatat status `'logged'` yang sempat ditolak oleh *check constraint* lama `notification_logs_status_check` di `farnovix_notification_db`. Alih-alih membuang pesan, mekanisme *manual ACK + requeue* RabbitMQ menahan seluruh 40 pesan secara aman di antrean tanpa kehilangan satu pun pesan (`dlq = 0`). Setelah *constraint* diperbaiki melalui migrasi `0002_allow_logged_status.sql`, seluruh antrean langsung terkuras habis secara otomatis dalam hitungan detik. Temuan empiris ini membuktikan secara nyata bahwa kombinasi *Transactional Outbox* dan *durable queue* RabbitMQ efektif mencegah kehilangan data bahkan saat terjadi *bug* skema produksi.
3. **Pemulihan Ultra-Cepat (MTTR = 0,33 detik):** Karena *binary native* Rust tidak memerlukan pemanasan VM/*classloader*, layanan pulih dan siap menerima trafik hanya dalam **0,32–0,33 detik** setelah perintah `start` dijalankan.

---

### 4.4.4 Uji Pelepasan Otomatis TTL *Redis Distributed Lock* (*Anti-Deadlock*)

**Tabel 4.8** Hasil Uji Pelepasan Otomatis TTL *Redis Distributed Lock* (5.000 ms)

| Parameter Uji TTL Redis Lock | Hasil Empiris |
| :--- | :--- |
| Akuisisi Awal (*Worker A* — disimulasikan *crash*) | `SET lock:quota:... NX PX 5000` → **`OK`** |
| Akuisisi Paralel Segera (*Worker B*) | **Ditolak (`nil`)** · sisa `PTTL = 4.949 ms` |
| Waktu Pelepasan Otomatis & Akuisisi Ulang (*Worker B*) | **5.064 ms** *(percobaan *polling* ke-81, interval 50 ms)* |
| Deviasi terhadap Konfigurasi TTL (5.000 ms) | **+64 ms** (+1,28%, sesuai granularitas *polling*) |
| Kejadian *Deadlock* Permanen | **0 (Terbukti Bebas *Deadlock*)** |

Hasil ini memastikan bahwa apabila proses `booking-service` mengalami *crash* mendadak tepat saat memegang *lock* kuota tiket, Redis secara otomatis melepaskan kunci setelah TTL berakhir (**5.064 ms**) sehingga pemesanan pengguna lain tidak pernah terblokir permanen.

---

### 4.4.5 Verifikasi Keamanan Produksi

Setelah seluruh skenario *benchmark* selesai, konfigurasi `.env` produksi dipulihkan kembali, data uji dibersihkan dari 6 basis data, dan lapisan keamanan diverifikasi langsung:

**Tabel 4.9** Hasil Verifikasi Keamanan Produksi Platform FARNOVIX

| Komponen Keamanan / Operasional | Metode Verifikasi | Hasil Empiris | Status |
| :--- | :--- | :--- | :---: |
| **Ketersediaan 7 Layanan & HTTPS** | `GET https://farnovix.web.id/api/v1/health/services` | 7/7 layanan **`ok`**, HTTPS **`HTTP 200`** | **LULUS** |
| **JWT *Stateless* Guard** | `GET /api/v1/admin/customers` tanpa `Authorization` | Ditolak langsung **`HTTP 401 Unauthorized`** | **LULUS** |
| **Midtrans Webhook SHA-512** | `POST /api/v1/payments/webhook/midtrans` dengan `signature_key` palsu | Ditolak **`HTTP 403 Forbidden`** | **LULUS** |
| **Cloudflare Turnstile Anti-Bot** | `POST /api/v1/auth/login` otomatis tanpa token Turnstile | Permintaan bot diblokir; akses tanpa token ditolak | **LULUS** |
| **QR ISO/IEC 18004 + HMAC-SHA256** | Uji decode nyata ZXing (`html5-qrcode`) pada payload `FNX\|code\|event\|hmac` | 3/3 payload versi 1/6/7 terbaca 100% presisi | **LULUS** |

---

## 4.5 Rekapitulasi Evaluasi ISO/IEC 25010:2023

**Tabel 4.10** Matriks Rekapitulasi Evaluasi Kualitas Perangkat Lunak ISO/IEC 25010:2023

| Karakteristik ISO/IEC 25010:2023 | Sub-Karakteristik | Hasil Empiris Nyata di VPS (`4 vCPU / 7,8 GiB RAM`) | Status |
| :--- | :--- | :--- | :---: |
| **Performance Efficiency** | *Time Behaviour* | Beban 500 VU: **Avg 41,81 ms**, **p95 179,39 ms**, **p99 257,23 ms** *(target p95 < 500 ms, p99 < 1000 ms)* | **LULUS (Sangat Baik)** |
| **Performance Efficiency** | *Capacity* | Melayani hingga **500 VU konkuren** dengan puncak **2.118,04 req/detik** dan **0,00% error** *(180.330 req/85s)* | **LULUS (Sangat Baik)** |
| **Performance Efficiency** | *Resource Utilization* | **Idle:** total 7 layanan **83,65 MB** (rata-rata **11,95 MB/layanan**). **Peak 500 VU:** total **176,82 MB** (rata-rata **25,26 MB/layanan**) | **LULUS (Sangat Efisien)** |
| **Functional Suitability** | *Functional Correctness* | *Ticket War* 200 VU vs 50 kuota: **50 sukses, 150 `HTTP 409`, 0 *overselling*** (overhead +145,71 ms). *Idempotency* 10 req paralel: **10/10 identik, 0 duplikasi** | **LULUS (100% Akurat)** |
| **Reliability** | *Fault Tolerance* | Matikan `notification-service` / `ticket-service`: 5/5 layanan inti tetap **`HTTP 200`**, **20/20 (100%)** transaksi booking & bayar sukses | **LULUS (Terisolasi Penuh)** |
| **Reliability** | *Recoverability* | **MTTR rata-rata 0,33 detik** (`0,32s` & `0,33s`), **0% *message loss*** di RabbitMQ (20/20 event terproses), & **TTL Redis 5.000 ms** otomatis lepas di **5.064 ms** (*0 deadlock*) | **LULUS (Sangat Andal)** |

---

# BAB V — PENUTUP

## 5.1 Kesimpulan

Berdasarkan perancangan, implementasi, dan pengujian empiris berbasis **ISO/IEC 25010:2023** terhadap platform *ticketing event* **FARNOVIX** di lingkungan VPS produksi, diperoleh tiga kesimpulan utama yang menjawab rumusan masalah:

1. **Keberhasilan Arsitektur *Microservices* Rust 5-Layer:** Platform FARNOVIX berhasil dibangun dan dideploy secara produksi menggunakan 7 proses layanan Rust independen (`api-gateway`, `user`, `event`, `booking`, `payment`, `ticket`, `notification`) dengan isolasi penuh 6 basis data PostgreSQL (*database-per-service*), verifikasi JWT *stateless*, komunikasi sinkron REST API, pertukaran pesan asinkron *RabbitMQ Transactional Outbox*, serta proteksi keamanan berlapis (Argon2id, Email OTP, Google OAuth 2.0, Cloudflare Turnstile, Midtrans SHA-512, dan E-Ticket QR HMAC-SHA256).
2. **Konsistensi Kuota 100% dan Bebas *Deadlock* pada *Ticket War*:** Penerapan *Redis Distributed Locking* (`SET NX PX` + TTL) yang dipadukan dengan *Idempotency Key* dan *defense-in-depth* PostgreSQL terbukti mempertahankan akurasi transaksi **100%** pada simulasi 200 pengguna konkuren memperebutkan 50 tiket (**0 *overselling***, tepat 50 sukses dan 150 ditolak `HTTP 409`, 0 duplikasi pada uji *idempotency*) dengan *overhead* latensi rata-rata hanya **145,71 ms** (`p99 = 708,89 ms`) serta pelepasan otomatis kunci TTL 5.000 ms dalam **5.064 ms** tanpa *deadlock*.
3. **Efisiensi Sumber Daya dan Ketahanan Tinggi (*ISO/IEC 25010:2023*):** Arsitektur *microservices* berbasis Rust terbukti sangat hemat memori—total 7 layanan hanya mengonsumsi **83,65 MB RAM saat *idle*** (rata-rata 11,95 MB/layanan) dan **176,82 MB saat puncak 500 VU**—sambil melayani **2.118,04 req/detik** dengan *p95* **179,39 ms**, *p99* **257,23 ms**, dan **0,00% *error rate***. Pada pengujian *fault injection*, penghentian layanan hilir mempertahankan keberhasilan transaksi inti sebesar **100%** (20/20 transaksi), **0% *message loss*** di RabbitMQ, dan waktu pemulihan rata-rata (**MTTR**) hanya **0,33 detik**.

## 5.2 Saran Pengembangan Selanjutnya

1. **Skalabilitas Horizontal Multi-Node & *Clustered Lock*:** Pada skala nasional dengan banyak replika `booking-service` lintas node server, implementasi kunci terdistribusi dapat ditingkatkan menggunakan klaster Redis *High Availability* (Sentinel/Cluster) atau *fencing token* guna menjamin keamanan *lock* terhadap partisi jaringan (*split-brain*).
2. **Observabilitas Terdistribusi (*Distributed Tracing*):** Mengintegrasikan *OpenTelemetry* (Jaeger/Tempo) pada seluruh 7 layanan Rust untuk melacak *trace ID* lintas batas HTTP dan antrean RabbitMQ secara *end-to-end*, melengkapi konsol telemetri live `/arct` yang sudah ada.
3. **Studi Komparasi Lintas Arsitektur & *Runtime*:** Melakukan eksperimen pembanding (*head-to-head benchmark*) antara versi *microservices* Rust FARNOVIX melawan implementasi monolitik serta *microservices* berbasis *runtime* ber-*Garbage Collector* (seperti Node.js atau Java Spring Boot) pada spesifikasi VPS yang identik untuk mengukur rasio efisiensi biaya secara komparatif.

---

# DAFTAR PUSTAKA

[1] M. Kleppmann, *Designing Data-Intensive Applications: The Big Ideas Behind Reliable, Scalable, and Maintainable Systems*. Sebastopol, CA, USA: O'Reilly Media, 2017.

[2] C. Richardson, *Microservices Patterns: With Examples in Java*. Shelter Island, NY, USA: Manning Publications, 2018.

[3] S. Newman, *Building Microservices: Designing Fine-Grained Systems*, 2nd ed. Sebastopol, CA, USA: O'Reilly Media, 2021.

[4] N. Dragoni *et al.*, "Microservices: Yesterday, today, and tomorrow," in *Present and Ulterior Software Engineering*, M. Mazzara and B. Meyer, Eds. Cham, Switzerland: Springer, 2017, pp. 195–216, doi: 10.1007/978-3-319-67425-4_12.

[5] S. Klabnik and C. Nichols, *The Rust Programming Language*, 2nd ed. San Francisco, CA, USA: No Starch Press, 2023.

[6] R. Pereira *et al.*, "Ranking programming languages by energy efficiency," *Science of Computer Programming*, vol. 205, p. 102609, May 2021, doi: 10.1016/j.scico.2021.102609.

[7] *Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model*, ISO/IEC 25010:2023, International Organization for Standardization, Geneva, Switzerland, 2023.

[8] I. K. Aksakalli, T. Çelik, A. B. Can, and B. Tekinerdogan, "Deployment and communication patterns in microservice architectures: A systematic literature review," *Journal of Systems and Software*, vol. 180, p. 111014, Oct. 2021, doi: 10.1016/j.jss.2021.111014.

[9] Redis Ltd., "Distributed Locks with Redis," *Redis Documentation*, 2024. [Online]. Available: https://redis.io/docs/latest/develop/use/patterns/distributed-locks/

[10] G. Hohpe and B. Woolf, *Enterprise Integration Patterns: Designing, Building, and Deploying Messaging Solutions*. Boston, MA, USA: Addison-Wesley, 2004.

[11] A. Biryukov, D. Dinu, and D. Khovratovich, "Argon2: New generation of memory-hard functions for password hashing and other applications," in *Proc. IEEE European Symposium on Security and Privacy (EuroS&P)*, Saarbrücken, Germany, 2016, pp. 292–302, doi: 10.1109/EuroSP.2016.31.

[12] M. Jones, J. Bradley, and N. Sakimura, "JSON Web Token (JWT)," *RFC 7519*, Internet Engineering Task Force (IETF), May 2015, doi: 10.17487/RFC7519.

[13] D. Hardt, "The OAuth 2.0 Authorization Framework," *RFC 6749*, Internet Engineering Task Force (IETF), Oct. 2012, doi: 10.17487/RFC6749.

[14] *Information technology — Automatic identification and data capture techniques — QR Code bar code symbology specification*, ISO/IEC 18004:2015, International Organization for Standardization, Geneva, Switzerland, 2015.

[15] Grafana Labs, "k6 Load Testing Documentation," 2025. [Online]. Available: https://grafana.com/docs/k6/latest/

[16] G. Blinowski, A. Ojdowska, and A. Przybyłek, "Monolithic vs. Microservice Architecture: A Performance and Scalability Evaluation," *IEEE Access*, vol. 10, pp. 20357–20374, 2022, doi: 10.1109/ACCESS.2022.3152803.

[17] J. Estdale and E. Georgiadou, "Applying the ISO/IEC 25010 Quality Models to Software Product," in *Systems, Software and Services Process Improvement (EuroSPI 2018)*, Communications in Computer and Information Science, vol. 896. Cham, Switzerland: Springer, 2018, pp. 492–503, doi: 10.1007/978-3-030-00434-7_38.

---

# LAMPIRAN

- **Lampiran A — Tautan Sistem & Repositori:**
  - Aplikasi Produksi Live: https://farnovix.web.id
  - Repositori Kode Sumber: https://github.com/faridSrydi/farnofix
  - File Wireframe Figma: https://www.figma.com/design/fE5rhQ8q9Eq6MnN82pgTOc
- **Lampiran B — Dokumen Pendukung Proyek:**
  - Naskah Abstrak & Pemetaan ISO/IEC 25010:2023: [revisi_abstrak_farnovix.md](file:///c:/Users/LENOVO/Downloads/farnovix-web-v2/docs/revisi_abstrak_farnovix.md)
  - Dokumentasi & Galeri 9 Wireframe SVG Hitam-Putih: [wireframe_farnovix.md](file:///c:/Users/LENOVO/Downloads/farnovix-web-v2/docs/wireframe_farnovix.md) & [index.html](file:///c:/Users/LENOVO/Downloads/farnovix-web-v2/docs/wireframes-svg/index.html)
  - Log Lengkap Hasil Pengujian Empiris VPS: [hasil_pengujian_vps_farnovix.md](file:///c:/Users/LENOVO/Downloads/farnovix-web-v2/docs/hasil_pengujian_vps_farnovix.md)
  - Panduan Replikasi Pengujian & Skrip k6: [panduan_pengujian_vps_farnovix.md](file:///c:/Users/LENOVO/Downloads/farnovix-web-v2/docs/panduan_pengujian_vps_farnovix.md) (`benchmarks/k6/01_progressive_load.js`, `benchmarks/k6/02_ticket_war.js`)
  - Panduan Deployment & Migrasi VPS: [panduan_deploy_dan_migrasi_vps.md](file:///c:/Users/LENOVO/Downloads/farnovix-web-v2/docs/panduan_deploy_dan_migrasi_vps.md)
