# Bersihku

Aplikasi web untuk mengelola kebersihan sekolah di SMK Hang Tuah 1. Guru dan siswa masuk sesuai perannya untuk mengatur jadwal piket, melaporkan kondisi kelas, dan mendokumentasikan kegiatan.

## Fitur

- Masuk sebagai guru atau siswa. Tombol tambah, ubah, dan hapus hanya muncul untuk guru.
- Beranda menampilkan jumlah kelas, laporan bulan ini, jumlah foto, piket hari ini, dan laporan terbaru.
- Jadwal piket per kelas: tambah, ubah, hapus, cetak, beserta riwayat perubahannya.
- Laporan kebersihan dengan empat tingkat kondisi, filter per bulan dan kelas, dan ekspor ke PDF lewat dialog cetak browser.
- Galeri foto kegiatan dengan tampilan layar penuh.
- Pengaturan profil sekolah, daftar kelas, pengguna, dan ganti password.
- Pengingat lewat notifikasi browser pada jam yang dipilih.
- Mode gelap.
- Backup seluruh data ke berkas JSON dan pemulihannya, serta reset data.

## Cara kerja data

Semua data tersimpan di `localStorage` browser, tanpa server. Data tidak berpindah antar perangkat atau antar browser, jadi gunakan fitur backup untuk memindahkannya. Password juga disimpan tanpa enkripsi, jadi aplikasi ini cocok sebagai purwarupa, belum untuk dipakai sungguhan.

## Menjalankan

Buka `index.html` di browser. Tidak perlu instalasi.

| Peran | Username | Password |
|---|---|---|
| Guru | `guru` | `guru123` |
| Siswa | `siswa` | `siswa123` |

## Teknologi

HTML, CSS, dan JavaScript tanpa framework.
