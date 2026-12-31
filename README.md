# Modul 11: Destructor dan Lingkup Objek di Python

README ini menjelaskan contoh-contoh Python pada folder Modul 11 dengan bahasa sederhana. Kamu bisa membaca penjelasannya sambil membuka dan menjalankan setiap berkas.

## Tujuan belajar

Setelah mempelajari modul ini, kamu diharapkan memahami:

- apa itu destructor dan kapan Python dapat memanggilnya;
- hubungan antara objek, variabel, dan lingkup fungsi;
- bagaimana destructor dapat membantu menutup file atau koneksi;
- mengapa pengelolaan sumber daya sebaiknya dilakukan secara teratur.

## Bekal dasar

**Class** adalah cetakan untuk membuat objek. **Objek** adalah hasil yang dibuat dari cetakan tersebut. Contohnya, class `Contoh` dapat digunakan untuk membuat objek yang menyimpan nama.

`__init__` adalah metode yang dijalankan saat objek dibuat. Di dalamnya, `self.nama = nama` menyimpan nama sebagai data milik objek.

## Apa itu destructor?

Destructor adalah metode khusus bernama `__del__`. Python dapat memanggilnya ketika sebuah objek akan dibuang, misalnya ketika tidak ada lagi variabel yang merujuk ke objek tersebut.

```python
class Contoh:
    def __init__(self, nama):
        self.nama = nama
        print(f"Objek {self.nama} telah dibuat.")

    def __del__(self):
        print(f"Objek {self.nama} telah dihapus.")
```

Saat objek dibuat, `__init__` berjalan. Ketika objek dibuang, Python dapat memanggil `__del__`. Perhatikan bahwa kapan tepatnya `__del__` berjalan dapat bergantung pada cara Python mengelola objek. Karena itu, jangan mengandalkan destructor untuk pekerjaan yang harus selesai pada waktu tertentu.

## Lingkup fungsi dan masa hidup objek

Lingkup (*scope*) adalah bagian program tempat sebuah nama, seperti nama variabel, dapat digunakan. Variabel yang dibuat di dalam fungsi biasanya hanya dapat digunakan di dalam fungsi tersebut.

Contoh pada [DestruktorSkalaLingkup.py](./DestruktorSkalaLingkup.py) membuat objek di dalam fungsi. Setelah fungsi selesai, variabel lokal `obj` tidak lagi tersedia di luar fungsi. Jika tidak ada rujukan lain ke objek itu, Python dapat membuang objek tersebut dan memanggil destructornya.

Pada [DestruktorSkalaLingkup2.py](./DestruktorSkalaLingkup2.py), fungsi mengembalikan objek dengan `return obj`. Hasilnya disimpan ke `objek_baru`, sehingga objek masih bisa digunakan setelah fungsi selesai. Objek baru dapat dibuang setelah rujukan yang masih menggunakannya dilepas.

`del nama_variabel` menghapus rujukan bernama itu. Jika masih ada rujukan lain ke objek yang sama, objeknya belum tentu langsung dibuang.

## Contoh-contoh dalam folder

| Berkas | Yang dipelajari |
|---|---|
| [KonsepDestruktor.py](./KonsepDestruktor.py) | Membuat objek lalu menggunakan `del` untuk menghapus rujukannya. |
| [DestruktorSkalaLingkup.py](./DestruktorSkalaLingkup.py) | Mengamati objek yang dibuat di dalam fungsi. |
| [DestruktorSkalaLingkup2.py](./DestruktorSkalaLingkup2.py) | Mengembalikan objek dari fungsi agar tetap dapat digunakan. |
| [LatihanDestruktor.py](./LatihanDestruktor.py) | Memperagakan pesan saat objek koneksi database dibuat dan dibuang. |
| [StudiKasus.py](./StudiKasus.py) | Membuka file, menulis data, lalu menutup file saat objek pengelola dibuang. |
| [TugasDestruktor.py](./TugasDestruktor.py) | Contoh lain pengelolaan file melalui sebuah objek. |

Beberapa contoh menampilkan pesan dari `__init__` dan `__del__`. Pesan tersebut membantu kita melihat urutan kejadian, tetapi urutannya tidak selalu cocok dijadikan jaminan untuk program nyata.

## Menjalankan contoh

Buka terminal pada folder ini, lalu jalankan satu berkas Python:

```powershell
py KonsepDestruktor.py
```

Untuk mencoba contoh lain, ganti nama berkasnya, misalnya:

```powershell
py DestruktorSkalaLingkup.py
```

Jika perintah `py` tidak tersedia, coba gunakan `python` sebagai gantinya.

## Catatan penting saat menutup file

Contoh pengelola file menggunakan `__del__` untuk menutup file. Ini membantu menjelaskan kegunaan destructor, tetapi cara yang lebih aman dan umum untuk mengelola file di Python adalah memakai `with`:

```python
with open("contoh.txt", "w", encoding="utf-8") as file:
    file.write("Halo!\n")
```

Dengan `with`, Python menutup file ketika blok selesai, termasuk saat terjadi kesalahan. Untuk koneksi database atau sumber daya lain, gunakan mekanisme pengelolaan yang secara eksplisit menjamin penutupan, bukan hanya mengandalkan `__del__`.

## Istilah penting

| Istilah | Arti sederhana |
|---|---|
| Objek | Data yang dibuat dari sebuah class. |
| Rujukan | Nama atau variabel yang menunjuk ke suatu objek. |
| Lingkup (*scope*) | Bagian program tempat suatu nama dapat digunakan. |
| `__init__` | Metode khusus yang dijalankan saat objek dibuat. |
| `__del__` | Metode khusus yang Python dapat jalankan saat objek dibuang. |
| `del` | Perintah untuk menghapus rujukan bernama, bukan jaminan bahwa objek langsung dihancurkan. |

## Latihan mandiri

1. Jalankan `KonsepDestruktor.py`. Catat pesan yang muncul saat objek dibuat dan saat rujukannya dihapus.
2. Bandingkan `DestruktorSkalaLingkup.py` dan `DestruktorSkalaLingkup2.py`. Mengapa objek pada contoh kedua masih dapat diakses setelah fungsi selesai?
3. Pada contoh pengelola file, coba tulis lebih dari satu baris lalu periksa isi file yang dihasilkan.
4. Ubah program kecil dengan `with open(...)` dan amati kapan file selesai digunakan.

Selamat belajar. Cobalah jalankan contoh, amati hasilnya, lalu ubah sedikit kodenya untuk melihat pengaruhnya.
