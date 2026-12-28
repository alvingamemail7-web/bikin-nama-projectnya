# PRD Prototipe GamelanCode

Dokumen ini adalah acuan untuk membangun prototipe GamelanCode di Antigravity. Sumbernya esai "GamelanCode: Inovasi Pembelajaran Berpikir Komputasional Melalui Pemrograman Visual Berbasis Pola Karawitan Jawa bagi Siswa Sekolah Dasar".

Tanda **[Usulan]** berarti rincian tersebut tidak ada di esai. Tim boleh mengubahnya sebelum dijalankan. Saat pengerjaan, anggap semuanya sebagai keputusan final.

**Mode pengerjaan: sekali jalan.** Seluruh isi dokumen diselesaikan dalam satu sesi otonom, mengikuti aturan di bagian 9.

## 1. Ringkasan produk

GamelanCode adalah aplikasi web pembelajaran. Siswa menyusun blok instruksi untuk mengatur urutan, jeda, tempo, dan pengulangan tabuhan, menjalankannya pada simulasi gamelan, lalu membandingkan hasilnya dengan pola target.

- **Pengguna utama:** siswa kelas V SD.
- **Pengguna pendukung:** guru dan praktisi karawitan.
- **Tujuan belajar:** urutan, pengulangan, pengenalan pola, debugging, dan pengenalan karawitan.
- **Posisi:** pendamping guru dan pengrawit, bukan pengganti.

### Tujuan prototipe

Prototipe harus membuktikan bahwa alur ini benar-benar berjalan: susun blok → dengarkan → bandingkan → perbaiki. Efektivitas belajar belum diklaim di tahap ini.

### Di luar cakupan

- Pemukul otomatis, mikrokontroler, atau perangkat fisik apa pun. Cukup tampilkan satu layar rancangan konseptual berlabel "Belum dibangun".
- Akun, login, server, dan database.
- Papan peringkat, obrolan, atau fitur sosial.

## 2. Prinsip desain

1. **Learning by doing.** Setiap misi meminta siswa melakukan sesuatu, bukan hanya membaca.
2. **Human-in-the-loop.** Ada momen di mana aplikasi mengajak siswa bertanya atau menjelaskan kepada guru.
3. **Dual model.** Simulasi digital disambungkan ke latihan gamelan asli.
4. **Jalur disarankan, tidak dikunci.** Semua level dan editor bisa dibuka sejak awal.
5. **Jujur soal budaya.** Semua pola contoh diberi label **"Contoh, belum divalidasi praktisi karawitan"**. Bunyi simulasi diberi keterangan sebagai pendekatan, karena tiap perangkat gamelan punya laras sendiri.

## 3. Teknologi

| Bagian | Pilihan |
|---|---|
| Kerangka | Vite + React + TypeScript **[Usulan]** |
| Editor blok | Blockly (disebut di esai) |
| Eksekusi program | JS-Interpreter, terisolasi. Jangan pakai `eval` |
| Audio | Tone.js atau Web Audio API, bunyi sintesis **[Usulan]** |
| Penyimpanan | `localStorage` |
| Hosting | Vercel |

Pakai versi stabil terbaru dan kunci di `package.json`. Desain mobile-first (lebar 360 px ke atas), tetap rapi di laptop. Seluruh teks antarmuka berbahasa Indonesia.

## 4. Navigasi

Esai menyebut lima tab bawah, tetapi hanya menamai Editor, Misi, dan Output Gamelan. Dua tab lain di bawah ini **[Usulan]**.

| Tab | Isi |
|---|---|
| Beranda **[Usulan]** | Sapaan, progres, tombol lanjutkan misi, panduan guru |
| Misi | Enam level C1–C6, satu tampilan per level |
| Editor | Ruang kerja Blockly |
| Output Gamelan | Instrumen virtual, kontrol putar, perbandingan pola |
| Pustaka **[Usulan]** | Instrumen, bunyi, konteks budaya, karya tersimpan |

## 5. Alur pengguna

1. **Onboarding:** 3 layar singkat tentang fungsi tab.
2. **Tantangan awal:** siswa mencoba meniru pola target pendek di editor. Ada tombol **Lewati**. Tidak ada nilai atau tanda gagal. Setelah selesai, muncul ajakan "Yuk, bahas bersama gurumu".
3. **Misi:** siswa memilih level. Level berikutnya disarankan, semua tetap terbuka.
4. **Susun program** di Editor.
5. **Jalankan** di Output Gamelan. Blok yang sedang dibunyikan menyala.
6. **Evaluasi dan debug:** lihat bagian yang berbeda dari target, lalu perbaiki.
7. **Kreasi dan simpan:** beri judul, tulis ide singkat, simpan.
8. **Praktik langsung:** tampilkan lembar notasi karya untuk dicoba bersama guru atau pengrawit.

## 6. Spesifikasi fitur

### 6.1 Editor blok

