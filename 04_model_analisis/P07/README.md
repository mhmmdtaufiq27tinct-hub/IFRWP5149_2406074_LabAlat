# Pertemuan 07 — Sequence Diagram

**Identitas:** Muhammad Taufiq · 2406074 · Kelas C

Empat produk final sesuai Jobsheet P07: tiga sequence LAB (UC03, UC06, UC11) dan satu sequence SIA gabungan Input Nilai sampai Lihat KHS. Setiap produk memiliki file draw.io dan PNG dengan nama dasar yang sama.

| Produk final | Draw.io | PNG |
|---|---|---|
| LAB-UC03 Ajukan Peminjaman | [Sumber](LAB/P07_2406074_LAB_sequence_peminjaman_v01.drawio) | [Pratinjau](LAB/P07_2406074_LAB_sequence_peminjaman_v01.png) |
| LAB-UC06 Proses Keputusan Peminjaman | [Sumber](LAB/P07_2406074_LAB_sequence_keputusan_v01.drawio) | [Pratinjau](LAB/P07_2406074_LAB_sequence_keputusan_v01.png) |
| LAB-UC11 Catat Pengembalian Peralatan | [Sumber](LAB/P07_2406074_LAB_sequence_pengembalian_v01.drawio) | [Pratinjau](LAB/P07_2406074_LAB_sequence_pengembalian_v01.png) |
| SIA Input Nilai sampai Lihat KHS | [Sumber](SIA/P07_2406074_SIA_sequence_v01.drawio) | [Pratinjau](SIA/P07_2406074_SIA_sequence_v01.png) |

## Dasar sinkronisasi

- LAB-UC03 mengikuti skenario P05 Tabel 5.1 dengan `ref` Periksa Ketersediaan (UC04), `alt` ketersediaan dan kelengkapan, `break` pada penolakan peralatan tidak tersedia, serta `opt` Cetak Bukti Pengajuan (UC05) beserta condition dan extension point.
- LAB-UC06 mengikuti P05 Tabel 5.10, termasuk daftar status Menunggu Keputusan, cabang pengajuan tidak ditemukan/status berubah, dan hasil Disetujui atau Ditolak.
- LAB-UC11 mengikuti P05 Tabel 5.12–5.13, termasuk validasi jumlah, status Dipinjam, `ref` Periksa Kondisi (UC12), kondisi rusak tanpa denda, catat pengembalian, dan status Selesai.
- SIA menggabungkan SIA-UC08/09 P05 dan pengesahan/publikasi dari activity P06. Lifeline wajib: Dosen, `:Sistem Hasil Studi`, `:Nilai Mata Kuliah`, Admin Akademik, dan Mahasiswa. KHS tampil sebagai keluaran, bukan lifeline.
- Pesan operasi memakai method class P08. Pembacaan dan perubahan atribut ditulis sebagai data/status. Activation bar berada pada penerima pesan; balasan memakai garis putus-putus dengan panah terbuka.

## Arsip

File `*_fragment_arsip.*` adalah potongan sebelum penggabungan/perapian dan bukan deliverable final. Gunakan empat pasangan file pada tabel di atas.
