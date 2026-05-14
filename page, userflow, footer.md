Dokumen ini menyajikan rincian lengkap mengenai fitur, informasi, dan alur kerja aplikasi untuk peran Dispatcher dan Kurir.

---

## **1\. Halaman yang Ada pada Kedua Jenis Pengguna**

Halaman-halaman ini merupakan pintu masuk utama bagi semua pengguna sistem.

### **A. Halaman Splash Screen & Onboarding**

* **Tujuan:** Memberikan branding awal dan memperkenalkan alur kerja sistem berbasis AI.  
* **Informasi yang Ditampilkan:**  
  * Logo dan nama aplikasi dengan animasi loading.  
  * **Status Sinkronisasi Awal:** "Checking AI Services...", "Loading Route Data...", dan "Connecting to Backend...".  
  * **Onboarding Carousel:** Penjelasan Smart Logistics, cara scan paket, bantuan routing AI, dan cara melaporkan kondisi jalan.  
* **Tombol:** Next, Back, Skip, Get Started.  
* **Komponen Tambahan:** Progress indicator onboarding dan permintaan izin (*permission*) kamera, GPS, serta notifikasi.

### **B. Halaman Login & Authentication**

* **Informasi yang Ditampilkan:** Logo, input email, input password, dan *remember me checkbox*.  
* **Tombol:** Login, Forgot Password, Help, Contact Dispatcher.  
* **Komponen Tambahan:** Show/Hide password, login biometrik (sidik jari/wajah), dan pesan error (kredensial tidak valid atau server tidak tersedia).

---

## **2\. Halaman Khusus Dispatcher**

Halaman ini dirancang khusus untuk fungsi pengawasan dan manajemen tingkat makro.

### **A. Dispatcher Main Dashboard**

* **Fungsi:** Pusat monitoring seluruh operasional logistik secara real-time.  
* **Informasi yang Ditampilkan:**  
  * **Fleet Summary:** Total kurir aktif, total paket hari ini, paket delivered, paket pending, dan *failed delivery count*.  
  * **Alert Panel:** *High traffic warning*, kurir offline, dan SOS alert.  
  * **Operational Metrics:** *Delivery success rate* dan *AI clarification success rate*.  
* **Tombol:** Open Live Fleet Map, View AI Queue, Reassign Package, Refresh System.

### **B. Live Fleet Monitoring Map**

* **Fungsi:** Memantau seluruh armada dan aktivitas pengiriman secara real-time.  
* **Informasi yang Ditampilkan:** Posisi seluruh kurir, rute pengiriman aktif, *traffic heatmap*, dan penanda insiden (*incident markers*).  
* **Tombol:** Focus Courier, Contact Courier, Open Courier Detail.

### **C. Package Assignment Management**

* **Fungsi:** Mengelola distribusi paket ke kurir.  
* **Informasi yang Ditampilkan:** ID Paket, kurir yang ditugaskan, dan status pengiriman.  
* **Tombol:** Assign Courier, Reassign Package, Cancel Delivery.

### **D. Incident Management Page**

* **Fungsi:** Mengelola laporan insiden operasional dan kondisi jalan.  
* **Informasi yang Ditampilkan:** Jenis insiden, lokasi kejadian, kurir pelapor, timestamp, dan dampak terhadap rute.  
* **Tombol:** Confirm Incident, Reject Report, Trigger Re-routing, Notify Nearby Couriers, Escalate Emergency.

### **E. SOS & Emergency Center**

* **Fungsi:** Menangani kondisi darurat kurir.  
* **Informasi yang Ditampilkan:** Kurir yang menekan SOS, lokasi GPS terakhir, paket yang tersisa, jenis emergency, dan status bantuan.  
* **Tombol:** Contact Courier, Dispatch Emergency Support, Freeze Route, Reassign Remaining Packages, Notify Supervisor.

---

## **3\. Halaman Khusus Kurir**

Halaman ini difokuskan pada eksekusi pengiriman lapangan dan interaksi paket.

### **A. Halaman Home (Dashboard)**

* **Tujuan:** Pusat kontrol utama kurir.  
* **Informasi yang Ditampilkan:**  
  * **User Summary:** Nama, ID Kurir, shift aktif, dan zona operasional.  
  * **Task Summary:** Statistik paket (total, delivered, pending, failed).  
  * **AI Status:** Status OCR Agent, Routing Agent, Communication Agent, dan timestamp sinkronisasi terakhir.  
  * **Traffic & Weather:** Kemacetan area, prediksi hujan, dan risiko keterlambatan.  
  * **Vehicle Info:** Jenis kendaraan dan kapasitas tersisa.  
