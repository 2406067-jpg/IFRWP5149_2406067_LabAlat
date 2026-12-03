PERTEMUAN 7 — PRAKTIKUM ANALISIS DAN DESAIN BERORIENTASI OBJEK
Sequence Diagram: Interaksi Objek Berdasarkan Skenario dan Kandidat Class
Ringkasan Tujuan Pembelajaran, Prinsip Dasar, dan Inti Ketentuan Praktikum
A. Tujuan Pembelajaran
Setelah mengikuti praktikum, mahasiswa mampu:
Menentukan aktor, objek, dan lifeline sequence diagram dari baris Aktor pada tabel skenario serta dari kandidat class Pertemuan 7, dengan nama objek ditulis persis sama dengan nama class (misalnya :Peralatan, :Peminjaman, dan :Pengembalian; Indikator 6.1).
Menyusun pesan secara berurutan dari atas ke bawah mengikuti urutan langkah pada tabel skenario, dengan satu langkah Kegiatan menjadi pesan dari pengirimnya dan satu langkah Respon sistem menjadi pesan ke objek yang bertanggung jawab atau pesan balasan (Indikator 6.2).
Menggambarkan relasi include sebagai fragmen ref yang merujuk sequence use case yang disertakan, relasi alternative sebagai fragmen alt dengan dua operand berguard, dan relasi extend sebagai fragmen opt yang memuat condition dan extension point (Indikator 6.2).
Menggambarkan activation bar yang menempel pada lifeline dan pesan balasan berpanah terbuka dengan garis putus-putus pada titik pengembalian hasil yang tepat (Indikator 6.1).
Memeriksa konsistensi setiap pesan dengan kandidat class, yaitu method yang dipanggil pada label pesan benar-benar ada pada kompartemen method class tujuannya, misalnya periksaKetersediaan() dan periksaKondisi() pada Peralatan, ajukan() dan prosesKeputusan() pada Peminjaman, serta catatPengembalian() pada Pengembalian (Indikator 6.3).
Menggambar sequence diagram LAB-UC06 secara mandiri, membandingkannya dengan berkas pembanding, dan mencatat perbedaan serta perbaikannya pada logbook (Indikator 6.2 dan 6.3).
Pengukuran Capaian: Tercapai melalui tiga sequence diagram studi kasus laboratorium dan satu sequence diagram tugas akademik beserta logbook perbaikan tugas mandiri, yang diperiksa menggunakan checklist Bagian C.4 dan dinilai melalui rubrik praktik RPS saat review interaksi objek.
B. Teori atau Prinsip Dasar Praktikum

1. Pengertian Sequence Diagram
   Sequence diagram adalah diagram interaksi yang menunjukkan urutan pesan antar objek untuk satu use case. Waktu berjalan dari atas ke bawah sehingga pesan yang berada lebih atas terjadi lebih dulu, serta menjelaskan siapa memanggil siapa, dengan pesan apa, dan dalam urutan apa hingga use case selesai.
   IFRWP5149 — Praktikum Analisis dan Desain Berorientasi Objek (Pertemuan 7)
   Page 1 of 2
   Satu diagram dibuat untuk satu use case (bukan seluruh sistem) karena urutan pesannya berbeda. Peserta diagram terbagi atas aktor yang berinteraksi dari luar sistem dan objek di dalam sistem yang menerima panggilan serta mengembalikan hasil. Diagram ini menjabarkan pertukaran pesan pada kolaborasi Pertemuan 4 dan 5, yaitu LAB-CO01 (LAB-UC03) dan LAB-CO02 (LAB-UC11) pada kasus laboratorium, serta SIA-CO01 (SIA-UC08) dan SIA-CO02 (SIA-UC09) pada kasus akademik.
2. Unsur Notasi Sequence Diagram
   Notasi mengacu pada Modul 6 RPS (lifeline, activation, message, dan return message) serta fragmen interaksi menurut OMG UML 2.5.1.
   Unsur Notasi	Inti Makna dan Aturan
   Lifeline & Nama Objek	Garis waktu peserta; nama objek ditulis persis sama dengan class diawali titik dua (misalnya :Peminjaman), sedangkan aktor tidak memakai titik dua.
   Objek Antarmuka	Menyalurkan interaksi aktor ke objek domain; bukan kandidat class domain dan tidak memuat method domain.
   Activation Bar	Menandai peserta aktif mengerjakan panggilan dari pesan masuk hingga balasan dikirim.
   Pesan Sinkron & Balasan	Pesan sinkron memanggil penerima sebelum pengirim lanjut; pesan balasan (putus-putus, panah terbuka) muncul saat hasil tersedia.
   Pesan ke Diri Sendiri	Proses internal satu objek tanpa melibatkan objek lain (misalnya memeriksa kelengkapan isian).
   Fragmen ref, alt, opt	ref merujuk use case include; alt memuat dua cabang saling meniadakan berguard; opt memuat extend dengan condition dan extension point.
   Inti Ketentuan Praktikum
   Sumber tunggal & konsistensi: Urutan pesan diturunkan dari tabel skenario, sedangkan objek dan method wajib konsisten dengan kandidat class serta aturan notasi.
   Bukan lifeline: Dokumen keluaran atau hasil baca (seperti bukti pengajuan, KHS, atau laporan) tampil sebagai pesan hasil kepada aktor, bukan lifeline.
