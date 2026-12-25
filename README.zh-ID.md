<div align="center">

<img src="media/Git-Quill.svg" alt="Logo documentation-generator" width="180" />

<h1>documentation-generator</h1>

<p><strong>Buat paket dokumentasi GitHub yang lengkap dan siap publikasi untuk repositori apa pun.</strong></p>

<p>Agent Skill yang menulis README berbahasa Inggris, terjemahan Bahasa Indonesia, bahasa tambahan opsional,<br />
dan semua file kesehatan komunitas yang dibutuhkan GitHub untuk menampilkan kelima tab repositori.</p>

<p>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-00c4b9?style=flat-square" alt="Lisensi MIT" /></a>
  <a href="./SKILL.md"><img src="https://img.shields.io/badge/format-Agent%20Skill-0097ab?style=flat-square" alt="Agent Skill" /></a>
  <a href="#hasil-yang-dibuat"><img src="https://img.shields.io/badge/output-5%20GitHub%20tabs-003871?style=flat-square" alt="5 tab GitHub" /></a>
  <a href="#ruang-lingkup-dan-batasan"><img src="https://img.shields.io/badge/scope-docs%20only-111111?style=flat-square" alt="Hanya dokumentasi" /></a>
</p>

<p>
  <sub><a href="./README.md">English</a> · <strong>Bahasa Indonesia</strong></sub>
</p>

</div>

---

`documentation-generator` adalah Agent Skill generik yang memeriksa sebuah proyek atau folder Agent Skill lalu menghasilkan paket dokumentasi GitHub yang rapi berdasarkan file asli di repositori. Semua pola dan template sudah tersimpan di dalam skill, sehingga tidak perlu mengambil referensi eksternal, dan skill ini tidak pernah menyentuh kode aplikasi.

## Hasil yang Dibuat

| File | Tab GitHub | Deskripsi |
| --- | --- | --- |
| `README.md` | **README** | Dokumentasi utama 100% Bahasa Inggris: hero terpusat, badge, pemilih bahasa, kemampuan, instalasi, penggunaan, cakupan, struktur, dan validasi |
| `README.zh-ID.md` | — | Versi Bahasa Indonesia yang setia pada `README.md`, selalu dibuat |
| `README.zh-<lang>.md` | — | Terjemahan tambahan, hanya dibuat jika kamu meminta bahasa lain; semua README saling menautkan |
| `CODE_OF_CONDUCT.md` | **Code of conduct** | Contributor Covenant v1.4 dengan kanal kontak maintainer secara privat |
| `CONTRIBUTING.md` | **Contributing** | Panduan issue dan pull request yang disesuaikan dengan pemeriksaan dan file terjemahan proyek |
| `LICENSE` | **MIT license** | Teks Lisensi MIT standar (lisensi kustom yang sudah ada dipertahankan kecuali diminta diganti) |
| `SECURITY.md` | **Security** | Threat model sesuai jenis proyek, beserta instruksi pelaporan kerentanan secara privat |
| Balasan akhir | Repository details | Opsi **Description** dan **Topics** GitHub yang siap ditempel |

## Mulai Cepat

Instal menggunakan CLI `skills` (membutuhkan Node.js untuk `npx`).

### Opsi 1 — Instalasi per proyek (workspace)

```bash
npx skills add anggavb/documentation-generator
```

### Opsi 2 — Instalasi global

```bash
npx skills add anggavb/documentation-generator -g
```

Mulai ulang atau refresh sesi agen agar skill terdeteksi.

## Cara Penggunaan

Buka repositori yang ingin didokumentasikan, lalu kirim prompt di chat agen:

```text
Gunakan documentation-generator untuk membuat dokumentasi GitHub repositori ini.
```

```text
Gunakan documentation-generator untuk skill ini dan pakai media/logo.svg sebagai logonya.
```

```text
Gunakan documentation-generator dan tambahkan juga terjemahan Bahasa Jepang.
```

File ditulis ke root repositori target. Balasan akhir selalu ditutup dengan saran Description dan Topics GitHub.

## Cara Kerja

