# Pertemuan 09 - Component Diagram

Identitas: Muhammad Taufiq | 2406074 | Kelas C

## Hasil

| Area | Sumber draw.io | Pratinjau PNG |
|:--|:--|:--|
| Studi kasus LAB (template) | `LAB/P09_2406074_LAB_component_v01.drawio` | Belum tersedia pada folder LAB. |
| Tugas SIA | `SIA/P09_2406074_SIA_component_v01.drawio` | `SIA/P09_2406074_SIA_component_v01.png` |

## Dasar desain SIA

Diagram SIA mengikuti susunan template LAB: komponen antarmuka, komponen layanan utama, komponen pengelola data, interface layanan di antara komponen, dan dependency. Isi diambil dari proyek SIA pada pertemuan sebelumnya: class P08 sebagai isi komponen, sequence P07 sebagai sumber alur aktor dan layanan, serta activity P06 sebagai konteks proses input nilai dan publikasi KHS.

- **Antarmuka SIA** menerima alur Dosen, Admin Akademik, dan Mahasiswa dari sequence P07.
- **Pengelola Hasil Studi** memuat `SistemHasilStudi` dan `Nilai Mata Kuliah`; interface-nya memuat input, pemeriksaan, pengesahan, publikasi, pemberitahuan, dan akses KHS.
- **Pengelola Data Akademik** memuat `Mahasiswa`, `MataKuliah`, `Dosen`, dan `KalenderAkademik`; interface-nya memakai operasi domain yang tersedia pada class P08.
- KHS adalah dokumen keluaran, bukan komponen atau class.

Nama interface dan pembagian komponen adalah keputusan desain arsitektur P09 yang mengelompokkan class P08; bukan class atau layanan baru pada skenario sebelumnya.

## Administrasi

- Logbook: `00_administrasi/P09_2406074_logbook_v01.md`
- Metadata LAB: `02_template/P09_LAB_metadata_artefak-v01.md`
- Metadata SIA: `02_template/P09_SIA_metadata_artefak-v01.md`
- Laporan singkat: `06_laporan/P09_2406074_laporan_singkat_v01.md`
