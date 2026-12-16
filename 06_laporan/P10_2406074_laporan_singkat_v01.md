# Laporan Singkat Pertemuan 10

**Nama:** Muhammad Taufiq  
**NIM:** 2406074  
**Kelas:** C

## Produk

Diagram deployment LAB dan SIA menggambarkan penempatan artifact pada node perangkat pengguna, server aplikasi, dan server basis data serta jalur komunikasi antarnode. Masing-masing diagram menunjukkan artifact antarmuka, artifact layanan pada server aplikasi, dan relasi manifest/deployment. Sumber draw.io dan pratinjau PNG tersedia di `04_model_analisis/P10/LAB` dan `04_model_analisis/P10/SIA`.

## Keterlacakan dan batas

Diagram LAB menggunakan komponen P09 sebagai dasar artifact layanan peminjaman, layanan peralatan, dan antarmuka peminjaman. Diagram SIA menggunakan komponen P09 sebagai dasar artifact layanan hasil studi, layanan data akademik, dan antarmuka akademik. Susunan node, lingkungan eksekusi, dan jalur komunikasi merupakan keputusan desain deployment.

Jobsheet tidak menetapkan teknologi, server, ataupun penyimpanan persisten tertentu. Karena itu, node server dan basis data pada diagram adalah contoh desain; basis data diberi catatan asumsi. Pemeriksaan yang dicatat adalah pemeriksaan mandiri. Rincian artefak ada pada `00_administrasi/P10_2406074_logbook_v01.md` dan metadata LAB/SIA pada `02_template`.
