# Modul Praktikum 3: File Handling Python

Project ini berisi contoh dan latihan dasar untuk mengolah file teks menggunakan Python. Materi utamanya adalah membaca isi file, menulis atau menambahkan teks, membaca file per baris, serta mengganti nama dan menghapus file.

## Tujuan pembelajaran

Setelah mencoba program-program di project ini, diharapkan kamu memahami:

- Cara menentukan lokasi file dengan `pathlib.Path`.
- Cara membuka file menggunakan `open()` dan konteks `with`.
- Perbedaan mode baca (`"r"`), tulis (`"w"`), dan tambah (`"a"`).
- Cara membaca seluruh isi file maupun baris demi baris.
- Cara mengganti nama dan menghapus file menggunakan modul `os`.
- Pengaruh setiap operasi terhadap file yang tersimpan.

## Persiapan

- Python 3 sudah terpasang.
- Tidak perlu memasang paket tambahan. Program menggunakan modul bawaan Python, yaitu `pathlib` dan `os`.
- Simpan file `.py` dan `.txt` dalam folder project yang sama.

Jalankan program dari terminal atau PowerShell, misalnya:

```powershell
python BacaFile.py
```

Di beberapa komputer, perintahnya mungkin `py BacaFile.py`.

## Daftar program

| File | Kegunaan |
|---|---|
| `BacaFile.py` | Membaca dan mencetak seluruh isi `Latihan1.txt` dengan `read()`. |
| `BacaFile2.py` | Contoh membaca seluruh isi `Latihan1.txt`; konsepnya sama dengan `BacaFile.py`. |
| `BacaFile3.py` | Contoh membaca seluruh isi `Latihan1.txt`, menggunakan nama variabel lokasi file yang berbeda. |
| `LoopFile.py` | Membaca `Latihan1.txt` baris demi baris menggunakan perulangan `for`. |
| `Latihan.py` | Membandingkan pembacaan seluruh isi `data.txt` dengan pembacaan baris demi baris. |
| `BacaTulisFile.py` | Menulis teks ke `data.txt`, lalu membaca dan mencetaknya. |
| `TulisFile.py` | Menulis dua baris ke `data_baru.txt` menggunakan mode `"w"`. |
| `AppendFile.py` | Menambahkan satu baris ke akhir `data_baru.txt` menggunakan mode `"a"`. |
| `RenameFile.py` | Mengganti nama `Latihan1.txt` menjadi `LatihanSaya.txt` jika sumber tersedia dan tujuan belum ada. |
| `HapusFile.py` | Menghapus `data_baru.txt` jika file tersebut tersedia. |
| `Tugas.py` | Mendemonstrasikan menulis, membaca, mengganti nama, lalu menghapus file sementara. |

## File teks contoh

- `Latihan1.txt` dan `LatihanSaya.txt` berisi contoh data untuk latihan membaca dan mengganti nama.
- `data.txt` adalah file yang digunakan oleh `Latihan.py` dan `BacaTulisFile.py`.
- `data_baru.txt` digunakan oleh `TulisFile.py`, `AppendFile.py`, dan `HapusFile.py`.

Isi file dapat berubah setelah program tertentu dijalankan. Gunakan salinan jika ingin mempertahankan isi awal.

## Konsep penting

### Menentukan lokasi file

Contoh pola yang digunakan dalam program:

```python
from pathlib import Path

file_path = Path(__file__).parent / "data.txt"
```

`__file__` menunjuk file Python yang sedang dijalankan, `.parent` mengambil folder tempat file tersebut berada, dan `/ "data.txt"` menggabungkan folder dengan nama file. Dengan begitu, program mencari file data di folder project yang sama.

### Membuka file dengan `with`

```python
with open(file_path, "r", encoding="utf-8") as file:
    isi = file.read()
```

`open()` membuka file. `with` mengelola pembukaan dan penutupan file secara otomatis setelah blok kode selesai. `encoding="utf-8"` membantu Python membaca karakter teks dengan benar.

### Mode pembukaan file

| Mode | Makna | Dampak |
|---|---|---|
| `"r"` | Membaca (*read*) | File harus sudah ada. |
| `"w"` | Menulis (*write*) | Membuat file jika belum ada; jika sudah ada, isi sebelumnya diganti. |
| `"a"` | Menambahkan (*append*) | Membuat file jika belum ada; jika sudah ada, teks baru ditambahkan di akhir. |

`write()` tidak otomatis membuat baris baru. Gunakan `\n` pada teks jika ingin berpindah ke baris berikutnya.

### Membaca isi file

- `file.read()` mengambil seluruh isi file sebagai satu teks.
- `for line in file:` mengambil isi satu baris setiap putaran.
- `line.strip()` membuang whitespace di awal dan akhir baris, termasuk karakter newline. Karena itu, gunakan dengan sadar jika spasi tepi baris perlu dipertahankan.

### Mengganti nama dan menghapus

Project memakai `os.rename(sumber, tujuan)` untuk mengganti nama file dan `os.remove(lokasi)` untuk menghapus file. Keduanya mengubah file sungguhan di folder project.

## Perhatian sebelum menjalankan

Operasi berikut berdampak pada file:

- `TulisFile.py` membuka `data_baru.txt` dalam mode `"w"`, sehingga isi sebelumnya akan diganti.
- `BacaTulisFile.py` juga menulis ulang `data.txt` sebelum membacanya.
- `AppendFile.py` menambahkan teks setiap kali dijalankan; menjalankannya berulang kali akan membuat baris tambahan.
- `RenameFile.py` mengubah nama `Latihan1.txt` menjadi `LatihanSaya.txt`. Program melewati rename jika file tujuan sudah ada. Setelah berhasil, program lain yang masih mencari `Latihan1.txt` tidak akan menemukannya.
- `HapusFile.py` menghapus `data_baru.txt`.
- `Tugas.py` membuat `output.txt`, menggantinya nama menjadi `new_output.txt`, lalu menghapus file tersebut.

Untuk belajar dengan aman, periksa isi file sebelum dan sesudah menjalankan program, atau gunakan salinan file.

## Saran urutan latihan

1. Jalankan `BacaFile.py` untuk melihat cara membaca seluruh isi.
2. Bandingkan dengan `LoopFile.py` yang membaca per baris.
3. Pelajari dua cara membaca di `Latihan.py`.
4. Jalankan `TulisFile.py`, periksa `data_baru.txt`, lalu coba `AppendFile.py`.
5. Setelah memahami dampaknya, pelajari `RenameFile.py`, `HapusFile.py`, dan `Tugas.py`.
