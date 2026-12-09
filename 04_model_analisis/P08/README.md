# Pertemuan 08 — Class Diagram Desain

Identitas: Muhammad Taufiq · 2406074 · Kelas C

## Hasil

| Area | Sumber draw.io | Ekspor PNG |
|:--|:--|:--|
| Studi kasus LAB | `LAB/P08_2406074_LAB_class_v01.drawio` | `LAB/P08_2406074_LAB_class_v01.png` |
| Tugas SIA | `SIA/P08_2406074_SIA_class_v01.drawio` | `SIA/P08_2406074_SIA_class_v01.png` |

## Acuan dan catatan

Diagram LAB mempertahankan tiga class domain inti Jobsheet P08 (`Peralatan`, `Peminjaman`, `Pengembalian`) dan menambahkan `SistemLaboratorium` sebagai class kontrol agar alur LAB-UC01–UC12 dari activity P06 serta sequence P07 tercakup. Detail pengajuan dan batas validasi pengembalian diselaraskan dengan skenario P05 dan sequence P07 pada `04_model_analisis/P07/LAB`. Atribut `kode`, `nama`, dan `jumlah` pada `Peralatan` adalah pilihan desain untuk mendukung identifikasi, pengelolaan, dan pemeriksaan jumlah; rinciannya tidak ditetapkan sebagai field wajib oleh activity P06.

Diagram SIA diperluas dari minimum Jobsheet P08 (Mahasiswa dan Nilai Mata Kuliah) agar mencakup UC07–UC13. Perluasan ini adalah deviasi yang disengaja dari Tabel 9.5 Jobsheet P08. Class tambahan adalah `MataKuliah`, `Dosen`, `KalenderAkademik`, dan `SistemHasilStudi` sebagai class kontrol; atribut dan method diturunkan dari skenario P05, activity P06, dan sequence P07. Tata letaknya dirapikan menjadi dua baris class dan satu baris catatan agar lebih mudah dibaca. KHS tetap dokumen keluaran, bukan class. Karena rincian field mahasiswa tidak disebut sumber, `nim`, `nama`, `programStudi`, dan `dataAkademikAktif` dipakai sebagai atribut desain yang eksplisit.

Setiap diagram P08 disertai sumber draw.io dan PNG; sequence P07 menyediakan pasangan sumber dan PNG untuk alur fokus yang menjadi dasar pemeriksaan class.

## Keterlacakan SIA terhadap use case

| Use case | Unsur pada class diagram P08 | Catatan |
|:--|:--|:--|
| SIA-UC07 Lihat Kalender Akademik | `KalenderAkademik`: `agenda`, `tanggalMulai`, `tanggalSelesai`, `cekKetersediaan()`, `ambilAgenda()`; `SistemHasilStudi.lihatKalender()` | Sebelumnya keputusan terbuka; kini dimodelkan sebagai class tambahan agar UC07 tercakup penuh. |
| SIA-UC08 Input Nilai Mata Kuliah | `Nilai Mata Kuliah`: `nilai`, `statusPublikasi`, `semester`, `inputNilai(nilai: int)`, `periksaRentang(nilai: int)`, `periksaKelengkapan()`, `sahkan()`, `publikasikan()`; `SistemHasilStudi`: `pilihMataKuliah()`, `tampilkanDaftarMahasiswa()`, `inputNilai()`, `periksaKelengkapan()`, `sahkanNilai()`, `siapkanPublikasi()`, `terbitkanKHS()`, `kirimPemberitahuan()`; `MataKuliah`, `Dosen` | Alur validasi, pengesahan, publikasi, dan pemberitahuan dibagi antara entity dan class kontrol. |
| SIA-UC09 Lihat KHS | `Nilai Mata Kuliah.bacaNilaiTerpublikasi(semester)`; `SistemHasilStudi.lihatKHS(semester)`; association ke `Mahasiswa` | KHS tetap dokumen keluaran, bukan class; pembacaan hanya mengambil nilai berstatus `Terpublikasi`. |
| SIA-UC10–UC13 Kelola Data Mahasiswa | `Mahasiswa`: `nim`, `nama`, `programStudi`, `dataAkademikAktif`, `tambah()`, `ubah()`, `hapus()`, `cekDataAkademikAktif()`; `SistemHasilStudi.kelolaDataMahasiswa()` | Pemeriksaan data akademik aktif untuk UC13 dinyatakan sebagai atribut dan method eksplisit. |

## Keterlacakan LAB terhadap use case

| Use case | Unsur pada class diagram P08 | Dasar alur |
|:--|:--|:--|
| LAB-UC01 Lihat Ketersediaan Peralatan | `Peralatan.periksaKetersediaan()`; `SistemLaboratorium.lihatKetersediaan()` | Activity P06 menampilkan daftar/status peralatan; sequence P07 menguji ketersediaan sebelum pengajuan. |
| LAB-UC02, UC08–UC10 Kelola Data Peralatan | `Peralatan.tambah()`, `ubah()`, `hapus()`; `SistemLaboratorium.kelolaDataPeralatan()` | P06 memisahkan operasi tambah, ubah, dan hapus; syarat hapus tetap pada validasi sistem. |
| LAB-UC03–UC05 Pengajuan, pemeriksaan ketersediaan, bukti | `Peminjaman.ajukan()`, `nomorPengajuan`, `jumlah`, `tanggalPinjam`, `rencanaKembali`, `keperluan`; `SistemLaboratorium.ajukanPeminjaman()`, `cetakBukti()` | Sequence P07 menetapkan nomor/status pengajuan dan alur alternatif tidak tersedia; cetak bukti bersyarat. |
| LAB-UC06 Proses Keputusan Peminjaman | `Peminjaman.prosesKeputusan()`, `setujui()`, `tolak()`; `StatusPeminjaman`; `SistemLaboratorium.prosesKeputusan()` | P06/P07 menetapkan keputusan Setujui/Tolak dan perubahan status pengajuan. |
| LAB-UC07 Lihat Laporan Peminjaman | `SistemLaboratorium.lihatLaporan()` | Activity P06 mencakup pemilihan periode dan tampilan laporan; laporan adalah keluaran, bukan class domain tambahan. |
| LAB-UC11–UC12 Pengembalian dan pemeriksaan kondisi | `Pengembalian.jumlahKembali`, `tanggalKembali`, `kondisiSaatKembali`, `catatPengembalian()`; `Peralatan.periksaKondisi()`; `SistemLaboratorium.catatPengembalian()`, `periksaKondisi()` | Sequence P07 membatasi pengembalian pada status Dipinjam, memvalidasi jumlah, mencatat kondisi, lalu menutup peminjaman sebagai Selesai. |

Kelas `SistemLaboratorium` merangkum tanggung jawab sistem yang tampak pada activity P06; kelas aktor (Peminjam, Petugas, Kepala Laboratorium) dan keluaran laporan/bukti tidak dibuat sebagai class domain. Diagram tidak menambahkan reservasi stok, denda, atau alur perbaikan karena aturan tersebut tidak ditetapkan P06/P07.
