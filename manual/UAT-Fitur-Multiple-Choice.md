# UAT Fitur Multiple Choice

## Informasi Dokumen

Nama fitur: Penambahan tipe soal Multiple Choice
Aplikasi: ZYA CBT berbasis CodeIgniter 3
Tujuan dokumen: Saya menggunakan dokumen ini sebagai panduan penggunaan dan validasi UAT untuk memastikan fitur Multiple Choice berjalan sesuai kebutuhan produksi.

## Ringkasan Fitur

Saya menambahkan tipe soal baru bernama `Multiple Choice`. Tipe soal ini berbeda dari `Pilihan Ganda` biasa karena peserta dapat memilih lebih dari satu jawaban menggunakan checkbox.

Pada tipe soal ini, satu soal dapat memiliki:

- 1 jawaban benar dari 4 pilihan
- 2 jawaban benar dari 4 pilihan
- 3 jawaban benar dari 4 pilihan
- jumlah pilihan lain sesuai konfigurasi tes

Fitur ini tidak membutuhkan perubahan struktur database. Sistem memanfaatkan struktur yang sudah ada:

- `cbt_soal.soal_tipe` untuk menyimpan tipe soal
- `cbt_jawaban.jawaban_benar` untuk menyimpan status benar atau salah pada setiap opsi
- `cbt_tes_soal_jawaban.soaljawaban_selected` untuk menyimpan opsi yang dipilih peserta
- `cbt_tes_soal.tessoal_nilai` untuk menyimpan nilai akhir per soal

Nilai tipe soal baru yang digunakan adalah:

```text
1 = Pilihan Ganda
2 = Essay
3 = Jawaban Singkat
4 = Multiple Choice
```

## Batasan dan Prasyarat Data

Sebelum saya menggunakan tipe soal Multiple Choice, saya harus memastikan data jawaban dibuat dengan benar.

Ketentuan data:

- Satu soal Multiple Choice harus memiliki minimal satu jawaban benar.
- Jawaban benar dapat lebih dari satu.
- Pada halaman konfigurasi tes, nilai `Jml Jawaban` sebaiknya minimal sama dengan jumlah seluruh jawaban benar pada soal.
- Jika `Jml Jawaban` lebih kecil dari jumlah jawaban benar, maka paket jawaban yang tampil kepada peserta dapat tidak memuat semua kunci benar. Kondisi ini harus dihindari pada data produksi.
- Untuk hasil yang paling konsisten, setiap soal Multiple Choice sebaiknya memiliki 4 pilihan jawaban dan 1 sampai 3 kunci benar.

## Tata Cara Penggunaan Admin

### 1. Membuat Soal Multiple Choice

Saya masuk ke halaman admin, kemudian membuka menu pengelolaan soal.

Langkah yang saya lakukan:

1. Pilih topik soal.
2. Isi konten soal.
3. Pada pilihan `Tipe Soal`, pilih `Multiple Choice`.
4. Pilih tingkat kesulitan.
5. Simpan soal.
6. Masuk ke menu tambah jawaban pada soal tersebut.
7. Tambahkan semua opsi jawaban.
8. Untuk setiap opsi, pilih status:
   - `Benar` untuk jawaban yang menjadi kunci
   - `Salah` untuk jawaban pengecoh
9. Simpan setiap jawaban.

Expected result:

- Soal tersimpan dengan tipe `Multiple Choice`.
- Soal tetap memiliki daftar jawaban seperti pilihan ganda.
- Lebih dari satu jawaban dapat diberi status `Benar`.

### 2. Mengatur Tes Agar Memakai Multiple Choice

Saya masuk ke halaman tambah atau konfigurasi tes.

Langkah yang saya lakukan:

