# Panduan Blog Hugo

Selamat datang di blog Hugo Anda! Berikut adalah panduan cepat untuk mengelola konten blog Anda.

## Membuat Postingan Baru

Untuk membuat postingan baru, buka terminal di direktori proyek Anda dan jalankan perintah berikut:

```bash
hugo new content/posts/nama-postingan-anda.md
```

Ganti `nama-postingan-anda.md` dengan nama file yang deskriptif untuk postingan Anda (gunakan huruf kecil dan tanda hubung untuk spasi).

Setelah perintah dijalankan, sebuah file Markdown baru akan dibuat di `content/posts/`. Anda dapat mengedit file ini menggunakan editor teks pilihan Anda.

**Contoh isi file Markdown (Front Matter):**

```markdown
---
title: "Judul Postingan Anda"
date: 2026-02-07T20:00:00+07:00
draft: true # Ubah menjadi 'false' jika siap untuk diterbitkan
tags: ["tag1", "tag2"]
categories: ["kategori-anda"]
---

Tulis konten postingan Anda di sini menggunakan sintaks Markdown.

Ini adalah paragraf pertama.

```markdown
Contoh kode:
```python
print("Halo, Dunia!")
```
```

## Mengedit Postingan yang Ada

Untuk mengedit postingan yang sudah ada, cukup buka file Markdown (.md) yang sesuai di direktori `content/posts/` menggunakan editor teks Anda. Setelah selesai mengedit, simpan file tersebut.

## Menjalankan Server Lokal (Preview Blog Anda)

Untuk melihat pratinjau blog Anda secara lokal di browser, buka terminal di direktori proyek Anda dan jalankan perintah berikut:

```bash
hugo server -D
```

Kemudian, buka browser Anda dan navigasikan ke `http://localhost:1313/` (atau alamat yang tertera di output terminal). Opsi `-D` memastikan bahwa postingan `draft` (draf) juga ditampilkan.

**Penting:** Jika Anda mengubah file konfigurasi (`hugo.toml`), Anda mungkin perlu me-restart server Hugo agar perubahan diterapkan.

## Membangun Situs untuk Deployment

Ketika Anda siap untuk meng-deploy blog Anda ke server hosting, Anda perlu membangun (generate) file-file statis. Buka terminal di direktori proyek Anda dan jalankan perintah:

```bash
hugo -D
```

Perintah ini akan membuat semua file HTML, CSS, JavaScript, dan aset lainnya di direktori `public/` di dalam direktori proyek Anda. Konten dari direktori `public/` inilah yang akan Anda unggah ke layanan hosting Anda. Opsi `-D` menyertakan postingan `draft` dalam hasil build; jika Anda hanya ingin postingan yang diterbitkan, hapus `-D`.

## Konfigurasi Penting

*   **`hugo.toml`**: Ini adalah file konfigurasi utama Anda. Di sini Anda dapat mengubah judul situs, deskripsi, tema, dan pengaturan global lainnya.
*   **`themes/ed/`**: Direktori ini berisi file-file tema yang Anda gunakan. Jangan mengedit file di sini secara langsung karena perubahan Anda akan hilang jika tema diperbarui. Jika Anda perlu menyesuaikan tema, buat override di direktori `layouts/` atau `assets/` utama proyek Anda.

Semoga berhasil dengan blog Anda!
