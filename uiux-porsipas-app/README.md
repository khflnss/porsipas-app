# PorsiPas — Dokumentasi UI/UX & Rencana Uji

Folder ini memuat dokumentasi perancangan desain UI/UX, rencana pengujian prototipe, aset/tangkapan layar desain, serta folder persiapan kode aplikasi untuk proyek **PorsiPas** (Technopreneur Kelompok 6 — FST Universitas Al Azhar Indonesia, 2026).

## Tautan & Dokumen
- **Tautan Prototipe / UI (Figma dll.):** `[isi tautan desain]`
- **Worksheet Design Thinking:** `docs/worksheet-dt.pdf`
- **Rencana Pengujian Prototipe:** `docs/rencana-uji-prototype.md`

## Rangkaian Layar yang Dirancang
1. **Login**
2. **Register**
3. **Profil & Target Kalori** (perhitungan kebutuhan energi harian menggunakan persamaan **Mifflin-St Jeor**)
4. **Dashboard & Isi Piringku** (ringkasan progres kalori harian dan proporsi gizi seimbang)
5. **Kalkulator Penakaran** (input berat gram atau konversi URT ke gram/BDD serta metode pengolahan berbasis **TKPI**)
6. **Kartu Detail Gizi** (ringkasan energi, protein, lemak, karbohidrat, dan serat)
7. **Food Diary & Rencana Makan** (riwayat konsumsi harian dan rencana menu)

## Ringkasan Rencana Uji Prototipe (Pasca-UTS, 2–3 Iterasi)
- **Partisipan:** Minimal 15–20 pengguna mewakili pelajar/mahasiswa, pekerja, dan ibu rumah tangga/orang tua.
- **Skenario Utama:** Membuat profil & menghitung target kalori (Mifflin-St Jeor), serta menghitung gizi masakan rumahan (URT/berat & metode pengolahan) dan menyimpannya ke *Food Diary*.
- **Target Evaluasi:** 100% fungsi/rumus konversi valid, *task completion rate* ≥ 85%, kemudahan penggunaan ≥ 4,00/5,00, dan minat penggunaan berkelanjutan ≥ 4,20/5,00.

## Struktur di Dalam Folder Ini
- `docs/` — *Worksheet Design Thinking* dan rencana pengujian prototipe.
- `uiux/` — *wireframes*, *mockups*, dan *screenshots* layar desain.
- `app/` — disiapkan untuk pengembangan kode aplikasi setelah tahap desain dan uji berjalan.

> **Catatan Transparansi Penggunaan AI:** Sebagian draf struktur dokumentasi ini disusun dengan bantuan AI, kemudian diperiksa dan disesuaikan oleh tim sesuai *worksheet* proyek.
```[cite: 1]

Setelah `README.md` utama dan `uiux-porsipas-app/README.md` sama-sama tersimpan rapi di VS Code, kamu bisa langsung jalankan `git add .`, `git commit`, dan `git push -u origin main` dari folder `porsipas-app`.