* **Tombol:** Start Route, Scan New Package, Open Manifest, View Map, Refresh AI Sync.  
* **Komponen Tambahan:** Progress bar pengiriman, *mini map preview*, serta kartu rekomendasi AI (misal: "Mulai dari Cluster B dulu").

### **B. Halaman Package Scanner**

* **Informasi yang Ditampilkan:** Live camera preview dengan bounding box OCR, skor kepercayaan AI, dan entitas yang terdeteksi (nama, jalan, kota, kode pos).  
* **Tombol:** Capture, Retake, Flash Toggle, Upload dari Galeri, Confirm Parsing, Manual Edit, Submit Package.  
* **Komponen Tambahan:** Penanganan error (teks tidak terbaca/alamat tidak lengkap) dan saran AI untuk auto-complete alamat.

### **C. Halaman Manifest (Task List)**

* **Informasi yang Ditampilkan:** Detail cluster area (nama, jumlah paket, total ETA) dan kartu paket (nama penerima, alamat, ETA, prioritas, status).  
* **Tombol:** Start Delivery, Re-optimize Route, Filter, Search, Sort, Open Map.  
* **Komponen Tambahan:** Swipe action (tandai selesai/lapor masalah) dan lencana AI (ETA yang disesuaikan lalu lintas).

### **D. Halaman Map & Live Navigation**

* **Fungsi:** Navigasi interaktif dengan rute yang dioptimalkan AI.

### **E. Halaman Delivery Detail & AI Chat Log**

* **Informasi yang Ditampilkan:** Alamat lengkap, koordinat GPS, detail paket, catatan pengiriman, serta **AI Chat Transcript** (percakapan AI dengan pelanggan).  
* **Tombol:** Call Customer, Chat Customer, Open Navigation, Complete Delivery, Report Problem.  
* **Komponen Tambahan:** Skor kepercayaan, tingkat risiko pengiriman, dan instruksi *drop-off* yang direkomendasikan.

### **F. Halaman Proof of Delivery (PoD)**

* **Informasi yang Ditampilkan:** Nama penerima, lokasi pengiriman, timestamp, dan validasi GPS.  
* **Tombol:** Take Photo, Retake Photo, Upload Signature, Confirm Delivery, Mark Failed, Save Draft.  
* **Status Pengiriman:** Mencakup kategori Sukses (langsung, sekuriti, *parcel box*) dan Gagal (rumah kosong, alamat salah, lokasi tidak aman).  
* **Komponen Tambahan:** Input tanda tangan digital, cek kualitas gambar oleh AI, serta geotagging otomatis.

### **G. Halaman Pendukung Lainnya (Kurir):**

* **History & Analytics:** Riwayat pengiriman, statistik performa (on-time rate, durasi rata-rata), dan grafik performa mingguan/bulanan.  
* **Inbox & Notifications:** Notifikasi perubahan rute, peringatan AI, dan pengumuman dari Dispatcher.  
* **Profile & Vehicle Setting:** Data pribadi, data kendaraan (plat nomor, payload, jenis bahan bakar), dan *vehicle health checklist*.  
* **Help Center:** FAQ, SOP, video tutorial, dan tombol **SOS** (memicu rute dijeda, dispatcher diberitahu, dan paket direassign).  
* **Settings:** Preferensi navigasi, bahasa, mode gelap, dan pengaturan peta offline.  
* **AI Clarification Queue:** Daftar paket bermasalah yang butuh klarifikasi manual atau AI.  
* **Route Optimization Summary:** Hasil keputusan AI mengenai total stop, estimasi waktu, risiko trafik, dan estimasi bahan bakar sebelum mulai rute.  
* **Incident Report Detail:** Detail laporan kondisi jalan dari kurir lain.  
* **Offline Recovery / Sync Manager:** Mengelola sinkronisasi data yang tertunda saat koneksi kembali tersedia.

---

## **4\. Alur Penggunaan Semua Halaman (User Flow)**

Berdasarkan fungsi halaman-halaman di atas, berikut adalah alur penggunaan sistem secara menyeluruh:

1. **Inisialisasi (Common):** Pengguna membuka aplikasi, melihat branding di **Splash Screen**, menyelesaikan **Onboarding**, lalu melakukan **Login** (mendukung biometrik).  
2. **Persiapan & Input (Kurir):**  
   * Kurir memastikan status kendaraan di **Profile & Vehicle Setting**.  
   * Kurir memindai paket di **Package Scanner**. AI memproses data (OCR) dan memvalidasi alamat.  
   * Jika ada alamat tidak jelas, sistem memasukkannya ke **AI Clarification Queue** untuk diklarifikasi melalui AI Chat atau manual.  