| Blok | Parameter | Perilaku |
|---|---|---|
| Tabuh | instrumen (saron, kenong), nada (1, 2, 3, 5, 6) | Bunyikan nada, maju 1 ketukan |
| Jeda | jumlah ketukan (1–4) | Diam, maju sesuai jumlah |
| Atur tempo | lambat, sedang, cepat | Berlaku untuk blok sesudahnya |
| Gong | tanpa parameter | Berbunyi bersamaan dengan tabuhan sebelumnya, tidak menambah ketukan |
| Ulangi | 2–8 kali | Blok pengulangan bawaan Blockly |

Daftar instrumen, nada, laras sléndro, dan perilaku gong di atas **[Usulan]** dan harus dicek praktisi karawitan. Pisahkan semuanya ke berkas data agar mudah diubah.

Kebutuhan lain:

- Toolbox berwarna per kategori, teks blok besar.
- Tombol Jalankan, Berhenti, Langkah demi Langkah, Urungkan, dan Kosongkan (dengan konfirmasi).
- Workspace tersimpan otomatis.
- Hanya blok yang tersambung ke blok "Mulai" yang dijalankan.

### 6.2 Mesin eksekusi

Program diterjemahkan Blockly menjadi JavaScript, dijalankan di JS-Interpreter, dan menghasilkan daftar tabuhan berwaktu:

```ts
type TabuhEvent = {
  beat: number;                          // posisi ketukan, mulai 0
  instrument: "saron" | "kenong" | "gong";
  note: "1" | "2" | "3" | "5" | "6" | null;
  bpm: number;
  blockId: string;                       // untuk menyorot blok
};
```

Simulasi, penyorotan blok, dan penilaian semuanya membaca daftar ini. Batasi program maksimal 256 tabuhan dan beri batas langkah interpreter supaya aplikasi tidak macet.

### 6.3 Output Gamelan

- Bilah saron dan pencon kenong serta gong bergerak saat dibunyikan.
- Kontrol: putar, jeda, ulang, langkah demi langkah.
- Tombol **Dengarkan Target** dan **Dengarkan Punyaku**.
- Audio baru aktif setelah pengguna menekan tombol (aturan browser).

### 6.4 Evaluasi dan debugging

Bandingkan daftar tabuhan siswa dengan target berdasarkan `beat`, `instrument`, dan `note`. Tempo dinilai hanya pada misi yang memintanya.

- Tampilkan dua baris notasi: Target dan Punyaku.
- Tandai kotak pertama yang berbeda dengan ikon dan warna sekaligus.
- Pesan yang membantu, contoh: "Ketukan ke-3 belum sama. Coba periksa nadanya."
- Petunjuk bertahap: (1) posisi salah, (2) jenis salah, (3) contoh potongan blok. Jawaban penuh tidak diberikan.
- Hindari kata "gagal".

### 6.5 Misi C1–C6

Isi misi berikut **[Usulan]**. Nama fitur dan proses kognitifnya mengikuti esai.

| Level | Nama | Aktivitas | Selesai jika |
|---|---|---|---|
| C1 Mengingat | Kenali Gamelan | Dengar bunyi, tebak instrumennya | 4 dari 5 benar |
| C2 Memahami | Pahami Polanya | Lihat dan dengar pola, pilih penjelasan yang sesuai (mis. bagian mana yang diulang) | 3 soal benar |
| C3 Menerapkan | Susun Tabuhan | Susun blok sesuai pola target 4–8 ketukan | Cocok dengan target |
| C4 Menganalisis | Detektif Tabuhan | Program sudah berisi 1–2 kesalahan, temukan dan perbaiki | Cocok dengan target |
| C5 Mengevaluasi | Kurator Pola | Bandingkan dua program dengan kriteria (sesuai target, lebih ringkas, memakai ulangan) dan beri alasan | Pilihan dan alasan terisi |
| C6 Mencipta | Ciptakan Gendingmu | Buat pola sendiri, beri judul dan penjelasan | Ada minimal 8 ketukan, 1 blok Ulangi, 1 gong, dan penjelasan |

Simpan setiap misi sebagai data (`missions.ts` atau JSON): `id`, `level`, `instruksi`, `polaTarget`, `programAwal`, `petunjuk[]`, `kriteria`, `statusValidasi`.

### 6.6 Pustaka

- Kartu instrumen: nama, gambar ilustrasi, tombol bunyi, fungsi singkat.
- Konteks budaya, termasuk pengakuan UNESCO 2021 atas gamelan sebagai Warisan Budaya Takbenda.
- Setiap entri punya label status validasi.
- Teks budaya yang belum dicek praktisi ditulis sebagai draf. AI tidak boleh mengarang nama gending, sejarah, atau makna filosofis.

### 6.7 Panduan guru

Satu halaman berisi cara memulai, apa yang dibahas sebelum dan sesudah tantangan awal, pertanyaan pemantik tiap level, dan saran menghubungkan ke latihan gamelan asli.

### 6.8 Catatan uji coba **[Usulan]**

