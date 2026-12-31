# Modul 11: Destructor dan Lingkup Objek di Python

README ini adalah panduan belajar untuk memahami contoh program di folder Modul 11. Materi utamanya adalah **destructor** (`__del__`), **lingkup variabel** (*scope*), dan hubungan keduanya dengan masa hidup objek. Tidak perlu menghafal semua kode. Baca penjelasan, jalankan contoh, lalu coba latihan di bagian akhir.

## Daftar isi

1. [Tujuan belajar](#tujuan-belajar)
2. [Bekal dasar: class dan objek](#bekal-dasar-class-dan-objek)
3. [Apa itu destructor?](#apa-itu-destructor)
4. [Lingkup variabel dan masa hidup objek](#lingkup-variabel-dan-masa-hidup-objek)
5. [Penjelasan setiap contoh](#penjelasan-setiap-contoh)
6. [Menjalankan program](#menjalankan-program)
7. [Hal penting tentang destructor](#hal-penting-tentang-destructor)
8. [Kesalahan dan pertanyaan umum](#kesalahan-dan-pertanyaan-umum)
9. [Latihan mandiri](#latihan-mandiri)
10. [Ringkasan istilah](#ringkasan-istilah)

## Tujuan belajar

Setelah mempelajari modul ini, kamu diharapkan dapat:

- membedakan class, objek, atribut, dan metode;
- memahami fungsi `__init__` dan `__del__`;
- menjelaskan apa yang terjadi saat variabel lokal tidak lagi digunakan;
- memahami bahwa `del` menghapus nama/rujukan, bukan selalu langsung menghancurkan objek;
- membaca contoh pengelolaan file dan memahami mengapa file perlu ditutup;
- mengetahui kapan destructor berguna dan kapan sebaiknya memakai cara lain.

## Bekal dasar: class dan objek

**Class** adalah cetakan atau rancangan. **Objek** adalah sesuatu yang dibuat menggunakan cetakan tersebut.

```python
class Contoh:
    def __init__(self, nama):
        self.nama = nama

obj = Contoh("Budi")
```

Cara membacanya:

1. `class Contoh:` membuat cetakan bernama `Contoh`.
2. `__init__` adalah metode yang otomatis dijalankan ketika objek baru dibuat.
3. `nama` menerima nilai yang diberikan saat membuat objek.
4. `self.nama = nama` menyimpan nilai itu di dalam objek.
5. `obj = Contoh("Budi")` membuat objek dan menyimpan rujukannya di variabel `obj`.

`self` berarti “objek ini sendiri”. Jadi, `self.nama` adalah atribut `nama` milik objek yang sedang dibuat atau digunakan. Tanda titik pada `obj.nama` digunakan untuk mengakses atribut objek.

## Apa itu destructor?

Destructor adalah metode khusus yang bernama persis `__del__`. Python dapat memanggil metode ini ketika sebuah objek sedang dibersihkan.

```python
class Contoh:
    def __init__(self, nama):
        self.nama = nama
        print(f"Objek {self.nama} telah dibuat.")

    def __del__(self):
        print(f"Objek {self.nama} sedang dibersihkan.")
```

`__init__` dan `__del__` memiliki peran yang berlawanan:

- `__init__` berjalan saat objek dibuat.
- `__del__` dapat berjalan saat objek akan dibersihkan.

Nama dengan dua garis bawah di kiri dan kanan, seperti `__init__` dan `__del__`, sering disebut **dunder method** (singkatan dari *double underscore method*). Nama metodenya tidak boleh diubah jika kita ingin Python mengenalinya sebagai metode khusus.

## Lingkup variabel dan masa hidup objek

**Lingkup** (*scope*) adalah bagian program tempat sebuah nama/variabel dapat digunakan. Misalnya, variabel yang dibuat di dalam fungsi biasanya hanya tersedia di dalam fungsi itu.

```python
def sapa():
    pesan = "Halo"
    print(pesan)

sapa()
# print(pesan)  # Tidak bisa: nama pesan hanya ada di dalam sapa()
```

Namun, **lingkup variabel dan masa hidup objek bukan hal yang persis sama**. Variabel adalah nama yang merujuk ke objek. Ketika sebuah nama tidak lagi dapat digunakan, objeknya mungkin masih ada jika masih ada nama lain yang merujuk kepadanya.

Bayangkan objek sebagai buku dan variabel sebagai label yang ditempelkan pada buku:

- menghapus satu label tidak membuang buku jika masih ada label lain;
- jika tidak ada lagi label yang merujuk ke buku, Python dapat membersihkan objek itu;
- kapan tepatnya pembersihan berlangsung tidak dijamin sama di semua implementasi Python.

### Apa yang dilakukan `del`?

```python
obj = Contoh("Budi")
del obj
```

`del obj` menghapus nama `obj`. Jika itu satu-satunya rujukan ke objek, Python dapat membersihkan objek dan memanggil `__del__`. Tetapi jika masih ada rujukan lain, objek tetap dapat digunakan:

```python
obj1 = Contoh("Budi")
obj2 = obj1
del obj1
print(obj2.nama)  # Masih bisa mengakses objek yang sama
```

Jadi, jangan memahami `del obj` sebagai perintah yang selalu langsung menghancurkan objek. Perintah itu menghapus **rujukan bernama `obj`**.

## Penjelasan setiap contoh

### 1. `KonsepDestruktor.py`: membuat dan menghapus objek

Berkas ini membuat objek, lalu menghapus rujukannya secara eksplisit:

```python
obj = Contoh("Objek1")
del obj
```

Urutan yang diharapkan pada Python yang umum digunakan:

```text
Objek Objek1 telah dibuat.
Objek Objek1 telah dihapus.
```

Baris pertama muncul saat `Contoh("Objek1")` menjalankan `__init__`. Baris kedua biasanya muncul setelah `del obj` membuat objek tidak lagi memiliki rujukan. Waktu pasti pemanggilan `__del__` tetap tidak boleh dianggap sebagai jaminan untuk semua implementasi Python.

### 2. `DestruktorSkalaLingkup.py`: objek dibuat di dalam fungsi

Di dalam fungsi `buat_objek`, program membuat variabel lokal:

```python
def buat_objek():
    obj = Contoh("Objek2")
    print("Fungsi selesai.")

buat_objek()
```

`obj` hanya nama lokal di dalam fungsi. Setelah fungsi selesai, nama lokal itu tidak lagi digunakan. Jika tidak ada rujukan lain, Python dapat membersihkan objeknya.

Urutan yang biasanya terlihat:

```text
Objek Objek2 telah dibuat.
Fungsi selesai.
Objek Objek2 telah dihapus.
```

Pesan “Fungsi selesai” muncul sebelum fungsi kembali. Pembersihan objek lokal biasanya terjadi ketika fungsi selesai, tetapi urutannya bukan jaminan lintas semua implementasi Python.

### 3. `DestruktorSkalaLingkup2.py`: objek dikembalikan dari fungsi

Contoh ini menambahkan `return obj`:

```python
def buat_objek():
    obj = Contoh("Objek2")
    print("Fungsi selesai.")
    return obj

objek_baru = buat_objek()
print(objek_baru.nama)
```

`return obj` mengirimkan rujukan ke objek keluar dari fungsi. Rujukan itu disimpan di `objek_baru`, jadi objek tetap dapat dipakai setelah fungsi selesai.

Keluaran yang biasanya terlihat:

```text
Objek Objek2 telah dibuat.
Fungsi selesai.
Objek2
Objek Objek2 telah dihapus.
```

Pesan penghapusan biasanya muncul ketika program selesai karena `objek_baru` masih merujuk ke objek sampai saat itu. Jika ingin menghapus rujukan itu secara eksplisit, dapat menulis `del objek_baru`, tetapi waktu pemanggilan destructor tetap tidak sebaiknya dijadikan cara utama untuk memastikan suatu pekerjaan selesai.

### 4. `LatihanDestruktor.py`: contoh objek koneksi

Class `KoneksiDatabase` di contoh ini menyimpan teks `"Terhubung ke database"` dan mencetaknya saat objek dibuat. Ketika `del koneksi` dijalankan, destructor mencetak pesan `"Koneksi database ditutup."`.

**Penting:** contoh ini hanya simulasi. Atribut `self.koneksi` adalah teks, bukan koneksi database sungguhan. Contoh tersebut menunjukkan urutan pembuatan dan pembersihan objek, bukan cara lengkap menyambungkan aplikasi ke database.

### 5. `StudiKasus.py`: objek yang mengelola file

Contoh `FileManager` menunjukkan beberapa hal:

1. `Path(file_name)` membuat objek path untuk nama file.
2. `Path(__file__).parent` menunjuk ke folder tempat berkas Python berada. Jika nama file yang diberikan bukan path absolut, program membuat file di folder tersebut.
3. `open(file_path, "w", encoding="utf-8")` membuka file untuk ditulis.
4. `"w"` berarti mode tulis: file baru dibuat jika belum ada, tetapi isi lama file akan dikosongkan jika file sudah ada.
5. `write_data` menulis teks ke file.
6. `__del__` memeriksa file lalu menutupnya jika masih terbuka.
7. `del file_mgr` menghapus rujukan bernama `file_mgr`.

Program menulis teks `"Ini adalah contoh data."` diikuti karakter baris baru ke `contoh.txt`. Jangan heran jika isi lama `contoh.txt` berubah setelah program dijalankan: file dibuka dengan mode `"w"`.

### 6. `TugasDestruktor.py`: contoh pengelola file lain

`PengelolaFile` memiliki metode `tulis_data`, sehingga penulisan dilakukan melalui pemanggilan metode:

```python
file_pengelola.tulis_data("Adi Muhamad adalah Penulis data/file Ini.")
```

Metode itu menulis teks dan mencetak pesan. Ketika rujukan `file_pengelola` dihapus, destructor memeriksa apakah file masih terbuka, lalu menutupnya.

Contoh ini mirip dengan `StudiKasus.py`, tetapi nama class dan nama metodenya berbeda. Keduanya membantu menunjukkan bahwa objek dapat menyimpan file yang sedang dibuka dan menyediakan metode untuk menggunakannya.

## Menjalankan program

Pastikan Python 3 sudah terpasang. Buka terminal di folder Modul 11, lalu jalankan **satu berkas pada satu waktu**:

```powershell
py KonsepDestruktor.py
```

Untuk mencoba contoh lain, ganti nama berkasnya:

```powershell
py DestruktorSkalaLingkup.py
py DestruktorSkalaLingkup2.py
py LatihanDestruktor.py
py StudiKasus.py
py TugasDestruktor.py
```

Jika perintah `py` tidak tersedia, coba ganti `py` dengan `python`. Contoh pada modul hanya menggunakan pustaka bawaan Python; `pathlib` yang digunakan untuk path file sudah termasuk dalam Python.

## Hal penting tentang destructor

### Jangan bergantung pada waktu destructor

Python tidak menjanjikan bahwa `__del__` selalu berjalan tepat saat `del` dipanggil. Perilaku pembersihan objek dapat berbeda tergantung implementasi dan keadaan program. Destructor juga dapat tidak berjalan pada beberapa situasi saat proses Python dihentikan.

Karena itu, destructor baik untuk dipelajari dan dapat berguna untuk pembersihan sederhana, tetapi jangan mengandalkannya untuk hal yang harus dilakukan **tepat waktu**, seperti memastikan file tersimpan, koneksi penting ditutup, atau transaksi database selesai.

### Cara yang disarankan untuk file: `with`

Untuk file, Python menyediakan `with` agar file ditutup ketika blok selesai, termasuk saat terjadi kesalahan:

```python
with open("contoh.txt", "w", encoding="utf-8") as file:
    file.write("Halo, dunia!\n")

print("Blok selesai; file sudah ditutup.")
```

Bandingkan dengan contoh modul yang menutup file melalui `__del__`. `with` membuat awal dan akhir pemakaian file terlihat jelas, sehingga lebih mudah dibaca dan lebih dapat diandalkan.

## Kesalahan dan pertanyaan umum

### “Kenapa pesan destructor muncul pada waktu yang berbeda?”

Karena waktu pembersihan objek bergantung pada implementasi Python dan rujukan yang masih tersisa. Pesan destructor cocok untuk mengamati contoh, tetapi bukan penanda waktu yang dapat dijamin.

### “Kalau saya menulis `del obj`, apakah objek pasti langsung hilang?”

Tidak selalu. `del obj` menghapus nama `obj`. Jika ada nama lain yang masih merujuk ke objek yang sama, objek tetap dapat dipakai.

### “Apa bedanya `__init__` dan `__del__`?”

`__init__` mengatur objek ketika dibuat. `__del__` dapat dipanggil saat objek dibersihkan. Nama dan jumlah garis bawahnya harus tepat.

### “Apakah contoh koneksi database benar-benar terhubung ke database?”

Tidak. Contoh `LatihanDestruktor.py` hanya menyimpan teks sebagai simulasi. Belum ada database yang dihubungkan.

### “Kenapa isi file lama hilang setelah program dijalankan?”

Berkas contoh membuka file dengan mode `"w"`, yang mengosongkan isi lama saat file dibuka. Untuk menambahkan teks di akhir file, mode yang umum digunakan adalah `"a"`.

## Latihan mandiri

1. Jalankan `KonsepDestruktor.py`. Catat kapan pesan pembuatan dan pembersihan objek muncul.
2. Bandingkan `DestruktorSkalaLingkup.py` dan `DestruktorSkalaLingkup2.py`. Mengapa objek dari contoh kedua masih bisa diakses setelah fungsi selesai?
3. Pada contoh kedua, tambahkan `del objek_baru` setelah `print`. Amati pesan yang muncul, tetapi ingat bahwa waktu destructor bukan jaminan umum.
4. Jalankan `StudiKasus.py`, lalu buka `contoh.txt`. Apa isi file setelah program selesai?
5. Jalankan kembali `StudiKasus.py` setelah mengubah teks yang ditulis. Apakah isi lama masih ada? Hubungkan jawabanmu dengan mode `"w"`.
6. Buat program kecil yang menulis file menggunakan `with open(...)`. Bandingkan kapan file ditutup dengan contoh yang memakai `__del__`.
7. Pada contoh objek koneksi, ubah nama yang diberikan saat objek dibuat. Bagian pesan mana yang ikut berubah?

## Ringkasan istilah

| Istilah | Arti sederhana |
|---|---|
| Class | Cetakan/rancangan untuk membuat objek. |
| Objek | Sesuatu yang dibuat dari class. |
| Atribut | Data yang disimpan di dalam objek, misalnya `nama` atau `file`. |
| Metode | Fungsi yang dimiliki sebuah class. |
| `self` | Rujukan ke objek yang sedang menjalankan metode. |
| `__init__` | Metode khusus yang berjalan ketika objek dibuat. |
| Destructor | Metode khusus untuk pekerjaan pembersihan objek; di Python namanya `__del__`. |
| `__del__` | Metode yang Python dapat panggil saat objek dibersihkan. |
| Lingkup (*scope*) | Bagian program tempat sebuah nama/variabel dapat digunakan. |
| Rujukan | Nama atau variabel yang menunjuk ke objek. |
| `del` | Perintah untuk menghapus rujukan bernama. |
| `return` | Mengirimkan nilai/objek kembali dari fungsi. |
| `with` | Cara mengelola sumber daya, seperti file, agar ditutup saat blok selesai. |

Selamat belajar. Cara terbaik memahami materi ini adalah menjalankan satu contoh, membaca keluarannya, lalu mengubah satu bagian kecil dan mengamati perbedaannya.