3. **Perencanaan Rute (Kurir & AI):**  
   * Setelah paket siap, kurir meninjau **Route Optimization Summary** untuk melihat estimasi waktu dan risiko.  
   * Kurir menekan "Start Delivery" di **Manifest** atau **Home** untuk memulai rute.  
4. **Eksekusi & Navigasi (Kurir):**  
   * Kurir mengikuti panduan di **Map & Live Navigation**.  
   * Jika menemukan kendala jalan, kurir melaporkannya, yang kemudian muncul di **Incident Report Detail** bagi kurir lain dan di **Incident Management** bagi Dispatcher.  
5. **Pengawasan & Manajemen (Dispatcher):**  
   * Dispatcher memantau pergerakan kurir secara real-time melalui **Live Fleet Monitoring Map**.  
   * Jika terjadi masalah beban kerja, Dispatcher menggunakan **Package Assignment Management** untuk melakukan *reassign* paket.  
6. **Penyelesaian Pengiriman (Kurir):**  
   * Di lokasi tujuan, kurir melihat detail di **Delivery Detail** dan melakukan verifikasi di **Halaman PoD** (foto, tanda tangan, geotagging).  
7. **Penanganan Darurat (SOS Flow):**  
   * Jika kurir dalam bahaya, tombol SOS di **Help Center** ditekan.  
   * Sistem otomatis menjeda rute, dan Dispatcher mengambil tindakan di **SOS & Emergency Center** (kirim bantuan atau reassign sisa paket).  
8. **Pasca Operasional (Kurir):**  
   * Kurir meninjau performa di **History & Analytics**.

## **5\. Footer Menu**

Kurir:

### **Rekomendasi Menu Footer (Bottom Navigation)**

**1\. Home / Dashboard (Halaman 3\)**

* **Alasan:** Ini adalah pusat kontrol (*command center*). Kurir butuh melihat secara cepat ringkasan performa hari ini, status AI, dan rekomendasi awal sebelum mulai bergerak.

**2\. Manifest / Task List (Halaman 5\)**

* **Alasan:** Ini adalah "nyawa" pekerjaan kurir. Mereka akan membuka halaman ini puluhan kali sehari untuk melihat daftar paket, memfilter prioritas, dan mengecek paket mana yang butuh klarifikasi AI.

**3\. Map / Live Navigation (Halaman 6\)**

* **Alasan:** Saat kurir sedang di jalan, ini adalah layar yang paling lama terbuka. Meletakkannya di footer memudahkan kurir beralih dengan cepat dari daftar paket (Manifest) ke tampilan rute tanpa harus *back* berkali-kali.

**4\. Inbox & Notifications (Halaman 10\)**

* **Alasan:** Karena aplikasi ini menggunakan sistem AI (seperti peringatan cuaca, macet, atau *re-route* otomatis) dan instruksi dari *dispatcher*, kurir harus bisa mengakses notifikasi kapan saja dengan satu ketukan.

**5\. Profile & Settings (Gabungan Halaman 11 & 13\)**

* **Alasan:** Berfungsi sebagai "pintu masuk" ke fitur-fitur sekunder. Daripada memenuhi footer, halaman profil ini nantinya akan membawahi halaman lain (seperti *History, Help Center, Offline Manager*).

6\. **Floating Action Button (FAB)** — tombol bulat besar yang menonjol di tengah-tengah menu footer untuk halaman scanner

Dispatcher:

1. Dashboard (Home): Sebagai pusat kendali utama untuk melihat Fleet Summary (total kurir aktif, paket delivered/pending), Alert Panel, dan Operational Metrics secara cepat

.

2. Live Map: Akses langsung ke Live Fleet Monitoring Map untuk memantau posisi seluruh kurir secara real-time, melihat traffic heatmap, serta memantau rute pengiriman yang sedang aktif

.

3. Assignments: Menu untuk mengelola Package Assignment Management, di mana dispatcher bisa dengan cepat menugaskan kurir, melakukan reassign paket, atau membatalkan pengiriman

.

4. Center: Menggabungkan fungsi Incident Management dan SOS & Emergency Center

. Menu ini sangat krusial agar dispatcher bisa segera merespons laporan kendala jalan dari kurir atau menangani kondisi darurat (SOS) yang membutuhkan tindakan instan seperti freeze route atau pengiriman bantuan  
.

5. Analytics/Reports: (Merujuk pada struktur umum sistem) Untuk meninjau riwayat performa operasional, tingkat keberhasilan pengiriman (success rate), dan efisiensi rute yang telah diselesaikan

.

