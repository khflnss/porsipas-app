# PorsiPas — UI/UX & Aplikasi

Perancangan desain UI/UX serta pengembangan awal aplikasi **PorsiPas**, yaitu aplikasi pendamping penakaran bahan pangan (timbangan biasa maupun konversi Ukuran Rumah Tangga/URT ke gram Berat Dapat Dimakan/BDD) dan perhitungan estimasi gizi masakan rumahan (energi, protein, lemak, karbohidrat, dan serat) berbasis database **TKPI**, dilengkapi target kalori **Mifflin-St Jeor**, panduan gizi seimbang **"Isi Piringku"**, dan **Food Diary**.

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

## Rencana Uji Singkat
- **Partisipan:** Minimal 15–20 pengguna mewakili mahasiswa/pelajar, pekerja, dan ibu rumah tangga/orang tua.
- **Skenario Utama:** (1) Membuat profil dan menghitung kebutuhan kalori harian (Mifflin-St Jeor), serta (2) menghitung gizi masakan rumahan dengan konversi URT/berat bahan dan menyimpannya ke *Food Diary*.
- **Target Evaluasi:** *Task completion rate* ≥ 85%, skor kemudahan tampilan ≥ 4,00/5,00, dan minat penggunaan ≥ 4,20/5,00.

## Struktur Repositori
- `docs/` — *Worksheet Design Thinking* (`worksheet-dt.pdf`) dan catatan rencana uji (`rencana-uji-prototype.md`).
- `uiux/` — *wireframes*, *mockups*, dan *screenshots* layar aplikasi.
- `app/` — disiapkan untuk kode aplikasi saat mulai masuk tahap *coding*.