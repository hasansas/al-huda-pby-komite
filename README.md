# Mockup APK Pembiayaan Komite

Buka `index.html` di browser dengan koneksi internet. Vue, Vuetify, ikon dan font dimuat melalui CDN. Pilih **Lanjutkan untuk masuk**, lalu gunakan pemilih peran di bagian atas untuk melihat contoh antrean yang berbeda.

Contoh alur yang dapat dicoba:

- **MMC**: buka tugas survei Siti Rahmawati; mulai tugas, isi hasil, atau simulasikan perubahan ACC ke jenjang lain.
- **PBK**: buka tugas Budi Santoso, mulai dan unggah nama berkas contoh; tugas MMC contoh akan terbuka.
- **S. RISK**: buka keputusan Komite Area Fajar Hidayat, mulai dan sertakan BA contoh; hasilnya membuka tugas Maker.
- **Maker / Admin Cabang → Admin PBY → Koordinator Admin**: coba penyiapan dan penerbitan akad Nur Aisyah dengan mengganti peran sesuai tahap.
- **Admin Cabang**: contoh realisasi Dewi Lestari telah menyediakan status akad ditandatangani.
- **Marketing / LO**: tambah dan lihat data potensi. Arsip dapat dibuka dari sidebar desktop atau halaman Akun pada mobile.

Prototipe ini menggunakan data contoh dan menyimpan nama file, tindakan dan status dalam `localStorage` browser dengan kunci `alhuda-komite-mockup-v1`. Hapus kunci tersebut untuk mengembalikan contoh awal. Jangan masukkan data pribadi atau dokumen asli.

Ini bukan aplikasi operasional: login/SSO, otorisasi server, pemeriksaan dokumen, unggah file, tanda tangan, CIF, pencairan dan integrasi antar-aplikasi belum terhubung. Pratinjau dokumen adalah ilustrasi. Perubahan jenjang hanya membentuk tugas tinjau ulang contoh; pembentukan seluruh tugas, dependensi, hak dan keputusan berdasarkan kebijakan belum diimplementasikan. Beberapa ketentuan bisnis masih memerlukan pengesahan sebagaimana tercantum dalam PRD dan dokumen induk.
