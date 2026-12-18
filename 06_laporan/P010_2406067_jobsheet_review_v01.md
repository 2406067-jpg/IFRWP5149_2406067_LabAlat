
A. Tujuan Pembelajaran

Setelah mengikuti praktikum, mahasiswa mampu:

Menentukan node dan execution environment Sistem Informasi Akademik (SIA) dari peran pemakai dan penyedia interface pada component diagram Pertemuan 9, tanpa mengarang infrastruktur yang tidak ditetapkan dokumen (Indikator 10.1).
Menentukan artifact yang memanifestasikan setiap komponen Pertemuan 9, dengan manifestation satu berbanding satu dan nama artifact tanpa ekstensi berkas karangan (Indikator 10.1).
Menempatkan setiap artifact pada node dengan deployment relation beralasan tertulis (Indikator 10.1).
Menggambar communication path antar node mengikuti arah dependensi komponen Pertemuan 9, dengan label generik tanpa nama protokol karangan (Indikator 10.2).
Memeriksa hasil akhir dengan checklist penilaian, terutama ketiadaan artifact KHS dan Kalender Akademik serta penanda keputusan desain (Indikator 10.1 dan 10.2).

Tujuan di atas terukur melalui produk yang dihasilkan mahasiswa, yaitu satu deployment diagram Sistem Informasi Akademik yang disertai alasan tertulis untuk setiap penempatan artifact.

B. Dasar Teori

Deployment diagram adalah diagram struktur UML yang menunjukkan lingkungan implementasi sistem. Diagram ini menjawab pertanyaan komponen dijalankan di mana, dalam bentuk artifact apa, dan node mana yang harus dapat bertukar pesan dengan node mana. Deployment diagram berbeda dari component diagram Pertemuan 9: component diagram menunjukkan bagian perangkat lunak beserta interface antar bagian, sedangkan deployment diagram menempatkan komponen yang sama pada lingkungan implementasi. Komponen tidak didefinisikan ulang pada pertemuan ini. Notasi yang dipakai mengikuti OMG UML 2.5.1.

1. Node
   Node adalah sumber daya komputasi tempat artifact dijalankan, digambar sebagai kubus. Pada praktikum ini terdapat dua jenis node, yaitu device dan node server biasa. Nama node ditulis generik dan merupakan keputusan desain, bukan nama server yang ditetapkan dokumen.
2. Device
   Device adalah node berupa perangkat fisik yang berinteraksi langsung dengan pemakai, ditandai stereotype <<device></device>>. Pada SIA, perangkat yang dipakai pemakai untuk mengakses sistem digambar sebagai Perangkat Pengguna.
3. Execution Environment
   Execution environment adalah lingkungan perangkat lunak di dalam node yang menjalankan artifact, ditandai stereotype <<executionEnvironment></executionenvironment>> dan digambar sebagai kotak putus-putus. Namanya ditulis generik tanpa nama produk karangan, misalnya Lingkungan Eksekusi Aplikasi.
4. Artifact
   Artifact adalah berkas hasil implementasi yang ditempatkan pada node, digambar sebagai simbol catatan dengan stereotype <<artifact></artifact>>. Nama artifact ditulis tanpa ekstensi berkas karangan.
5. Manifestation
   Manifestation adalah hubungan yang menunjukkan bahwa suatu artifact mewujudkan sebuah komponen. Digambar sebagai panah putus-putus berlabel <<manifest></manifest>> dari artifact ke komponen. Pada praktikum ini manifestation bersifat satu berbanding satu, sehingga ketertelusuran ke component diagram Pertemuan 9 terbaca tanpa menafsir ulang pengelompokan komponen.
6. Deployment Relation
   Deployment relation adalah hubungan penempatan artifact pada node penampungnya, digambar sebagai panah putus-putus berlabel <<deploy></deploy>> dari artifact ke batas node. Penempatan dinyatakan eksplisit, bukan hanya tersirat dari containment.
7. Communication Path
   Communication path adalah garis penghubung antar node yang menunjukkan bahwa kedua node harus dapat bertukar pesan. Arahnya mengikuti dependensi komponen Pertemuan 9. Karena protokol tidak ditetapkan dokumen, label yang dipakai bersifat generik.

C. Hasil Praktikum

Pada praktikum Pertemuan 10 dilakukan pembuatan Deployment Diagram untuk Sistem Informasi Akademik (SIA). Praktikum ini merupakan lanjutan dari Pertemuan 9 (component diagram). Tidak ada komponen, interface, atau fungsi baru pada pertemuan ini; yang ditambahkan adalah node, artifact, dan penempatannya. Diagram dibangun dari component diagram SIA Pertemuan 9 tanpa mengubah isinya.

1. Sumber Komponen dari Pertemuan 9

Komponen yang ditempatkan pada deployment diagram berasal dari component diagram SIA Pertemuan 9, yaitu komponen antarmuka dari :Sistem Hasil Studi dan komponen pengelola class Mahasiswa serta Nilai Mata Kuliah.

No.	Komponen Pertemuan 9	Peran
1	Antarmuka Hasil Studi	Pemakai interface, titik masuk pemakai ke sistem.
2	Pengelola Hasil Studi	Penyedia interface, mengelola data Mahasiswa dan Nilai Mata Kuliah.

2. Penentuan Node

Node diturunkan dari peran pemakai dan penyedia interface pada component diagram. Komponen antarmuka adalah titik masuk pemakai, sedangkan komponen pengelola adalah penyedia layanan.