1. Isi data utama tes seperti nama, deskripsi, waktu, poin benar, poin salah, dan poin kosong.
2. Pada bagian tambah soal, pilih modul dan topik.
3. Pada pilihan `Tipe Soal`, pilih `Multiple Choice`.
4. Isi `Jml Soal`.
5. Isi `Jml Jawaban`.
6. Aktifkan atau nonaktifkan acak soal sesuai kebutuhan.
7. Aktifkan atau nonaktifkan acak jawaban sesuai kebutuhan.
8. Klik `Tambah Soal`.
9. Simpan konfigurasi tes.

Expected result:

- Konfigurasi tes tersimpan.
- Daftar soal tes menampilkan tipe `Multiple Choice`.
- Nilai maksimal tes tetap dihitung berdasarkan jumlah soal dikali poin benar.

## Tata Cara Penggunaan Import Spreadsheet

Saya dapat melakukan import soal Multiple Choice melalui file spreadsheet.

Kode yang digunakan pada kolom jenis:

```text
Q  = Pertanyaan pilihan ganda biasa
QM = Pertanyaan Multiple Choice
MC = Pertanyaan Multiple Choice
A  = Jawaban
```

Aturan pengisian:

- Baris pertanyaan Multiple Choice menggunakan kode `QM` atau `MC`.
- Baris jawaban tetap menggunakan kode `A`.
- Kolom status jawaban diisi:
  - `1`, `BENAR`, atau `TRUE` untuk jawaban benar
  - `0`, kosong, atau nilai selain itu untuk jawaban salah
- Kolom tingkat kesulitan wajib diisi pada baris pertanyaan.

Contoh format:

| Jenis | Isi | Benar/Salah | Kesulitan |
| --- | --- | --- | --- |
| QM | Pilih semua bilangan prima berikut |  | 1 |
| A | 2 | 1 |  |
| A | 3 | 1 |  |
| A | 4 | 0 |  |
| A | 5 | 1 |  |

Expected result:

- Baris `QM` atau `MC` tersimpan sebagai soal bertipe `Multiple Choice`.
- Semua baris `A` setelahnya tersimpan sebagai opsi jawaban soal tersebut.
- Opsi dengan nilai `1`, `BENAR`, atau `TRUE` tersimpan sebagai jawaban benar.

## Perilaku di Halaman Peserta

Saat peserta membuka soal bertipe Multiple Choice, sistem menampilkan pilihan jawaban dalam bentuk checkbox.

Perilaku yang saya validasi:

- Peserta dapat mencentang lebih dari satu pilihan.
- Setiap perubahan checkbox otomatis menyimpan jawaban.
- Jika peserta memilih minimal satu jawaban, tombol nomor soal berubah menjadi biru.
- Jika peserta menghapus semua centang, soal kembali dianggap belum dijawab dan tombol nomor soal kembali default.
- Jika peserta membuka kembali soal tersebut, pilihan yang sebelumnya dicentang tetap tampil dalam kondisi tercentang.

## Rumus Perhitungan Skor

Untuk tipe soal Multiple Choice, sistem menggunakan partial scoring dengan penalti jawaban salah. Tujuannya agar peserta tidak mendapat keuntungan dengan mencentang semua jawaban.

Variabel yang digunakan:

```text
total_benar     = jumlah opsi yang merupakan kunci benar
total_salah     = jumlah opsi yang bukan kunci benar
benar_dipilih   = jumlah kunci benar yang dipilih peserta
salah_dipilih   = jumlah opsi salah yang dipilih peserta
score_right     = poin jawaban benar pada konfigurasi tes
score_wrong     = poin jawaban salah pada konfigurasi tes
score_unanswered = poin jawaban kosong pada konfigurasi tes
```

Rumus utama:

```text
rasio_benar = benar_dipilih / total_benar
rasio_salah = salah_dipilih / total_salah
raw_score   = rasio_benar - rasio_salah
```

Jika `total_salah` bernilai 0, maka `rasio_salah` dianggap 0.

Aturan nilai akhir:

