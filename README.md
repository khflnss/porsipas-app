# PorsiPas — Aplikasi & Desain UI/UX

Repositori utama proyek **PorsiPas** (Technopreneur Kelompok 6 — FST Universitas Al Azhar Indonesia, 2026), aplikasi pendamping penakaran bahan pangan (timbangan biasa maupun konversi Ukuran Rumah Tangga/URT ke gram Berat Dapat Dimakan/BDD) dan perhitungan estimasi gizi masakan rumahan (energi, protein, lemak, karbohidrat, dan serat) berbasis database **TKPI**, target kalori **Mifflin-St Jeor**, panduan gizi seimbang **"Isi Piringku"**, serta **Food Diary**.

## Status Tahap Saat Ini
- **Tahap Aktif:** Perancangan desain UI/UX dan penyusunan rencana pengujian prototipe.
- **Tahap Berikutnya:** Pengujian prototipe pasca-UTS serta pengembangan kode aplikasi pada folder `app/`.

## Alur & Fitur Utama pada Desain
1. **Login & Register:** Masuk dan pendaftaran akun untuk menyimpan profil serta catatan harian.
2. **Profil & Target Kalori:** Perhitungan kebutuhan energi harian (BMR & TDEE) berdasarkan data pengguna dan tingkat aktivitas menggunakan persamaan **Mifflin-St Jeor**.
3. **Dashboard & Isi Piringku:** Ringkasan progres kalori harian dan visualisasi proporsi porsi gizi seimbang.
4. **Kalkulator Penakaran:** Input berat gram atau konversi URT ke gram/BDD serta pemilihan metode pengolahan untuk memperhitungkan perubahan bahan mentah dan matang berbasis **TKPI**.
5. **Kartu Detail Gizi:** Tampilan ringkasan otomatis energi (kkal), protein, lemak, karbohidrat, dan serat.
6. **Food Diary & Rencana Makan:** Pencatatan riwayat konsumsi harian serta rencana menu.

## Struktur Folder
- `uiux-porsipas-app/docs/` — *Worksheet Design Thinking* dan rencana pengujian prototipe (`rencana-uji-prototype.md`).
- `uiux-porsipas-app/uiux/` — *wireframes*, *mockups*, dan *screenshots* layar prototipe.
- `uiux-porsipas-app/app/` — disiapkan untuk kode aplikasi saat mulai masuk tahap *coding*.

## Tim Kelompok 6 — FST Universitas Al Azhar Indonesia (2026)
- **Informatika:** Danish Maula Hasbi (0102524010), Auliya Nissa Amanda Putri (0102524009)
- **Teknologi Pangan:** Laila Nur Hasanah (0105524007), Choirunissa Ramadhani Sidiq (0105524003)
- **Gizi:** Marsella Ayu Haryanti (0106524014), Sekar Lasya Syafira (0106524031)
- **Dosen Pengampu:** Ibu Ema Komalasari, S.TP., M.Si.
- **Dosen Pembimbing:** Dr. Ir. Winangsari Pradani, M.T.

> **Catatan Transparansi Penggunaan AI:** Sebagian draf struktur repositori dan teks dokumentasi disusun dengan bantuan AI, kemudian diperiksa dan disesuaikan oleh tim sesuai *worksheet* proyek.
```[cite: 1, 2, 13, 14, 15, 16, 18]

3. Setelah `Ctrl + S`, jalankan di terminal:

```powershell
cd "D:\GitHub Nissa\porsipas-app"
git add .
git commit -m "docs: populate README for PorsiPas"
git push -u origin main