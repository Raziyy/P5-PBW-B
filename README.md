# 🏫 LAPORAN PRAKTIKUM P5 - SMP Mentari

Aplikasi website sekolah berbasis Laravel yang menampilkan informasi kegiatan sekolah dan fitur buku tamu digital untuk SMP Mentari Ceria.

# Feature Tests 
Test yang menguji keseluruhan flow aplikasi:

✅ Akses Halaman

Halaman buku tamu dapat diakses
View dan data ditampilkan dengan benar
✅ CRUD Operations

Dapat menyimpan pesan tamu dengan data valid
Dapat menampilkan daftar pesan tamu
Pesan ditampilkan berurutan dari yang terbaru
✅ Validasi Form

Validasi nama wajib diisi
Validasi email wajib diisi
Validasi email harus format yang benar
Validasi pesan wajib diisi
Validasi maksimal panjang nama (255 karakter)
Validasi maksimal panjang email (255 karakter)
✅ Edge Cases

Old input tetap ada setelah validasi gagal
Form menampilkan pesan kosong jika belum ada data
Dapat mengirim pesan dengan nama yang mengandung karakter khusus
Dapat mengirim pesan dengan teks panjang
Total: 14 Feature Tests

Unit Tests (tests/Unit/PesanTamuTest.php)
Test yang menguji Model secara isolated:

✅ Model Properties

Model adalah instance dari Eloquent Model
Fillable attributes terdefinisi dengan benar
Model memiliki table name yang benar
Model memiliki primary key yang benar
✅ Mass Assignment

Model memiliki atribut nama yang dapat diisi
Model memiliki atribut email yang dapat diisi
Model memiliki atribut pesan yang dapat diisi
Model dapat menggunakan fill method
Model dapat membuat instance dengan constructor array
✅ Attribute Management

Model dapat set individual attributes
Model dapat get attributes dengan method getAttribute
Model dapat set attributes dengan method setAttribute
✅ Data Types & Length

Model dapat menyimpan nama dengan panjang 255 karakter
Model dapat menyimpan email dengan format panjang
Model dapat menyimpan pesan dengan teks yang sangat panjang
Model dapat menyimpan karakter khusus dalam nama
Model dapat menyimpan unicode characters
✅ Serialization

# Preview Aplikasi SMP Ceria
- Saat Halaman Utama
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c0efedd4-975c-43da-9584-83459c40d029" />

- Saat Belum ada inputan
<img width="1919" height="756" alt="image" src="https://github.com/user-attachments/assets/04a53866-e514-47de-bf28-4d4d05dc76e7" />

- Setelah di input data
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/062830db-7f3e-433e-b53f-805c53fe5e52" />


Model dapat mengkonversi ke array
Model dapat mengkonversi ke JSON
