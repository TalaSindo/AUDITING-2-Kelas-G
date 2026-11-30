# Perbandingan Siklus Akuntansi dan Siklus Audit (Materi Auditing 2)

Gambar yang Anda unggah menggambarkan perbedaan mendasar antara **arah aliran penyusunan informasi keuangan (Siklus Akuntansi)** dan **arah aliran pengujian bukti oleh auditor (Siklus Audit)**. Dalam mata kuliah **Auditing 2**, konsep ini menjadi fondasi utama saat auditor merancang *audit program* untuk menguji berbagai siklus transaksi (seperti Siklus Pendapatan, Siklus Pengeluaran, Siklus Persediaan, dan Siklus Kas).

---

## 1. Siklus Akuntansi (*Accounting Cycle*) — Alur Maju (*Forward*)

Siklus akuntansi menunjukkan bagaimana transaksi bisnis diolah secara kronologis dari bukti mentah hingga menjadi ringkasan laporan keuangan yang siap digunakan oleh pemangku kepentingan:

1. **Dokumen Sumber (*Source Documents*):** Titik awal terjadinya transaksi ekonomi (contoh: *Sales Order*, *Bill of Lading/Surat Jalan*, *Sales Invoice*, bukti transfer kas).
2. **Jurnal (*Journals*):** Pencatatan transaksi pertama kali (*book of original entry*) secara kronologis ke dalam jurnal umum atau jurnal khusus (contoh: *Sales Journal*, *Cash Receipts Journal*).
3. **Buku Besar (*General Ledger*) & Buku Pembantu (*Subsidiary Ledger*):** 
   * Dari jurnal, transaksi di-*posting* ke **Buku Besar** untuk mengakumulasi saldo per akun (misalnya total Piutang Usaha).
   * Secara paralel, transaksi juga dicatat ke **Buku Pembantu** untuk merinci saldo per entitas individual (misalnya rincian piutang per masing-masing nama pelanggan).
4. **Laporan Keuangan (*Financial Statements*):** Saldo akhir dari Buku Besar dirangkum menjadi Laporan Posisi Keuangan (Neraca), Laporan Laba Rugi, Laporan Perubahan Ekuitas, dan Laporan Arus Kas.

---

## 2. Siklus Audit (*Audit Cycle*) — Alur Mundur (*Backward*)

Dalam **Auditing 2**, auditor bekerja dari titik akhir proses akuntansi menuju ke awal terjadinya transaksi untuk membuktikan kewajaran angka yang disajikan manajemen:

$$\text{Laporan Keuangan} \longrightarrow \text{Buku Besar} \longrightarrow \text{Buku Pembantu} \longrightarrow \text{Jurnal} \longrightarrow \text{Dokumen Sumber}$$

Alasan utama mengapa siklus audit berjalan terbalik adalah karena **tanggung jawab penyusunan laporan keuangan berada di tangan manajemen**, sedangkan tugas auditor adalah memverifikasi klaim (asersi) angka-angka yang sudah tertera di dalam laporan keuangan tersebut.

### Langkah-Langkah Alur Kerja Auditor:
1. **Dari Laporan Keuangan ke Buku Besar:** Auditor mencocokkan angka pada pos laporan keuangan (misalnya saldo Kas atau Piutang Usaha di Neraca) dengan saldo akhir pada akun terkait di Buku Besar (*Lead Schedule*).
2. **Dari Buku Besar ke Buku Pembantu:** Auditor memverifikasi kesesuaian antara saldo kontrol di Buku Besar dengan total rincian di Buku Pembantu (contoh: melakukan rekonsiliasi antara total Piutang Usaha dengan *Aging Schedule* / daftar piutang per pelanggan).
3. **Dari Buku Pembantu ke Jurnal:** Auditor memilih sampel transaksi dari rincian buku pembantu dan menelusurinya ke catatan jurnal untuk memeriksa ketepatan klasifikasi akun, periode pencatatan (*cut-off*), dan perhitungan matematis (*footing/cross-footing*).
4. **Dari Jurnal ke Dokumen Sumber:** Auditor memeriksa dokumen fisik atau elektronik asli yang mendasari pencatatan jurnal tersebut untuk memastikan transaksi benar-benar terjadi dan telah diotorisasi dengan sah.

---

## 3. Hubungan dengan Teknik Pengujian & Asersi Audit (Inti Auditing 2)

Dalam **Auditing 2**, arah panah pada gambar di atas berkaitan langsung dengan **dua teknik pengumpulan bukti audit** (*audit procedures*) dan **asersi manajemen** yang diuji:

| Aspek Perbandingan | **Vouching** (Mengikuti Siklus Audit) | **Tracing** (Mengikuti Siklus Akuntansi) |
| :--- | :--- | :--- |
| **Arah Pengujian** | **Mundur (*Backward*):** Dari Laporan Keuangan / Buku Besar / Jurnal $\rightarrow$ menuju **Dokumen Sumber**. | **Maju (*Forward*):** Dari **Dokumen Sumber** $\rightarrow$ menuju Jurnal / Buku Besar / Laporan Keuangan. |
| **Asersi yang Diuji** | **Keterjadian (*Occurrence*)** & **Keberadaan (*Existence*)**. | **Kelengkapan (*Completeness*)**. |
| **Risiko yang Dideteksi** | **Lebih Saji (*Overstatement*)** — mendeteksi pencatatan transaksi fiktif atau pendapatan/aset yang dibesar-besarkan tanpa bukti nyata. | **Kurang Saji (*Understatement*)** — mendeteksi transaksi sah yang lupa atau sengaja tidak dicatat ke dalam pembukuan. |
| **Contoh Penerapan (Siklus Pendapatan)** | Memilih sampel angka penjualan di *Sales Journal*, lalu memeriksa apakah ada *Sales Invoice* dan *Surat Jalan (BL)* yang sah. | Mengambil sampel tumpukan *Surat Jalan (BL)* dari gudang, lalu mengecek apakah semuanya sudah ditagih dan dicatat di *Sales Journal*. |

---

## Ringkasan Utama untuk Ujian / Kuliah Auditing 2
* **Siklus Akuntansi** bergerak dari **bukti transaksi menuju laporan keuangan** (proses agregasi/peringkasan).
* **Siklus Audit** bergerak dari **laporan keuangan menuju bukti transaksi** (proses verifikasi/pembuktian) guna mengumpulkan bukti audit yang cukup dan tepat (*sufficient appropriate audit evidence*) sesuai standar audit (SA 500).
* Meskipun alur utama audit bergerak mundur (*vouching*), auditor tetap harus melakukan pengujian searah siklus akuntansi (*tracing*) untuk memastikan tidak ada transaksi atau liabilitas yang disembunyikan (*completeness*).