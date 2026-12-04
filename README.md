# Web portfolio akademik Muhammad Meftah Mafazy

Isi folder:

- `index.html`: halaman web
- `publications.json`: daftar publikasi. Hanya file ini yang perlu diubah kalau ada artikel baru.

## Menambah artikel baru

Buka `publications.json`, lalu salin blok ini ke **paling atas** daftar, tepat setelah tanda `[`. Ubah isinya sesuai artikel Anda.

```json
  {
    "type": "journal",
    "year": 2027,
    "title": "Judul artikel",
    "authors": ["Muhammad Meftah Mafazy", "Nama Co-author"],
    "venue": "Nama jurnal atau konferensi",
    "details": "Vol. 1, Issue 1, pp. 1–10",
    "doi": "10.xxxx/xxxxx"
  },
```

Perhatikan tanda koma setelah `}`. Setiap blok dipisahkan koma, tetapi blok **terakhir** dalam daftar tidak boleh diberi koma.

| Kolom | Wajib | Isi |
|---|---|---|
| `type` | ya | `journal`, `conference`, `submission` (masih direview) atau `thesis` |
| `year` | ya | Tahun terbit, berupa angka tanpa tanda kutip |
| `title` | ya | Judul artikel |
| `authors` | ya | Daftar penulis sesuai urutan. Nama Anda otomatis ditebalkan, dan label "Lead author" muncul kalau Anda penulis pertama. |
| `venue` | ya | Nama jurnal, konferensi, atau institusi |
| `details` | tidak | Volume, issue, dan halaman, atau tempat dan tanggal konferensi |
| `doi` | tidak | DOI saja, misalnya `10.1109/...`. Link doi.org juga bisa. |
| `url` | tidak | Link lain, dipakai kalau artikel tidak punya DOI |
| `title_en` | tidak | Terjemahan judul dalam bahasa Inggris, untuk judul berbahasa Indonesia |

Web mengurutkan publikasi berdasarkan tahun, dari yang terbaru. Untuk publikasi di tahun yang sama, urutannya mengikuti urutan di file. Angka ringkasan dan filter di web ikut ter-update otomatis.

Kalau ada kesalahan penulisan, web akan menampilkan pesannya di bagian Publications. Contohnya: JSON tidak valid karena kurang atau kelebihan koma, atau ada entri yang tidak punya judul. Pesan itu juga menyebut posisi kesalahannya.

## Hosting di GitHub Pages

1. Buka repo `meftahmafazy.github.io` di GitHub.
2. Unggah `index.html` dan `publications.json` ke folder utama repo melalui **Add file → Upload files**, lalu klik **Commit changes**.
3. Tunggu sekitar satu menit, lalu buka https://meftahmafazy.github.io

Untuk menambah artikel berikutnya, edit `publications.json` langsung di GitHub (klik file, lalu ikon pensil), lalu klik **Commit changes**.

## Mencoba di komputer sendiri

Jangan membuka `index.html` dengan klik dua kali, karena browser akan memblokir pembacaan `publications.json`. Pakai ekstensi **Live Server** di VS Code (klik kanan `index.html`, lalu pilih **Open with Live Server**), atau jalankan `python -m http.server` di folder ini lalu buka http://localhost:8000.
