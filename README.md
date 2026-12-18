# PorsiPas — Dokumentasi UI/UX & Rencana Uji

Folder ini memuat dokumentasi perancangan desain UI/UX, rencana pengujian prototipe, aset/tangkapan layar desain, serta folder persiapan kode aplikasi untuk proyek **PorsiPas** (Technopreneur Kelompok 6 — FST Universitas Al Azhar Indonesia, 2026).

## Tautan & Dokumen
- **Mockup Desain (Figma):** https://www.figma.com/design/6LVOTHykw1EuZbUxb0ZTvR/PorsiPas?node-id=0-1&t=HcNZIMacpWRU7ckc-1
- **Prototipe Interaktif (Figma):** https://www.figma.com/proto/6LVOTHykw1EuZbUxb0ZTvR/PorsiPas?t=eGSRSE8K6Zq4edje-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&node-id=2007-88&starting-point-node-id=2007%3A72
- **Worksheet Design Thinking:** `docs/worksheet-dt.pdf`
- **Rencana Pengujian Prototipe:** `docs/rencana-uji-prototype.md`

## Rangkaian Layar & Alur Utama (Diselaraskan untuk Akses Cepat)
Dirancang sesimpel mungkin agar pengguna bisa langsung mengakses fitur inti tanpa hambatan, sembari tetap menyediakan opsi akun untuk menyimpan riwayat jangka panjang:
1. **Login / Register** (akses cepat dan opsional sesuai kebutuhan penyimpanan profil/riwayat)
2. **Profil & Target Kalori** (input data dasar & tingkat aktivitas untuk menghitung kebutuhan energi harian berbasis **Mifflin-St Jeor**)
3. **Beranda & Isi Piringku** (ringkasan progres kalori harian, visualisasi proporsi porsi **Isi Piringku**, dan aksi cepat ke penakaran/pencatatan)
4. **Kalkulator Penakaran** (input berat gram atau konversi URT ke gram/BDD serta metode pengolahan berbasis **TKPI**)
5. **Kartu Detail Gizi** (ringkasan energi, protein, lemak, karbohidrat, dan serat dengan aksi simpan cepat)
6. **Food Diary & Rencana Makan** (catatan konsumsi harian dan rencana menu)

## Ringkasan Rencana Uji Prototipe
- **Partisipan:** Minimal 15–20 pengguna mewakili pelajar/mahasiswa, pekerja, dan ibu rumah tangga/orang tua.
- **Skenario Utama:** Menyiapkan profil/target kalori (**Mifflin-St Jeor**), menakar bahan/masakan (URT/gram BDD & metode pengolahan berbasis **TKPI**), melihat rincian gizi, dan menyimpannya ke *Food Diary*.
- **Target Evaluasi:** 100% fungsi/rumus konversi valid, *task completion rate* ≥ 85%, kemudahan penggunaan ≥ 4,00/5,00, dan minat penggunaan berkelanjutan ≥ 4,20/5,00.

## Struktur di Dalam Folder Ini
- `docs/` — *Worksheet Design Thinking* dan rencana pengujian prototipe.
- `uiux/` — *wireframes*, *mockups*, dan *screenshots* layar desain.
- `app/` — disiapkan untuk pengembangan kode aplikasi setelah tahap desain dan uji berjalan.