1. **Periksa** — membaca file asli target (`SKILL.md`, manifest, dokumen yang ada, aset, git remote) untuk mendeteksi jenis proyek, slug repositori, pemegang hak cipta, dan logo.
2. **Muat panduan bawaan** — membaca [`references/github-doc-patterns.md`](./references/github-doc-patterns.md) dan template di [`resources/`](./resources/).
3. **Tulis** — membuat kumpulan README dan empat file kesehatan komunitas di root target.
4. **Validasi** — memeriksa aturan bahasa, perintah instalasi, file tab, tautan relatif, dan memastikan tidak ada detail yang dikarang.
5. **Rekomendasi** — membalas dengan ringkasan, pengingat sebelum publikasi, serta saran Description dan Topics GitHub.

## Aturan Utama

| Aturan | Perilaku |
| --- | --- |
| **Bahasa** | `README.md` wajib Bahasa Inggris tanpa contoh bahasa lain; hanya nama asli bahasa yang muncul di pemilih bahasa |
| **Terjemahan** | `README.zh-ID.md` selalu dibuat; setiap bahasa tambahan yang diminta menjadi `README.zh-<lang>.md` |
| **Perintah instalasi** | Repositori Agent Skill memakai `npx skills add <username-github>/<repository>` dan `npx skills add <username-github>/<repository> -g`; proyek lain memakai metode instalasi aslinya |
| **Logo** | Memakai logo yang kamu berikan atau aset yang ada di `media/`, `assets/`, `public/`, atau `docs/assets/`; jika tidak ada, gambar dihapus dengan bersih tanpa tautan rusak |
| **File yang sudah ada** | Lisensi dan kebijakan kustom di repositori dipertahankan kecuali kamu secara eksplisit meminta diganti |

## Ruang Lingkup dan Batasan

| Diperbolehkan | Tidak diperbolehkan |
| --- | --- |
| Membuat dan memperbarui file README dan file kesehatan komunitas | Mengubah kode aplikasi atau logika inti skill |
| Menyesuaikan `SECURITY.md` dan `CONTRIBUTING.md` dengan perilaku asli proyek | Mengarang email, URL, jumlah star, badge unduhan, atau fitur |
| Memakai badge statis `img.shields.io` yang serasi dengan warna logo | Mengambil atau bergantung pada repositori eksternal untuk template |
| Membiarkan placeholder eksplisit bila suatu detail belum diketahui | Mengarang perintah instalasi untuk proyek non-skill |

## Struktur Repositori

```text
documentation-generator/
├── SKILL.md                              # Instruksi utama, aturan, alur kerja, dan checklist validasi
├── references/
│   └── github-doc-patterns.md            # Panduan gaya dan struktur yang mandiri
├── resources/
│   ├── readme-template.md                # Template README Bahasa Inggris
│   ├── readme-zh-id-template.md          # Template README Bahasa Indonesia
│   ├── license-mit-template.txt          # Template Lisensi MIT
│   ├── code-of-conduct-template.md       # Template Contributor Covenant
│   ├── contributing-template.md          # Template panduan kontribusi
│   └── security-template.md              # Template kebijakan keamanan
├── media/
│   └── Git-Quill.svg                     # Logo proyek
├── README.md                             # Dokumentasi Bahasa Inggris (utama)
├── README.zh-ID.md                       # Dokumentasi Bahasa Indonesia
├── CODE_OF_CONDUCT.md                    # Kode etik komunitas
├── CONTRIBUTING.md                       # Panduan kontribusi
├── SECURITY.md                           # Kebijakan keamanan dan pelaporan kerentanan
└── LICENSE                               # Lisensi MIT
```

## Checklist Validasi

Sebelum membalas, skill memastikan bahwa:

- `README.md` 100% Bahasa Inggris, kecuali nama asli bahasa di pemilih bahasa.
- `README.zh-ID.md` tersedia dan selaras dengan `README.md`.
- Setiap bahasa tambahan yang diminta memiliki `README.zh-<lang>.md` sendiri dan ditautkan dari semua README.
- Instruksi instalasi Agent Skill memakai `npx skills add`, bukan `git clone`.
- Kelima file tab tersedia di root target.
- Path logo (jika ada) valid relatif terhadap root target, tanpa tautan rusak atau placeholder tertinggal.
- Tidak ada kontak karangan, klaim yang belum diverifikasi, atau perubahan kode sumber.

## Dukungan dan Kontribusi

[Laporkan bug atau ajukan saran](https://github.com/anggavb/documentation-generator/issues) · [Panduan kontribusi](./CONTRIBUTING.md) · [Kode etik](./CODE_OF_CONDUCT.md) · [Kebijakan keamanan](./SECURITY.md)

## Lisensi

`documentation-generator` menggunakan [lisensi MIT](./LICENSE).
