| Field | Metadata |
|:--|:--|
| ID artefak | LAB-P08-CLASS-DESIGN |
| Judul | Class diagram desain sistem peminjaman dan pengembalian peralatan laboratorium |
| Pertemuan | 08 |
| Sumber | Jobsheet P08; activity P06 LAB-UC01–UC12; sequence P07 LAB-UC03/UC06/UC11; skenario P05 untuk detail pengajuan dan pengembalian. |
| Berkas terkait | `04_model_analisis/P08/LAB/P08_2406074_LAB_class_v01.drawio`; PNG pasangannya. |
| Jenis/status | Class diagram desain / selesai untuk pemeriksaan mandiri |
| Kakas | draw.io; ekspor PNG |
| Pembuat | Muhammad Taufiq, 2406074, Kelas C |
| Versi dan tanggal | v01 / 02/12/2026 |
| Asumsi atau batas | `SistemLaboratorium` ditambahkan sebagai class kontrol agar activity P06 UC01–UC12 terpetakan. `kode`, `nama`, dan `jumlah` pada Peralatan adalah pilihan desain untuk identifikasi, pengelolaan, dan pemeriksaan jumlah. Kelas aktor serta dokumen keluaran tidak dimodelkan sebagai class domain. Multiplisitas relasi inti mengikuti Jobsheet P08. |
| Pemeriksaan atau cakupan | Tiga class domain inti, satu class kontrol, atribut dan method bertipe serta ber-visibility, enumeration status/kondisi, association, composition, multiplisitas, alasan relasi, package, responsibility, serta keterlacakan P06/P07 diperiksa. |
| Riwayat revisi | v01 dibuat dan diperiksa mandiri pada 02/12/2026. Revisi 09/12/2026: class kontrol dan pemetaan operasi UC01–UC12 ditambahkan berdasarkan P06/P07; rincian atribut desain dicatat, lalu PNG diekspor ulang. |