```text
Jika tidak ada jawaban yang dipilih:
nilai = score_unanswered

Jika semua kunci benar dipilih dan tidak ada opsi salah dipilih:
nilai = score_right

Jika raw_score <= 0:
nilai = score_wrong

Jika raw_score > 0:
nilai = score_wrong + ((score_right - score_wrong) * raw_score)
nilai dibulatkan 2 angka desimal
```

Contoh konfigurasi:

```text
score_right = 1.00
score_wrong = 0.00
score_unanswered = 0.00
```

Contoh soal:

```text
A = benar
B = salah
C = benar
D = salah
```

Hasil perhitungan:

| Pilihan Peserta | benar_dipilih | salah_dipilih | raw_score | Nilai |
| --- | ---: | ---: | ---: | ---: |
| A, C | 2 | 0 | 1.00 | 1.00 |
| A | 1 | 0 | 0.50 | 0.50 |
| C | 1 | 0 | 0.50 | 0.50 |
| A, B | 1 | 1 | 0.00 | 0.00 |
| A, B, C | 2 | 1 | 0.50 | 0.50 |
| A, B, C, D | 2 | 2 | 0.00 | 0.00 |
| B, D | 0 | 2 | -1.00 | 0.00 |
| Kosong | 0 | 0 | - | 0.00 |

Jika konfigurasi tes menggunakan `score_wrong` negatif, maka nilai minimum untuk jawaban yang raw score-nya kurang dari atau sama dengan 0 mengikuti nilai `score_wrong`.

## Proses Hitung yang Terimplementasi

Ketika peserta memilih jawaban pada soal Multiple Choice, sistem menjalankan proses berikut:

1. Sistem menerima daftar jawaban dari checkbox `soal-jawaban[]`.
2. Sistem mengubah daftar jawaban menjadi array ID jawaban yang unik.
3. Sistem mereset semua opsi pada soal tersebut menjadi tidak dipilih.
4. Sistem menandai opsi yang dipilih peserta menjadi `soaljawaban_selected = 1`.
5. Jika tidak ada opsi yang dipilih:
   - nilai soal menjadi `tes_score_unanswered`
   - `tessoal_change_time` diset `NULL`
   - soal dianggap belum dijawab
6. Jika ada opsi yang dipilih:
   - sistem menghitung jumlah jawaban benar yang dipilih
   - sistem menghitung jumlah jawaban salah yang dipilih
   - sistem menghitung nilai dengan rumus partial scoring
   - sistem menyimpan hasil ke `cbt_tes_soal.tessoal_nilai`
   - soal dianggap sudah dijawab

## Skenario UAT

### UAT-001 - Membuat Soal Multiple Choice

Tujuan: Saya memastikan admin dapat membuat soal bertipe Multiple Choice.

Langkah:

1. Login sebagai admin.
2. Buka menu pengelolaan soal.
3. Pilih topik.
4. Buat soal baru.
5. Pilih tipe soal `Multiple Choice`.
6. Simpan soal.

Expected result:

- Soal berhasil disimpan.
- Tipe soal tampil sebagai `Multiple Choice` pada daftar soal.

Status:

```text
PASS / FAIL
Catatan:
```

### UAT-002 - Menambahkan Lebih dari Satu Jawaban Benar

Tujuan: Saya memastikan soal Multiple Choice dapat memiliki lebih dari satu kunci benar.

Langkah:

1. Buka soal Multiple Choice yang sudah dibuat.
2. Tambahkan 4 opsi jawaban.
3. Tandai 2 atau 3 jawaban sebagai `Benar`.
4. Tandai sisa jawaban sebagai `Salah`.
5. Simpan semua jawaban.

Expected result:

- Semua jawaban tersimpan.
- Lebih dari satu jawaban dapat berstatus `Benar`.
- Daftar soal menampilkan status benar dan salah sesuai input.

Status:

```text
PASS / FAIL
Catatan:
```

### UAT-003 - Menambahkan Multiple Choice ke Konfigurasi Tes

Tujuan: Saya memastikan tipe soal Multiple Choice dapat dipakai dalam tes.

Langkah:

