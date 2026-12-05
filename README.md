# Katrol Nilai

Aplikasi web sederhana untuk guru yang ingin menaikkan (mengatrol) nilai siswa ke rentang tertentu dengan tetap adil:

- **Urutan peringkat tidak berubah.** Siswa yang nilainya lebih tinggi tetap lebih tinggi setelah dikatrol.
- **Nilai yang sama tetap sama.**
- **Nilai tidak pernah diturunkan.**

Buka aplikasinya di: **https://mangantara.github.io/katrol-nilai/**

Tidak perlu memasang apa pun. Cukup buka lewat browser di laptop atau HP.

## Masuk

Aplikasi ini memakai akses berbayar. Saat pertama kali membuka, masukkan **email yang dipakai saat membeli di Lynk**, lalu klik **Masuk**. Kalau baru saja membayar dan email belum dikenali, tunggu sekitar satu menit lalu coba lagi.

## Cara pakai

1. **Siapkan mapel.** Ketik nama mapel di kotak paling atas. Klik **+ Mapel baru** untuk menambah mapel lain (setiap mapel punya tab sendiri).
2. **Atur jumlah siswa.** Isi kotak *Jumlah siswa*, lalu klik **Atur**.
3. **Tempel nama dan nilai dari Excel.** Blok kolom nama dan nilai di Excel, salin (Ctrl+C), klik sel nama paling atas di aplikasi, lalu tempel (Ctrl+V).
   - Punya beberapa nilai (misalnya PH1, PH2, UTS)? Klik **+ Kolom nilai**, atau pakai menu *Tempel beserta judul kolom* agar judul kolom dari Excel ikut terbaca.
4. **Tentukan aturan katrol** di panel *Aturan katrol*:
   - **Satu rentang**: semua siswa dinaikkan ke rentang yang sama, misalnya nilai terendah 75 dan tertinggi 95.
   - **Beda per peringkat**: rentang dibuat per kelompok peringkat. Contoh: peringkat 1–5 menjadi 90–98, peringkat 6–15 menjadi 82–89, dan seterusnya. Kosongkan kolom "Sampai" untuk kelompok terakhir.
   - Pilih **Pembulatan**: bulat, 1 desimal, atau 2 desimal.
   - Hasil di tabel langsung berubah setiap kali angka diganti.
5. **Salin hasil ke Excel.** Klik **Salin hasil katrol** (atau **Salin kolom** untuk satu kolom saja), lalu tempel di Excel.

## Fitur lain

- **Tampilan tabel**: urutkan sesuai input, peringkat, atau rata-rata. Nilai asli dan nilai katrol bisa ditampilkan berdampingan atau selang-seling.
- **Aturan khusus per kolom**: satu kolom nilai bisa diberi aturan sendiri.
- **Pakai aturan dari mapel lain**: salin aturan dari satu mapel ke mapel lain, atau ke semua mapel sekaligus.
- **Duplikat mapel**: membuat mapel baru dengan aturan, kolom, dan nama siswa yang sama (nilai dikosongkan).
- **Undo / Redo** untuk membatalkan atau mengulang perubahan.
- **Pemisah desimal** koma (1,5) atau titik (1.5), menyesuaikan pengaturan Excel.

## Keamanan data

Semua nama dan nilai siswa **tersimpan otomatis di browser yang dipakai** dan tidak dikirim ke server mana pun. Yang dikirim hanya email untuk mengecek akses.

Karena datanya ada di browser, perhatikan hal berikut:

- Data tidak otomatis pindah ke perangkat atau browser lain.
- Menghapus riwayat atau data situs di browser akan ikut menghapus data nilai. Simpan hasil akhir di Excel.