Rekam di perangkat: misi yang dibuka, jumlah percobaan, kesalahan yang diperbaiki, petunjuk yang dipakai, dan waktu. Identitas cukup kode siswa, tanpa nama. Sediakan tombol ekspor CSV di panduan guru.

Data ini mendukung sebagian indikator esai (ketepatan algoritma, debugging, keterlibatan). Pemahaman budaya, minat, dan kesesuaian materi tetap perlu tes atau lembar penilaian terpisah.

## 7. Tampilan **[Usulan]**

- Nuansa hangat: cokelat kayu, emas perunggu, krem, dengan satu aksen hijau.
- Motif batik tipis hanya sebagai hiasan, tidak mengganggu teks.
- Tombol minimal 44 px, huruf isi minimal 16 px.
- Status tidak boleh dibedakan lewat warna saja.

## 8. Struktur proyek **[Usulan]**

```
src/
  blocks/       definisi blok dan generator
  engine/       interpreter, daftar tabuhan, penilaian
  audio/        sintesis dan pemutar
  data/         misi, instrumen, teks budaya
  screens/      Beranda, Misi, Editor, Output, Pustaka
  components/
  storage/
```

## 9. Aturan pengerjaan otonom

### 9.1 Cara kerja

1. Baca seluruh dokumen, lalu tulis `PLAN.md` berisi strategi dan daftar tugas. Langsung lanjut tanpa menunggu persetujuan.
2. Kerjakan semua milestone di 9.3 secara berurutan sampai selesai.
3. Setelah tiap milestone, jalankan type check, test, dan build. Perbaiki sampai lolos, centang di `PLAN.md`, lalu lanjut.
4. Jangan berhenti untuk bertanya soal desain atau teknis. Ambil pilihan paling sederhana yang sesuai PRD dan catat di `DECISIONS.md`.
5. Kalau satu hal gagal setelah 3 pendekatan berbeda, pakai alternatif yang lebih sederhana, catat, lalu teruskan pekerjaan lain.
6. Kalau sesi terputus, baca `PLAN.md` dan lanjutkan dari item yang belum dicentang.

### 9.2 Batasan

- Jangan menambah fitur di luar PRD.
- Jangan mengarang materi karawitan. Teks yang belum pasti ditandai "Draf, belum divalidasi".
- Jangan menghapus atau mengubah berkas di luar folder proyek.
- Jangan deploy, membuat akun, atau meminta kunci API. Cukup siapkan proyek agar bisa di-deploy ke Vercel dan tulis langkahnya di `README.md`.

### 9.3 Milestone

| No | Pekerjaan | Lolos jika |
|---|---|---|
| 1 | Kerangka proyek dan lima tab | Semua tab bisa dibuka di layar 360 px |
| 2 | Blockly dan blok kustom | Blok bisa diseret dan tersimpan setelah refresh |
| 3 | Mesin eksekusi dan penilaian | Unit test ulangi, jeda, tempo, gong, dan perbandingan pola lolos |
| 4 | Audio, animasi, sorot blok | Urutan bunyi dan sorotan sesuai daftar tabuhan |
| 5 | Misi C3 dan C4 | Alur susun, dengar, bandingkan, perbaiki utuh |
| 6 | Misi C1, C2, C5, C6 | Keenam level bisa diselesaikan |
| 7 | Onboarding, tantangan awal, Pustaka, panduan guru | Tantangan bisa dilewati |
| 8 | Ekspor data, perapian, README | Build produksi berhasil |

### 9.4 Keputusan yang sudah ditetapkan

- Bangun dari nol. Jangan bergantung pada prototipe lama.
- Lima tab mengikuti bagian 4.
- Instrumen, nada, dan pola contoh mengikuti bagian 6, disimpan di berkas data agar mudah diganti setelah validasi.
- Bunyi memakai sintesis, tanpa rekaman atau aset berhak cipta.
- Ilustrasi instrumen memakai SVG sederhana buatan sendiri.

## 10. Definisi selesai

Pekerjaan belum selesai sebelum semua butir ini dicek di browser:

- [ ] Siswa bisa menyusun, menjalankan, dan memperbaiki program tanpa mengetik kode.
- [ ] Blok yang sedang dibunyikan tersorot.
- [ ] Perbedaan dengan pola target terlihat jelas.
- [ ] Keenam misi bisa dibuka bebas dan diselesaikan dari awal sampai akhir.
- [ ] Editor bisa diakses sejak awal.
- [ ] Label belum divalidasi muncul di setiap pola contoh.
- [ ] Karya tetap ada setelah aplikasi ditutup.
- [ ] Tidak ada data pribadi yang dikirim ke mana pun.
- [ ] Layar pemukul otomatis berlabel "Belum dibangun".
- [ ] Tidak ada error di console, tombol mati, atau halaman placeholder selain yang diminta PRD.
- [ ] Type check, test, dan build lolos.

Di akhir, tulis `REPORT.md`: hasil tiap butir di atas, cara menjalankan, dan keterbatasan yang masih ada. Jangan menandai lolos untuk hal yang tidak benar-benar diuji.