1. Buka menu tambah atau edit tes.
2. Pilih modul dan topik.
3. Pilih tipe soal `Multiple Choice`.
4. Isi jumlah soal dan jumlah jawaban.
5. Klik tambah soal.

Expected result:

- Set soal berhasil ditambahkan ke tes.
- Ringkasan set soal menampilkan tipe `Multiple Choice`.
- Nilai maksimal tes tetap benar.

Status:

```text
PASS / FAIL
Catatan:
```

### UAT-004 - Peserta Mengerjakan Soal Multiple Choice

Tujuan: Saya memastikan peserta melihat checkbox dan dapat memilih lebih dari satu jawaban.

Langkah:

1. Login sebagai peserta.
2. Mulai tes yang memiliki soal Multiple Choice.
3. Buka soal Multiple Choice.
4. Centang lebih dari satu jawaban.
5. Pindah ke soal lain.
6. Kembali ke soal Multiple Choice.

Expected result:

- Pilihan jawaban tampil sebagai checkbox.
- Peserta dapat mencentang lebih dari satu jawaban.
- Jawaban tersimpan otomatis.
- Saat kembali ke soal, checkbox yang dipilih tetap tercentang.

Status:

```text
PASS / FAIL
Catatan:
```

### UAT-005 - Menghapus Semua Pilihan pada Multiple Choice

Tujuan: Saya memastikan soal kembali dianggap belum dijawab saat semua checkbox dikosongkan.

Langkah:

1. Buka soal Multiple Choice.
2. Centang satu atau lebih jawaban.
3. Pastikan nomor soal berubah menjadi biru.
4. Hapus semua centang.

Expected result:

- Jawaban kosong tersimpan sebagai tidak dijawab.
- Nilai soal menjadi `score_unanswered`.
- Nomor soal kembali ke warna default.
- Jumlah soal belum dijawab bertambah kembali.

Status:

```text
PASS / FAIL
Catatan:
```

### UAT-006 - Skor Jawaban Benar Semua

Tujuan: Saya memastikan peserta mendapat nilai penuh jika memilih semua kunci benar dan tidak memilih opsi salah.

Data:

```text
Kunci benar: A, C
Pilihan peserta: A, C
score_right = 1.00
score_wrong = 0.00
score_unanswered = 0.00
```

Expected result:

```text
nilai = 1.00
```

Status:

```text
PASS / FAIL
Catatan:
```

### UAT-007 - Skor Jawaban Benar Sebagian

Tujuan: Saya memastikan peserta mendapat nilai parsial saat hanya memilih sebagian kunci benar.

Data:

```text
Kunci benar: A, C
Pilihan peserta: A
score_right = 1.00
score_wrong = 0.00
score_unanswered = 0.00
```

Perhitungan:

```text
rasio_benar = 1 / 2 = 0.50
rasio_salah = 0 / 2 = 0.00
raw_score = 0.50 - 0.00 = 0.50
nilai = 0.00 + ((1.00 - 0.00) * 0.50)
nilai = 0.50
```

Expected result:

```text
nilai = 0.50
```

Status:

```text
PASS / FAIL
Catatan:
```

### UAT-008 - Skor dengan Pilihan Salah

Tujuan: Saya memastikan pilihan salah mengurangi skor parsial.

Data:

```text
Kunci benar: A, C
Pilihan peserta: A, B
score_right = 1.00
score_wrong = 0.00
score_unanswered = 0.00
```

Perhitungan:

```text
rasio_benar = 1 / 2 = 0.50
rasio_salah = 1 / 2 = 0.50
raw_score = 0.50 - 0.50 = 0.00
Karena raw_score <= 0, nilai = score_wrong
```

Expected result:

```text
nilai = 0.00
```

Status:

```text
PASS / FAIL
Catatan:
```

### UAT-009 - Skor Jika Semua Jawaban Dicentang

Tujuan: Saya memastikan peserta tidak mendapat nilai penuh dengan mencentang semua opsi.

Data:

