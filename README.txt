PSYCHREPORT V6.2.2 — PERBAIKAN TEMPLATE LAYANAN & TANDA TANGAN
- Seluruh field layanan (tanggal, sesi, psikolog, input, dan textarea) mengikuti jenis dokumen.
- Label formulir diperbarui sesuai template yang dipilih.
- Ruang tanda tangan dibuat terlihat dengan kotak garis putus-putus pada pratinjau/cetak PDF.
- Cache PWA diperbarui untuk V6.2.2.

CATATAN: Uji hanya dengan data fiktif. Pengujian runtime Safari dan validasi keamanan tetap diperlukan.


PEMBARUAN V6.2.1 — IDENTITAS DAN TANDA TANGAN PSIKOLOG
- Formulir konseling dan MHCU kini menyediakan kolom nama psikolog penanggung jawab/pemeriksa.
- Pratinjau dan PDF menampilkan blok tanda tangan dengan ruang kosong untuk tanda tangan basah setelah dicetak.
- Nama psikolog disimpan bersama dokumen terkait. Dokumen lama yang dibuat sebelum pembaruan dapat menampilkan placeholder nama psikolog.
- Ruang tanda tangan ini bukan tanda tangan elektronik tersertifikasi dan tidak menandatangani dokumen secara digital.

PSYCHREPORT V6.2 — RUANG SERAYA

Pembaruan V6.2:
- Form konseling berubah mengikuti jenis dokumen yang dipilih.
- Form MHCU membedakan lembar internal dan ringkasan untuk peserta.
- Pratinjau/PDF menggunakan urutan dan judul bagian khusus setiap jenis dokumen.
- Label dokumen dipetakan ke Bahasa Indonesia.

Catatan: versi ini masih prototipe. Uji hanya dengan data fiktif. Periksa kembali isi, batas kerahasiaan, dan kesesuaian profesional sebelum penggunaan.

PSYCHREPORT V6.1 — RUANG SERAYA
Paket pengembangan berbasis V5.2. Uji hanya dengan data fiktif.

PERUBAHAN V6.1
- Format salt brankas kini konsisten disimpan sebagai Base64.
- Pembukaan brankas tetap kompatibel dengan salt lama berbentuk Uint8Array.
- Pratinjau laporan menggunakan label Bahasa Indonesia dan menghindari tanggal duplikat.
- Tampilan dokumen dirapikan untuk cetak/simpan PDF.

PENTING
- Buat backup .prbackup sebelum menguji pada perangkat yang memiliki data.
- Jangan gunakan data klien nyata; paket ini belum diaudit keamanan dan belum layak produksi.
- Uji pembuatan brankas, simpan data, kunci, tutup browser, buka ulang, lalu unlock.
- Restore backup mengganti isi brankas; lakukan hanya pada lingkungan uji.

PSYCHREPORT V5.2 — RUANG SERAYA
Paket uji untuk iPhone (Safari/PWA) dan Windows (browser modern).

ISI
- index.html: aplikasi
- manifest.webmanifest: metadata PWA
- sw.js: cache shell aplikasi agar dapat dibuka offline setelah pertama kali dimuat
- icon-180/192/512.png: ikon aplikasi
- README.txt: panduan ini

MULAI
1. Simpan salinan V4; jangan menimpa atau menghapusnya.
2. Unggah seluruh file paket V5 ke repository GitHub Pages yang terpisah atau folder/branch uji. Jangan timpa V4 sebelum pengujian selesai.
3. Buka URL HTTPS di Safari iPhone dan browser Windows.
4. Buat brankas dengan kata sandi kuat minimal 12 karakter.
5. Uji hanya dengan data fiktif.
6. Uji ekspor backup, lalu pulihkan di perangkat uji lain. Pemulihan mengganti seluruh isi brankas lokal.

PERUBAHAN V5.2
- Perbaikan impor: header Google Forms bernomor ("1. Apa alasan...") kini terbaca; kolom "Jenis Layanan" dikenali dan dipetakan ke layanan aplikasi.

PERUBAHAN V5.1
- Perbaikan: catatan administrasi hasil impor CSV kini memakai baris baru yang benar (sebelumnya muncul teks "\\n").
- Perbaikan: backup/penyimpanan tidak lagi berisiko gagal pada data besar.
- Service worker kini network-first: pembaruan langsung terlihat saat online; offline tetap memakai cache.
- Penyimpanan persisten diminta ke browser; peringatan khusus iPhone jika belum ditambahkan ke Layar Utama.
- Ikon aplikasi ditambahkan; tanggal backup terakhir ditampilkan di Beranda.
- Data V5 yang sudah ada tetap terbaca (nama database tidak berubah).

FITUR V5
- Brankas lokal terenkripsi AES-256-GCM; kunci diturunkan PBKDF2-HMAC-SHA-256 (310.000 iterasi).
- Impor CSV hasil ekspor Google Sheets; deteksi duplikat sederhana; pembuatan kode peserta.
- Pendaftaran, profil peserta, status administrasi.
- Dokumentasi konseling individual dan MHCU.
- Pratinjau dokumen dan cetak/simpan PDF melalui dialog browser.
- Tempat Sampah, pemulihan, dan penghapusan permanen.
- Backup terenkripsi .prbackup; restore mengganti isi brankas, tidak menggabungkan data.
- Kunci otomatis setelah 5 menit tidak aktif.

PENTING / BATASAN
- Ini prototipe, bukan sistem rekam medis/rekam psikologis yang telah diaudit atau tersertifikasi.
- Jangan gunakan data klien nyata sebelum penilaian keamanan, privasi, kepatuhan, uji pemulihan, dan uji lintas perangkat selesai.
- Impor CSV diproses lokal; aplikasi tidak terhubung langsung ke Google.
- Header CSV dikenali dengan pencocokan nama kolom. Kolom layanan akan kosong/belum yakin bila pertanyaan layanan belum ditambahkan ke Google Forms.
- Cerita permasalahan awal masuk sebagai informasi pendaftaran dan tidak otomatis menjadi formulasi profesional.
- Duplikasi dideteksi sederhana berdasarkan nomor kontak atau nama+usia; selalu periksa hasil impor secara manual.
- Revisi dokumen menyimpan versi lama di Tempat Sampah, bukan audit trail yang lengkap.
- PDF yang diunduh tidak dilindungi enkripsi brankas aplikasi.
- Penghapusan permanen di aplikasi tidak menjamin penghapusan forensik dari media penyimpanan/backup perangkat.
- Tidak ada sinkronisasi otomatis, multi-user, audit log lengkap, manajemen retensi, atau penghapusan selektif lintas backup.
- MHCU harus menggunakan instrumen, prosedur, interpretasi, dan pelaporan sesuai kompetensi, tujuan, persetujuan, serta ketentuan yang berlaku.
- Periksa kembali isi, identitas, dan kelayakan dokumen sebelum diberikan kepada peserta.
