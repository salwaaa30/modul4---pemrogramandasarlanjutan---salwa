# Modul 4 - Pemrograman Dasar Lanjutan dengan Python

Kumpulan contoh dan latihan praktikum untuk mempelajari penggunaan modul dan
paket Python. Materi mencakup tipe data dasar, fungsi, import modul, pustaka
standar Python, serta penggunaan pustaka tambahan untuk mengirim HTTP request.

Project ini ditujukan untuk pemula. Jalankan program satu per satu dan
perhatikan instruksi yang tampil di terminal; beberapa program meminta input
dari pengguna.

## Persiapan

1. Pasang Python 3.
2. Buka terminal di folder project ini.
3. Untuk program yang menggunakan `requests`, pasang dependensinya:

   ```bash
   python -m pip install requests
   ```

`math` dan `datetime` adalah pustaka standar Python, sehingga tidak perlu
dipasang menggunakan `pip`.

## Menjalankan program

Jalankan berkas yang ingin dipelajari dari terminal, misalnya:

```bash
python main.py
```

Contoh lain:

```bash
python ImportModul_math.py
python LatihanImportMath.py
python LatihanImportDateTime.py
python main_package.py
```

Program kalkulator di `main.py` meminta pilihan operasi dan dua angka.
Program latihan matematika dan tanggal juga meminta input. Program yang
mengirim HTTP request membutuhkan koneksi internet.

## Isi project

| Berkas/folder | Materi |
| --- | --- |
| `ContohTipeData.py` | Contoh variabel bertipe integer, float, string, dan boolean. |
| `matematika.py` | Modul buatan sendiri yang berisi fungsi tambah, kurang, kali, dan bagi. |
| `main.py` | Kalkulator interaktif yang mengimpor `matematika.py`, menggunakan fungsi, input, perulangan, kondisi, dan penanganan `ValueError`. |
| `AliasingModul.py` | Mengimpor modul dengan nama alias menggunakan `as`. |
| `ImportModul_BuiltIn.py` | Contoh import modul standar `math` dan penggunaan akar kuadrat. |
| `ImportModul_math.py` | Contoh fungsi dan konstanta dari modul `math`. |
| `LatihanImportMath.py` | Latihan akar kuadrat, sinus, konversi derajat ke radian, dan faktorial. |
| `LatihanImportDateTime.py` | Mengambil tanggal/waktu saat ini dan menghitung selisih terhadap tanggal input. |
| `PaketModulBawaan.py` | Contoh penggunaan `math` dan `datetime` bersama-sama. |
| `expl.py` | Contoh pendekatan Newton–Raphson untuk menghitung akar kuadrat. |
| `InstalPaketPIP.py` | Contoh mengirim HTTP request menggunakan pustaka tambahan `requests`. |
| `TestRequest.py` | Contoh request ke situs web dan membaca status serta isi respons. |
| `my_package/` | Paket Python sederhana yang berisi `modul1.py`. |
| `my_package/modul1.py` | Mendefinisikan fungsi `halo()`. |
| `main_package.py` | Mengimpor paket sendiri dan memanggil fungsi `halo()`. |

## Konsep yang dipelajari

- **Variabel dan tipe data** menyimpan nilai yang digunakan program.
- **Fungsi** mengelompokkan instruksi agar bisa dipanggil kembali. Parameter
  menerima nilai, sedangkan `return` mengembalikan hasil.
- **Modul** adalah berkas Python yang kodenya dapat diimpor dari berkas lain.
- **Paket** adalah folder untuk mengelompokkan modul Python.
- **Pustaka standar** seperti `math` dan `datetime` tersedia bersama Python.
- **Pustaka tambahan** seperti `requests` perlu dipasang sebelum digunakan.
- **Kondisi, perulangan, dan penanganan exception** membantu program memilih
  tindakan, mengulang input, dan menangani masukan yang tidak valid.

## Catatan

- Fungsi trigonometri seperti `math.sin()` menggunakan sudut dalam radian.
  `LatihanImportMath.py` mengubah sudut dari derajat menggunakan
  `math.radians()`.
- `datetime.date(tahun, bulan, hari)` memerlukan tanggal yang valid. Masukan
  seperti bulan ke-13 akan menghasilkan kesalahan.
- Contoh request di `InstalPaketPIP.py` dan `TestRequest.py` mengakses internet.
  Hasilnya bergantung pada koneksi serta ketersediaan layanan tujuan.
- Fungsi `akar_kuadrat()` di `expl.py` merupakan contoh algoritma untuk
  dipelajari dan tidak menangani semua masukan, seperti nol atau bilangan
  negatif.
- Fungsi `bagi()` mengembalikan pesan jika pembaginya nol; hasil fungsi itu
  dapat berupa angka atau teks.