No.	Node	Jenis	Alasan
1	Perangkat Pengguna	<<device></device>>	Komponen antarmuka adalah titik masuk pemakai, sehingga ditempatkan pada perangkat yang dipakai pemakai.
2	Server Aplikasi	Node	Komponen pengelola menyediakan layanan bagi komponen antarmuka, sehingga dijalankan pada node penyedia layanan.

Nama node adalah keputusan desain karena dokumen tidak menetapkan nama server. Node basis data tidak digambar karena dokumen tidak menetapkan penyimpanan persisten dan node ini tidak wajib.

3. Penentuan Execution Environment

Di dalam Server Aplikasi digambar satu execution environment berstereotype <<executionEnvironment></executionenvironment>> bernama Lingkungan Eksekusi Aplikasi. Artifact layanan dijalankan oleh lingkungan perangkat lunak di dalam server aplikasi. Nama lingkungan ditulis generik tanpa nama produk karangan.

4. Penentuan Artifact dan Manifestation

Setiap komponen Pertemuan 9 diwujudkan oleh tepat satu artifact (manifestation satu berbanding satu).

No.	Artifact	Komponen yang diwujudkan	Relasi
1	Antarmuka Hasil Studi	Antarmuka Hasil Studi	<<manifest></manifest>>
2	Layanan Hasil Studi	Pengelola Hasil Studi	<<manifest></manifest>>

Nama artifact ditulis tanpa ekstensi berkas karangan dan merupakan keputusan desain.

5. Penempatan Artifact pada Node (Deployment Relation)

No.	Artifact	Node penampung	Relasi	Alasan
1	Antarmuka Hasil Studi	Perangkat Pengguna	<<deploy></deploy>>	Komponen antarmuka adalah titik masuk pemakai, sehingga artifact-nya ditempatkan pada perangkat pemakai.
2	Layanan Hasil Studi	Server Aplikasi (Lingkungan Eksekusi Aplikasi)	<<deploy></deploy>>	Pengelola Hasil Studi menyediakan layanan bagi komponen antarmuka, sehingga artifact-nya dijalankan pada node penyedia layanan, bukan pada perangkat pemakai.

6. Communication Path

Komponen Antarmuka Hasil Studi bergantung pada layanan yang disediakan Pengelola Hasil Studi. Oleh karena itu, Perangkat Pengguna harus dapat bertukar pesan dengan Server Aplikasi, sehingga keduanya dihubungkan oleh satu communication path. Protokol tidak ditetapkan dokumen sehingga label yang dipakai generik, yaitu communication path.

7. Unsur yang Tidak Digambar

No.	Unsur	Alasan tidak digambar
1	KHS	KHS adalah dokumen keluaran hasil baca atas data Mahasiswa dan Nilai Mata Kuliah, bukan artifact.
2	Kalender Akademik	Tetap keputusan terbuka seperti pada pertemuan sebelumnya, tidak digambar sebagai artifact maupun node.
3	Node dan artifact basis data	Dokumen tidak menetapkan penyimpanan persisten dan node ini tidak wajib digambar.

8. Hasil Diagram

[Sisipkan gambar deployment diagram SIA di sini]

Gambar 10.1 Deployment Diagram Sistem Informasi Akademik

Diagram terdiri dari dua node berjajar dari kiri ke kanan (Perangkat Pengguna dan Server Aplikasi), satu execution environment pada Server Aplikasi, dua artifact beserta manifestation satu berbanding satu ke komponen Pertemuan 9, dua deployment relation, dan satu communication path antar node. Terdapat catatan pada diagram bahwa nama node, execution environment, dan artifact merupakan keputusan desain.

9. Penamaan Berkas dan Folder

Berkas disimpan pada folder 04_model_analisis/P10/SIA dengan nama resmi P10_<NIM></nim>_SIA_deployment_v01.drawio beserta ekspor PNG dengan nama yang sama. Berkas pertemuan sebelumnya tidak diubah dan tidak ditimpa.

10. Pemeriksaan dengan Checklist

No.	Butir checklist	Hasil
1	Setiap artifact tertelusur ke komponen Pertemuan 9 dengan manifestation berlabel <<manifest></manifest>>.	Terpenuhi
2	Setiap artifact ditempatkan pada node dengan deployment relation berlabel <<deploy></deploy>> dan alasan tertulis.	Terpenuhi
3	Node, device, dan execution environment digambar dengan notasi benar dan ditandai sebagai keputusan desain.	Terpenuhi
4	Nama artifact tanpa ekstensi berkas karangan dan tanpa nama produk yang tidak ditetapkan dokumen.	Terpenuhi
5	Communication path menghubungkan node pemakai ke node penyedia sesuai arah dependensi komponen, dengan label generik.	Terpenuhi
6	Lingkungan implementasi konsisten dengan komponen Pertemuan 9 milik sendiri.	Terpenuhi
7	KHS tidak digambar sebagai artifact dan Kalender Akademik tidak digambar sebagai artifact atau node.	Terpenuhi
8	Nama berkas dan folder sesuai pola P10, disertai ekspor PNG.	Terpenuhi

11. Kesimpulan

Hasil akhir praktikum berupa satu Deployment Diagram Sistem Informasi Akademik yang menempatkan komponen Pertemuan 9 pada lingkungan implementasi. Diagram menggunakan dua node, satu execution environment, dua artifact dengan manifestation satu berbanding satu, dua deployment relation, dan satu communication path. Melalui praktikum ini, hubungan antara komponen perangkat lunak dan lingkungan tempat komponen tersebut dijalankan menjadi lebih jelas, dan setiap penempatan artifact memiliki alasan tertulis yang dapat diperiksa. KHS tidak digambar sebagai artifact dan Kalender Akademik tetap menjadi keputusan terbuka.