```text
Kunci benar: A, C
Pilihan peserta: A, B, C, D
score_right = 1.00
score_wrong = 0.00
score_unanswered = 0.00
```

Perhitungan:

```text
rasio_benar = 2 / 2 = 1.00
rasio_salah = 2 / 2 = 1.00
raw_score = 1.00 - 1.00 = 0.00
Karena raw_score <= 0, nilai = score_wrong
```

Expected result:

```text
nilai = 0.00
```

Status:

```text
PASS / FAIL
Catatan:
```

### UAT-010 - Import Soal Multiple Choice dari Spreadsheet

Tujuan: Saya memastikan import spreadsheet dapat membuat soal Multiple Choice.

Langkah:

1. Download template `form-soal-ganda.xlsx`.
2. Isi baris pertanyaan dengan kode `QM` atau `MC`.
3. Isi opsi jawaban dengan kode `A`.
4. Isi beberapa jawaban dengan status `1` atau `BENAR`.
5. Import file melalui menu import soal spreadsheet.

Expected result:

- Soal berhasil diimport.
- Soal tersimpan sebagai tipe `Multiple Choice`.
- Jawaban benar tersimpan sesuai kolom status.
- Soal dapat dipakai dalam konfigurasi tes.

Status:

```text
PASS / FAIL
Catatan:
```

### UAT-011 - Detail Hasil Menampilkan Pilihan Peserta

Tujuan: Saya memastikan hasil tes menampilkan kunci dan pilihan peserta untuk Multiple Choice.

Langkah:

1. Peserta menyelesaikan tes yang berisi soal Multiple Choice.
2. Admin membuka detail hasil tes.
3. Peserta membuka detail hasil jika fitur detail hasil diaktifkan.

Expected result:

- Tipe soal tampil sebagai `Multiple Choice`.
- Kunci jawaban ditandai pada kolom kunci.
- Pilihan peserta ditandai pada kolom pilihan.
- Nilai yang tampil sesuai rumus scoring.

Status:

```text
PASS / FAIL
Catatan:
```

## Checklist Akhir UAT

| No | Area Validasi | Expected Result | Status |
| ---: | --- | --- | --- |
| 1 | Admin membuat soal Multiple Choice | Berhasil tersimpan | PASS / FAIL |
| 2 | Admin menambah beberapa jawaban benar | Berhasil tersimpan | PASS / FAIL |
| 3 | Konfigurasi tes memilih Multiple Choice | Berhasil tersimpan | PASS / FAIL |
| 4 | Peserta melihat checkbox | Checkbox tampil | PASS / FAIL |
| 5 | Peserta memilih banyak jawaban | Jawaban tersimpan | PASS / FAIL |
| 6 | Peserta menghapus semua centang | Soal menjadi belum dijawab | PASS / FAIL |
| 7 | Skor penuh | Sesuai `score_right` | PASS / FAIL |
| 8 | Skor parsial | Sesuai rumus | PASS / FAIL |
| 9 | Pilihan salah memberi penalti | Sesuai rumus | PASS / FAIL |
| 10 | Import `QM` atau `MC` | Soal menjadi Multiple Choice | PASS / FAIL |
| 11 | Detail hasil admin | Kunci dan pilihan tampil | PASS / FAIL |
| 12 | Detail hasil peserta | Kunci dan pilihan tampil jika diaktifkan | PASS / FAIL |

## Kesimpulan UAT

Berdasarkan skenario di atas, saya menyatakan fitur Multiple Choice siap digunakan apabila seluruh skenario utama berstatus `PASS`, terutama pada area:

- pembuatan soal
- penentuan lebih dari satu kunci benar
- pengerjaan peserta menggunakan checkbox
- penyimpanan jawaban
- perhitungan skor parsial
- import spreadsheet
- tampilan detail hasil

Catatan akhir:

```text
Nama penguji:
Tanggal UAT:
Environment:
Hasil akhir: PASS / FAIL
Catatan:
```
