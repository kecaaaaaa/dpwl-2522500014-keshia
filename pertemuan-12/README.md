## Pertemuan-12

# P12 - Penyelesaian atau Pengembalian Objek Transaksi dengan MVC
## A. Dokumentasi Persiapan Baseline P11
### A.1. Workspace dan Artefak P11
Artefak P11 telah disalin ke workspace `dpwl-nim\` sebagai dasar pengembangan P12. Pengembangan
dilakukan secara kumulatif dengan mempertahankan struktur aplikasi dan fitur dari pertemuan
sebelumnya.
### A.2. Struktur Aplikasi dan Basis Data
Struktur aplikasi homemade MVC dan konfigurasi basis data MySQL telah diperiksa. Tabel yang
digunakan dalam proses pengembalian meliputi `t_sewa`, `t_pilih`, `t_mobil`, `t_bayar`, `t_penyewa`,
dan `t_kembali`.
Pemeriksaan konfigurasi dan koneksi basis data dilakukan sebelum implementasi P12 dimulai.
### A.3. Pemeriksaan Fitur Serah Terima P11
Fitur serah terima kendaraan P11 diperiksa melalui aplikasi. Pemeriksaan mencakup daftar transaksi,
detail transaksi, informasi penyewa dan kendaraan, proses konfirmasi, pencatatan waktu aktual
pengambilan, perubahan status, serta pencegahan pemrosesan ulang.
Hasil pemeriksaan:
- Status pengujian: Menu serah terima dapat di tampilkan, daftar transaksi yang memenuhi persyaratan serah terima dapat ditampilkan, detail transaksi dan periksa informasi penyewa, pembayaran, serta seluruh kendaraan yang tercatat dapat ditampilkan, proses konfirmasi serah terima kendaraan muncul, semuanya muncul dan dapat dijalankan.
- Temuan: Tidak ada
- Perbaikan: Tidak ada