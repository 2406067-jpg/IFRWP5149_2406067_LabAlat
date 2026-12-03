# IFRWP5149 – Praktikum Analisis dan Desain Berorientasi Objek

Repositori ini berisi seluruh artefak praktikum mata kuliah **IFRWP5149 Praktikum Analisis dan Desain Berorientasi Objek**, Program Studi S1 Teknik Informatika, Institut Teknologi Garut.

---

## Identitas

| Atribut | Keterangan |
| :--- | :--- |
| **Nama** | Dicki Firgiawan |
| **NIM** | 2406067 |
| **Program Studi** | S1 Teknik Informatika |
| **Institusi** | Institut Teknologi Garut |
| **Semester** | 5 |
| **Mata kuliah** | IFRWP5149 Praktikum Analisis dan Desain Berorientasi Objek |
| **Folder induk** | `IFRWP5149_2406067_LabAlat` |

---

## Daftar Isi

- [Studi Kasus](#studi-kasus)
- [Ringkasan Progres Pertemuan](#ringkasan-progres-pertemuan)
- [Struktur Folder Lengkap](#struktur-folder-lengkap)
- [Penjelasan Tiap Folder](#penjelasan-tiap-folder)
- [Pertemuan 7: Sequence Diagram](#pertemuan-7-sequence-diagram)
- [Konvensi Penamaan](#konvensi-penamaan)
- [Alur Kerja](#alur-kerja)
- [Tools](#tools)
- [Catatan dan Tindak Lanjut](#catatan-dan-tindak-lanjut)
- [Referensi](#referensi)

---

## Studi Kasus

Praktikum memakai dua studi kasus yang dikerjakan paralel sejak Pertemuan 1.

| Kode | Studi kasus | Peran |
| :--- | :--- | :--- |
| **LAB** | Sistem Informasi Peminjaman dan Pengembalian Peralatan Laboratorium Kampus | Kasus yang dipandu jobsheet |
| **SIA** | Sistem Informasi Akademik | Tugas mandiri tiap pertemuan |

Use case yang dipakai pada pertemuan terakhir (P07):

| Kasus | ID | Nama use case |
| :--- | :--- | :--- |
| **LAB** | `LAB-UC03` | Ajukan Peminjaman |
| **LAB** | `LAB-UC04` | Periksa Ketersediaan (di-include) |
| **LAB** | `LAB-UC05` | Cetak Bukti Pengajuan (extend) |
| **LAB** | `LAB-UC06` | Proses Keputusan Peminjaman |
| **LAB** | `LAB-UC11` | Catat Pengembalian Peralatan |
| **LAB** | `LAB-UC12` | Periksa Kondisi Peralatan (di-include) |
| **SIA** | `SIA-UC08` | Input Nilai Mata Kuliah |
| **SIA** | `SIA-UC09` | Lihat KHS |

---

## Ringkasan Progres Pertemuan

| Pertemuan | Topik | Folder utama | Status |
| :--- | :--- | :--- | :--- |
| **P01** | Orientasi dan latihan awal draw.io (activity) | `03_latihan_tools/`, `06_laporan/` | Selesai |
| **P02** | Notasi use case | `03_latihan_tools/P02/`, `01_skenario/` | Selesai |
| **P03** | Use case diagram dan deskripsi | `03_latihan_tools/P03/`, `04_model_analisis/P03/` | Selesai |
| **P04** | Use case diagram kumulatif dan kebutuhan | `03_latihan_tools/P04/`, `04_model_analisis/P04/` | Selesai |
| **P05** | Skenario use case | `04_model_analisis/P05/`, `01_skenario/` | Selesai |
| **P06** | Activity diagram | `04_model_analisis/P06/` | Selesai |
| **P07** | Sequence diagram | `04_model_analisis/P07/` | Diagram selesai, logbook dan berkas pendukung menyusul |

---

## Struktur Folder Lengkap

```text
IFRWP5149_2406067_LabAlat/
├── README.md
│
├── 00_administrasi/
│   ├── P01_2406067_logbook_v01.md
│   ├── P02_2406067_logbook_v01.md
│   ├── P03_2406067_logbook_v01.md
│   ├── P04_2406067_logbook_v01.md
│   ├── P05_2406067_logbook_v01.md
│   └── P06_2406067_logbook_v01.md
│
├── 01_skenario/
│   ├── S-ORI-01_orientasi_kasus_v01.md
│   ├── P02_LAB_skenario_v01.md
│   ├── P02_SIA_skenario_v01.md
   ├── P03_LAB_skenario_v01.md
   ├── P03_SIA_skenario_v01.md
   ├── P04_LAB_skenario_v01.md
   ├── P04_LAB_kebutuhan_v01.md
   ├── P04_SIA_skenario_v01.md
   ├── P04_SIA_kebutuhan_v01.md
   ├── P05_LAB_skenario_v01.md
   ├── P05_SIA_skenario_v01.md
   ├── P05_2406067_LAB_telaah_skenario_v01.docx
   └── P05_2406067_SIA_skenario_v01.docx
│
├── 02_template/
│   ├── template_metadata_artefak_v01.md
│   ├── P02_metadata_artefak.v01.md
│   ├── P03_metadata_artefak.v01.md
│   ├── P04_metadata_artefak_v01.md
│   ├── P05_metadata_artefak_v01.md
│   └── P06_metadata_artefak.v01.md
│
├── 03_latihan_tools/
│   ├── P01_2406067_latihan_activity_v01.drawio
│   ├── P01_2406067_latihan_activity_v01.md.drawio.png
│   ├── P02/
│   │   ├── LAB/
│   │   │   └── P02_2406067_LAB_notasi_usecase_v01.drawio.png
│   │   └── SIA/
│   │       ├── P02_2406067_SIA_notasi_v01.drawio
│   │       ├── P02_2406067_SIA_notasi_v01.drawio.png
│   │       ├── P02_2406067_SIA_perbaikan_notasi_v01.drawio
│   │       └── P02_2406067_SIA_perbaikan_notasi_v01.drawio.png
│   ├── P03/
│   │   ├── LAB/
│   │   │   ├── P03_2406067_LAB_usecase_v01.drawio
│   │   │   ├── P03_2406067_LAB_usecase_v01.drawio.png
│   │   │   └── P03_2406067_LAB_deskripsi_v01.md
│   │   └── SIA/
│   │       ├── P03_2406067_SIA_usecase_v01.drawio
│   │       ├── P03_2406067_SIA_usecase_v01.png
│   │       └── P03_2406067_SIA_deskripsi_v01.md
│   └── P04/
│       ├── LAB/
│       │   ├── P04_2406067_LAB_usecase_v01..drawio
│       │   ├── P04_2406067_LAB_usecase_v01.png
│       │   └── P04_2406067_LAB_deskripsi_v01.md
│       └── SIA/
│           ├── P04_2406067_SIA_usecase_v01.drawio
│           ├── P04_2406067_SIA_usecase_v01.png
│           └── P04_2406067_SIA_deskripsi_v01.md
│
├── 04_model_analisis/
│   ├── P03/
│   │   ├── LAB/P03_2406067_LAB_model_analisis_v01.md
│   │   └── SIA/P03_2406067_SIA_model_analisis_v01.md
│   ├── P04/
│   │   ├── LAB/P04_2406067_LAB_model_analisis_V01.md
│   │   └── SIA/P04_2406067_SIA_model_analisis_V01.md
│   ├── P05/
│   │   ├── LAB/
│   │   │   ├── P05_2406067_LAB_skeneario_v01.drawio
│   │   │   ├── P05_2406067_LAB_skeneario_v01.xml
│   │   │   └── P05_2406067_LAB_model_analisis_V01.md
│   │   └── SIA/
│   │       ├── P05_2406067_SIA_skenario_v01.drawio
│   │       ├── P05_2406067_SIA_skenario_v01.drawio.xml
│   │       └── P05_2406067_SIA_model_analisis_V01.md
│   ├── P06/
│   │   ├── LAB/
│   │   │   ├── P06_2406067_activity_peminjaman_v01.png
│   │   │   ├── P06_2406067_LAB_activity_pengembalian_v01.drawio
│   │   │   ├── P06_2406067_LAB_activity_pengembalian_v01.png
│   │   │   ├── P06_2406067_LAB_activity_keputusan_v01.drawio
│   │   │   ├── P06_2406067_LAB_activity_keputusan_v01.png
│   │   │   ├── P06_2406067_LAB_activity_kelola_peminjaman_v01.drawio
│   │   │   ├── P06_2406067_LAB_activity_kelola_data_v01drawio
│   │   │   ├── P06_2406067_LAB_activity_kelola_data_v01.png
│   │   │   ├── P06_2406067_LAB_activity_laporan_v01.drawio
│   │   │   ├── P06_2406067_LAB_activity_laporan_v01.png
│   │   │   ├── P06_2406067_LAB_activity_lihat_ketersediaan_v01.drawio
│   │   │   ├── P06_2406067_LAB_activity_lihat_ketersediaan_v01.png
│   │   │   ├── P06_2406067_LAB_activit_cetak_bukti_v01.drawio
│   │   │   └── P06_2406067_LAB_activit_cetak_bukti_v01.png
│   │   └── SIA/
│   │       ├── P06_2406067_SIA_activity_input_nilai_v01.drawio
│   │       ├── P06_2406067_SIA_activity_input_nilai_v01.png
│   │       ├── P06_2406067_SIA_activity_pengesahan_nilai_v01.drawio
│   │       ├── P06_2406067_SIA_activity_pengesahan_nilai_v01.png
│   │       ├── P06_2406067_SIA_activity_lihat_khs_v01.drawio
│   │       ├── P06_2406067_SIA_activity_lihat_khs_v01.png
│   │       ├── P06_2406067_SIA_activity_cetak_transkrip_v01.drawio
│   │       ├── P06_2406067_SIA_activity_cetak_transkrip_v01.png
│   │       ├── P06_2406067_SIA_activity_pengajuan_krs_v01.drawio
│   │       ├── P06_2406067_SIA_activity_pengajuan_krs_v01.png
│   │       ├── P06_2406067_SIA_activity_persetujuan_krs_v01.drawio
│   │       ├── P06_2406067_SIA_activity_persetujuan_krs_v01.png
│   │       ├── P06_2406067_SIA_activity_kelola_jadwal_v01.drawio
│   │       └── P06_2406067_SIA_activity_kelola_jadwal_v01.png
│   └── P07/
│       ├── LAB/
│       │   ├── P07_2406067_LAB_sequence_peminjaman_v01.drawio
│       │   ├── P07_2406067_LAB_sequence_peminjaman_v01.drawio.png
│       │   ├── P07_2406067_LAB_sequence_pengembalian_v01.drawio
│       │   ├── P07_2406067_LAB_sequence_pengembalian_v01.drawio.png
│       │   ├── P07_2406067_LAB_sequence_keputusan_v01.drawio
│       │   └── P07_2406067_LAB_sequence_keputusan_v01.drawio.png
│       └── SIA/
│           ├── P07_2406067_SIA_sequence_v01.drawio
│           └── P07_2406067_SIA_sequence_v01.drawio.png
│
├── 05_model_desain/                  (belum diisi)
│
└── 06_laporan/
    ├── P01_2406067_laporan_singkat_v01.md
    ├── P02_2406067_jobsheet_review_v01.md
    ├── P03_2406067_jobsheet_review_v01.md
    ├── P04_2406067_jobsheet_review_v01.md
    ├── P05_2406067_jobsheet_review_v01.md
    └── P06_2406067_jobsheet_review_v01.md
Penjelasan Tiap Folder
00_administrasi/
Logbook praktikum per pertemuan. Dari P07, logbook juga memuat hasil pemeriksaan checklist dan logbook perbaikan (perbedaan diagram sendiri dengan berkas pembanding).
01_skenario/
Bahan teks yang menjadi sumber diagram.
Berkas	Isi
S-ORI-01_orientasi_kasus_v01.md	Orientasi dua studi kasus
P02 – P05_*_skenario_v01.md	Skenario per pertemuan untuk LAB dan SIA
P04_*_kebutuhan_v01.md	Daftar kebutuhan LAB dan SIA
P05_2406067_LAB_telaah_skenario_v01.docx	Telaah skenario LAB
P05_2406067_SIA_skenario_v01.docx	Skenario SIA-UC08 dan SIA-UC09 (tugas P05), sumber urutan pesan sequence SIA
02_template/
template_metadata_artefak_v01.md adalah templat. Berkas P02 sampai P06 adalah metadata artefak tiap pertemuan.
03_latihan_tools/
Latihan penguasaan draw.io dan use case.
Pertemuan	Isi
P01	Latihan activity awal
P02	Notasi use case (LAB dan SIA), termasuk perbaikan notasi SIA
P03	Use case diagram dan deskripsi LAB dan SIA
P04	Use case diagram kumulatif dan deskripsi LAB dan SIA
04_model_analisis/
Model analisis per pertemuan, dipisah per kasus (LAB dan SIA).
Pertemuan	Artefak
P03	Dokumen model analisis awal
P04	Dokumen model analisis, mengacu use case kumulatif
P05	Tabel skenario use case (draw.io dan XML) dan dokumen model analisis
P06	Activity diagram: 7 untuk LAB dan 7 untuk SIA (.drawio dan .png)
P07	Sequence diagram: 3 untuk LAB dan 1 untuk SIA (.drawio dan .png)
Activity diagram P06:
LAB	SIA
peminjaman, pengembalian, keputusan, kelola peminjaman, kelola data, laporan, lihat ketersediaan, cetak bukti	input nilai, pengesahan nilai, lihat KHS, cetak transkrip, pengajuan KRS, persetujuan KRS, kelola jadwal
05_model_desain/
Disiapkan untuk model desain. Belum berisi berkas.
06_laporan/
Laporan singkat P01 dan review jobsheet P02 sampai P06.
Pertemuan 7: Sequence Diagram
Tujuan: menurunkan interaksi objek dari tabel skenario (sumber urutan pesan) dan kandidat class (sumber objek), dengan notasi OMG UML 2.5.1: lifeline, activation bar, pesan sinkron, pesan balasan, pesan ke diri sendiri, serta fragmen ref, alt, dan opt.
Deliverable
No	Use case	Berkas	Lokasi
1	LAB-UC03 Ajukan Peminjaman	P07_2406067_LAB_sequence_peminjaman_v01.drawio + .png	P07/LAB/
2	LAB-UC11 Catat Pengembalian Peralatan	P07_2406067_LAB_sequence_pengembalian_v01.drawio + .png	P07/LAB/
3	LAB-UC06 Proses Keputusan Peminjaman	P07_2406067_LAB_sequence_keputusan_v01.drawio + .png	P07/LAB/
4	SIA-UC08 dan SIA-UC09	P07_2406067_SIA_sequence_v01.drawio + .png	P07/SIA/
5	Logbook perbaikan (Langkah 7)	P07_2406067_logbook_v01.md	00_administrasi/
Peserta dan method
Diagram	Peserta	Method domain
Peminjaman	Peminjam, :Sistem Peminjaman, :Peminjaman, :Peralatan	periksaKetersediaan(), ajukan()
Pengembalian	Petugas Laboratorium, :Sistem Peminjaman, :Pengembalian, :Peminjaman, :Peralatan	periksaKondisi(), catatPengembalian()
Keputusan	Petugas Laboratorium, :Sistem Peminjaman, :Peminjaman	prosesKeputusan()
SIA	Dosen, :Sistem Hasil Studi, :Nilai Mata Kuliah, Admin Akademik, Mahasiswa	inputNilai(), publikasikan()
Fragmen pada diagram
Diagram	Fragmen
Peminjaman	ref Periksa Ketersediaan (LAB-UC04); alt peralatan tersedia atau tidak; alt isian lengkap atau tidak; opt extend LAB-UC05 [mahasiswa memilih cetak] dengan extension point Bukti pengajuan tersedia
Pengembalian	ref Periksa Kondisi Peralatan (LAB-UC12); alt status bukan Dipinjam; alt kondisi Rusak Ringan atau Rusak Berat
Keputusan	alt pengajuan tidak ditemukan atau status berubah; alt [petugas menyetujui] atau [petugas menolak]
SIA	alt nilai di luar rentang yang sah; alt semester belum dipublikasikan
Alur diagram SIA
Tahap	Pesan	Keterangan
Input Nilai	1–9	Buka fungsi, daftar mata kuliah yang diampu, pilih mata kuliah dan mahasiswa, formulir, isi nilai, periksa rentang, inputNilai() status Belum Terpublikasi, konfirmasi
Pengesahan dan publikasi	10–12	Admin Akademik mengesahkan, publikasikan(), pemberitahuan hasil studi ke Mahasiswa
Lihat KHS	13–19	Buka fungsi, daftar semester terpublikasi, pilih semester, ambil nilai, tampilkan KHS atau pesan belum dipublikasikan
Catatan: KHS tidak digambar sebagai lifeline, melainkan sebagai pesan hasil kepada Mahasiswa.

Checklist sebelum unggah ke LMS
[ ] Satu diagram untuk satu use case, judul memuat ID dan nama use case
[ ] Urutan pesan sama dengan urutan langkah pada tabel skenario sumber
[ ] Nama lifeline objek sama persis dengan kandidat class, termasuk titik dua
[ ] Aktor sama persis dengan baris Aktor tabel skenario
[ ] Method pada label pesan ada pada class tujuan
[ ] Include digambar sebagai ref
[ ] alt punya dua operand dengan guard, opt memuat condition dan extension point
[ ] Pesan balasan putus-putus dengan panah terbuka
[ ] Activation bar menempel pada lifeline yang benar
[ ] Label pesan menyebut data atau status secara eksplisit
[ ] Bukti pengajuan, KHS, dan laporan tidak menjadi lifeline
[ ] Berkas bernama resmi, disimpan di folder yang benar, disertai PNG dan logbook
Konvensi Penamaan
Plaintext
P<pertemuan>_<NIM>_<kasus>_<artefak>_v<versi>.<ekstensi>
Bagian	Arti	Contoh
P<pertemuan>	Nomor pertemuan	P07
<NIM>	NIM mahasiswa	2406067
<kasus>	LAB atau SIA	SIA
<artefak>	Jenis artefak	sequence, activity, usecase
v<versi>	Versi berkas	v01
ekstensi	.drawio sumber, .png hasil ekspor, .md dokumen	.drawio
Aturan: berkas pertemuan sebelumnya tidak ditimpa atau diubah isinya; revisi memakai versi baru.

Alur Kerja
Siapkan bahan acuan (tabel skenario, kandidat class, diagram use case) tanpa mengubah isinya.
Gambar diagram di draw.io dan simpan .drawio dengan nama resmi di folder pertemuan.
Ekspor PNG (File → Export as → PNG).
Periksa dengan checklist pertemuan dan perbaiki setiap penyimpangan.
Catat hasil pemeriksaan dan perbaikan di logbook 00_administrasi/.
Unggah ke LMS e-learning ITG.
Tools
Tool	Kegunaan
draw.io (diagrams.net)	Use case, activity, dan sequence diagram (palet UML)
Markdown	Skenario, deskripsi, logbook, dan laporan
Microsoft Word	Dokumen skenario dan telaah (.docx)
Git	Pengelolaan versi repositori
Catatan dan Tindak Lanjut
[ ] Hapus -2 pada P07_2406067_SIA_sequence_v01-2.drawio agar sesuai nama resmi
[ ] Buat 00_administrasi/P07_2406067_logbook_v01.md
[ ] Buat metadata artefak P07 di 02_template/ dan review jobsheet P07 di 06_laporan/ bila diminta
[ ] Perbaiki salah ketik nama berkas lama bila belum dikumpulkan: skeneario, activit_cetak_bukti, kelola_data_v01drawio, usecase_v01..drawio, dan P06_2406067_activity_peminjaman_v01.png (tanpa LAB)
[ ] Hapus berkas cadangan draw.io (.$*.bkp) atau abaikan lewat .gitignore
[ ] Isi 05_model_desain/ bila ada pertemuan desain berikutnya
Referensi
Object Management Group. (2017). OMG Unified Modeling Language, Version 2.5.1.
Fowler, M. UML Distilled: A Brief Guide to the Standard Object Modeling Language. Addison-Wesley.
Institut Teknologi Garut. (2026). RPS IFRWP5149 Praktikum Analisis dan Desain Berorientasi Objek.
Jobsheet Praktikum Pertemuan 1 sampai 7 IFRWP5149.
