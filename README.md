# Panduan Tugas/Catatan Matematika Diskret 📘✨

Halo! Ini adalah panduan **super simpel** buat kamu yang baru masuk Teknik Informatika dan **belum paham coding sama sekali**.

Repo ini gunanya untuk bikin laporan atau catatan kuliah Matematika Diskret jadi website buku yang keren (Jupyter Book). Gak perlu jago coding, cukup ikuti langkah-langkah ini.

---

## 🛠️ Persiapan (Download Dulu)

Sebelum mulai, pastikan di laptopmu sudah terpasang alat-alat ini. Kalau belum, download dan install dulu ya (klik linknya):

1.  **[Python](https://www.python.org/downloads/)** (Download versi terbaru, waktu install **JANGAN LUPA CENTANG "Add Python to PATH"**).
2.  **[Git](https://git-scm.com/downloads)** (Download dan Next-Next aja mpai selesai).
3.  **[VS Code](https://code.visualstudio.com/)** (Tempat ngetik yang enak).

---

## 🚀 Cara Mulai (Cuma Sekali Aja)

Buka aplikasi **Command Prompt (CMD)** atau terminal di VS Code, lalu ketik perintah ini satu per satu (tekan Enter setelah setiap baris):

1.  **Install Alat Pembukuan:**
    ```bash
    pip install -U jupyter-book
    ```

2.  **Install Alat Upload (Github Pages):**
    ```bash
    pip install ghp-import
    ```

Sip! Laptopmu sudah siap tempur.

---

## ✍️ Cara Ngerjain Tugas

Alurnya cuma 3 langkah: **Tulis** -> **Daftarkan** -> **Bangun**.

### 1. Tulis Materi
Buka folder `materi` di VS Code. Buat file baru dengan akhiran `.md` (misalnya `logika.md`). 
Isi dengan catatanmu. **Wajib** pakai tanda pagar `#` di baris paling atas untuk judul.

Contoh isi file `logika.md`:
```markdown
# LOGIKA PROPOSISI

Ini adalah catatan tentang logika...
```

### 2. Daftarkan di Daftar Isi (`_toc.yml`)
Supaya tulisanmu muncul di menu website, kamu harus "mendaftarkannya".
Buka file `_toc.yml` di dalam folder `materi`, lalu tambahkan nama filemu di bawah `chapters:`.

Contoh:
```yaml
format: jb-book
root: intro
chapters:
  - file: markdown
  - file: notebooks
  - file: logika  <-- Tambahkan ini (tanpa .md)
```

### 3. Bangun (Build) Websitenya
Supaya jadi tampilan web, ketik ini di terminal:

```bash
jupyter-book build materi
```

Kalau sukses, file webnya ada di folder `materi/_build/html/index.html`. Buka file itu di Chrome/Edge buat liat hasilnya.

---

## 🌐 Cara Upload Online (Biar Bisa Dikumpul)

Kalau sudah selesai dan mau dikumpulin linknya:

1.  **Simpan ke Github (Save):**
    ```bash
    git add .
    git commit -m "update tugas matematika diskret"
    git push
    ```

2.  **Jadikan Website (Deploy):**
    Ketik ini biar jadi link website yang bisa dibuka dosen:
    ```bash
    ghp-import -n -p -f materi/_build/html
    ```

Tunggu 1-2 menit. Website kamu biasanya bakal muncul di: `https://username-kamu.github.io/nama-repo-kamu/`

---

## 💡 Tips Anti Pusing

- **Judul Gak Muncul?** Cek file `.md` kamu, baris paling atas harus ada `# JUDUL BESAR`.
- **Daftar Isi Gak Berubah?** Jangan lupa edit `_toc.yml`.
- **Error Aneh?** Coba ketik `jupyter-book build --all materi` buat bangun ulang semuanya dari awal.

Semangat belajarnya! Kalau bingung, tanya temen atau Google ya. 🚀
