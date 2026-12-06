# Deteksi Lowongan Kerja Palsu

Alat penyaring awal untuk mengenali lowongan kerja palsu (penipuan rekrutmen) dari teksnya. Tempel isi lowongan dari WhatsApp, Instagram, atau portal lowongan — keluar skor risiko 0–100 beserta alasan tiap indikator.

Seluruh analisis berjalan **di browser**. Tidak ada server, tidak ada API, tidak ada data yang dikirim ke mana pun.

## Coba langsung

- **Online:** <https://wbapp-c5mgpimakyre6z3k0n5oo5.apps.workbuddy.host/?sharecode=QMBOWAAACL>
- **Lokal:** buka `index.html` dengan dobel klik. Tanpa instalasi, tanpa internet.

## Fitur

- **Skor risiko 0–100** dengan empat tingkat: Risiko Rendah, Perlu Waspada, Risiko Tinggi, Sangat Berbahaya.
- **28 aturan deteksi** dalam 6 kategori: Keuangan, Tawaran, Kontak & Identitas, Proses Rekrutmen, Bahasa & Konten, Verifikasi Kontak.
- **Sorotan teks** — frasa yang memicu peringatan ditandai langsung di teks asli, jadi buktinya terlihat.
- **Verifikasi kontak** — isi nama perusahaan, email, nomor telepon, dan situs web; sistem mencocokkan domain dengan nama perusahaan, mengenali domain tiruan merek (`jobstreet-career.xyz`, `linkedln.com`, `j0bstreet.co.id`), dan memvalidasi format nomor Indonesia.
- **Deteksi otomatis** — kalau kolom kontak dikosongkan, email, telepon, tautan, dan nama `PT/CV` diambil sendiri dari teks.
- **Mode batch** — periksa banyak lowongan sekaligus (dipisah `---`), atau impor `.txt`/`.csv`. Hasilnya tabel berurut skor + ekspor CSV.
- **Ekspor laporan** `.txt` untuk satu lowongan.

## Cara kerja penilaian

Setiap indikator punya bobot. Skor = jumlah bobot temuan, dikurangi sinyal positif (maksimal 26 poin), lalu dibatasi 0–100.

| Tingkat | Rentang skor |
| --- | --- |
| Risiko Rendah | 0–14 |
| Perlu Waspada | 15–39 |
| Risiko Tinggi | 40–64 |
| Sangat Berbahaya | 65–100 |

Bobot terberat: permintaan data rekening/OTP (30), permintaan biaya pembayaran (28), domain meniru merek (26), "langsung diterima tanpa interview" (18), gaji tidak wajar (16), skema MLM (16).

Sinyal positif yang menurunkan skor antara lain: pernyataan tidak memungut biaya, domain email cocok dengan nama perusahaan, proses seleksi dijelaskan, alamat kantor jelas, dan benefit formal (BPJS/THR/kontrak).

## Struktur

```
index.html          aplikasi lengkap (HTML + CSS + JS, tanpa dependensi)
```

Mesin deteksi dipisah dengan penanda komentar `ENGINE START` / `ENGINE END` agar bisa diekstrak dan diuji terpisah tanpa DOM.

## Batasan

- Ini **penyaring awal berbasis aturan**, bukan keputusan hukum. Skor tinggi berarti teksnya mirip pola penipuan, bukan bukti mutlak. Skor rendah pun tidak menjamin lowongan aman.
- Analisis berjalan offline, jadi tidak bisa mengecek umur domain, status badan hukum, atau reputasi perusahaan secara langsung.
- Aturan disusun untuk konteks Indonesia (format nomor telepon, `co.id`, nama merek lokal).

## Panduan verifikasi

1. Cek nama badan hukum di situs resmi perusahaan atau AHU Kemenkumham.
2. Bandingkan dengan lowongan di LinkedIn, JobStreet, Glints, atau Kalibrr.
3. Pastikan email memakai domain perusahaan, bukan Gmail/Yahoo.
4. Telepon nomor kantor resmi, minta alamat fisik dan jadwal wawancara.
5. Aturan emas: perusahaan tidak pernah meminta biaya, OTP, PIN, atau nomor rekening pelamar.
6. Laporkan lowongan palsu ke <https://patrolisiber.id>.

## Lisensi

Belum ditentukan. Tambahkan berkas `LICENSE` bila ingin membuka pemakaian ulang (misalnya MIT).
