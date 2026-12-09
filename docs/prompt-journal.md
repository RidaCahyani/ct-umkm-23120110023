# AI Prompt Journal

**Minggu:** sepanjang proyek, dari kickoff sampai PAS · **Dinilai di:** PTS, kriteria *AI Prompt Journal* (30 poin) dan PAS, kriteria *AI Prompt Journal lanjutan* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Evaluation**, ditambah pilar apa pun yang sedang kamu kerjakan saat bertanya ke AI. AI boleh dipakai sebebasnya. Nilaimu datang dari **menemukan dan membuktikan** kesalahannya, bukan dari seberapa sering kamu bertanya.

## 1. Yang harus ada

**Sampai PTS (rilis `v-pts`)**

- [ ] **Minimal 5 entri**, termasuk **minimal 3 kesalahan AI** yang ditemukan dan dikoreksi dengan bukti (aturannya di bawah).

**Sampai PAS (rilis `v-pas`)**

- [ ] **Minimal 3 entri baru** setelah rilis `v-pts`, termasuk **minimal 1 kesalahan AI baru** yang ditemukan dan dikoreksi dengan bukti.

**Setiap entri** memuat tujuh bagian ini, dengan urutan ini: **Tanggal · Tujuan · Prompt · Ringkasan jawaban AI · Penilaian saya · Koreksi & alasan · Pilar CT.**

**Satu entri dihitung sebagai "kesalahan AI dikoreksi"** kalau memenuhi ketiganya:

1. Penilaian saya: `salah` atau `kurang`.
2. Koreksi & alasan menulis **jawaban yang benar** dan **bukti pemeriksaan** yang bisa diulang orang lain: output kode yang kamu jalankan, kode baris data dari `01` (misalnya T05), uji tangan, atau jawaban narasumber.
3. Koreksi itu **dipakai**: sebut file atau commit tempat hasil koreksinya ada.

Penilaian `salah` atau `kurang` tanpa bukti tidak dihitung sebagai kesalahan AI. Dosen boleh menanyakan entri mana pun saat tanya jawab PAS, jadi tulis hanya yang benar-benar kamu alami dan pahami.

Anjuran (tidak dinilai sebagai minimum): sebarkan entri PTS ke minimal 3 pilar CT berbeda, supaya AI dipakai di setiap tahap blueprint, bukan hanya untuk kode.

## 2. Cara mengerjakan

1. **Tulis entri saat itu juga**, bukan di akhir minggu. Prompt dan jawabannya cepat terlupa.
2. **Salin prompt persis** seperti yang kamu kirim. Sebut nama tool AI-nya di awal. Prompt yang sangat panjang boleh dipotong dengan `[...]`, asal bagian pentingnya tetap ada.
3. **Ringkas jawaban AI** dengan kalimatmu sendiri, maksimal 5 kalimat. Kode boleh ditempel kalau pendek.
4. **Periksa sebelum menilai.** Jalankan kodenya, hitung ulang dari datamu, atau telusuri pseudocode-nya dengan satu contoh. Jangan menilai `benar` hanya karena jawabannya terdengar meyakinkan.
5. **Pilih satu pilar CT** yang paling dilatih di entri itu: Decomposition, Pattern Recognition, Abstraction, Algorithm Design, atau Evaluation.
6. Isi tabel rekap di bagian 5 setiap kali menambah entri.

Kesalahan AI yang sering ditemukan mahasiswa:

- Salah menghitung dari tabel yang ditempel ("7 dari 20", padahal 5).
- Mengarang jawaban narasumber atau data yang terdengar masuk akal.
- Flowchart dengan keputusan yang hanya punya satu cabang, atau cabang tanpa label.
- Memakai nama atribut yang tidak ada di model datamu.
- Kode yang lulus untuk contoh biasa tetapi gagal di kasus tepi: input kosong, data dihapus, hari libur.
- Menyebut sumber atau angka statistik yang tidak bisa dicek.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini adalah satu entri fase PTS. Kesalahan AI-nya halus: kodenya berjalan tanpa error dan lulus untuk contoh biasa.

### J03 · Nomor tiket otomatis untuk FW1

**Tanggal:** `<tanggal sesi kerja>`, minggu PTS−1

**Tujuan:** Mendapatkan cara membuat nomor tiket berikutnya untuk FW1, lalu menuliskannya di pseudocode FW1.

**Prompt:**

> (tool AI: `<nama tool>`) Saya membuat aplikasi tiket servis jam untuk kios kecil. Data tiket disimpan di localStorage sebagai array objek dengan atribut noTiket, panggilan, ciriJam. Buatkan fungsi JavaScript buatNoTiket(daftarTiket) yang menghasilkan nomor tiket berikutnya dengan format D-001, D-002, dan seterusnya. Nomor tiket tidak boleh dipakai ulang.

**Ringkasan jawaban AI:** AI memberi fungsi yang mengambil panjang daftar tiket, menambah 1, lalu menambahkan nol di depan. Menurut AI, nomornya "selalu bertambah sehingga tidak akan dipakai ulang".

```js
function buatNoTiket(daftarTiket) {
  const urut = daftarTiket.length + 1;
  return "D-" + String(urut).padStart(3, "0");
}
```

**Penilaian saya:** salah

**Koreksi & alasan:**

Nomor hanya bertambah selama tidak ada tiket yang dihapus. Saya menyalin fungsi dari AI ke file `uji-tiket.js`, menambahkan tiga baris di bawah ini (satu tiket dihapus), lalu menjalankan `node uji-tiket.js`:

```js
let daftar = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];
daftar = daftar.filter((t) => t.noTiket !== "D-002"); // D-002 dihapus (salah input)
console.log(buatNoTiket(daftar)); // nomor baru
```

Output: `D-003`. Nomor itu sudah dipakai jam lain. Di kios, label kertas D-003 masih terikat di jam lama, jadi dua jam berlabel sama: persis masalah jam tertukar di pola P3.

Ada dua cara memperbaiki, dan masing-masing sendirian masih bolong:

- "Nomor terbesar di data + 1": kalau tiket terakhir (D-003) yang dihapus, nomor D-003 keluar lagi.
- Penghitung `nomorTerakhir` yang hanya naik: kalau cadangan JSON diimpor di HP lain, penghitung di HP itu masih 0, jadi nomor D-001 keluar lagi padahal sudah ada di data.

Koreksinya memakai keduanya: nomor baru = yang terbesar di antara `nomorTerakhir` dan nomor di data, ditambah 1. `nomorTerakhir` disimpan di koleksi data yang sama (misalnya koleksi `pengaturan`), supaya ikut terekspor. Saya menjalankan `node koreksi-tiket.js`:

```js
const assert = require("node:assert");

// Versi koreksi: lanjut dari yang terbesar di antara penghitung dan nomor yang ada di data
function nomorDari(noTiket) {
  return Number(noTiket.slice(2)); // "D-017" menjadi 17
}

function buatNoTiket(daftarTiket, nomorTerakhir) {
  let terbesar = nomorTerakhir;
  for (const t of daftarTiket) {
    terbesar = Math.max(terbesar, nomorDari(t.noTiket));
  }
  const urut = terbesar + 1;
  return { noTiket: "D-" + String(urut).padStart(3, "0"), nomorTerakhir: urut };
}

const tiga = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];

// 1. D-002 dihapus
let daftar = tiga.filter((t) => t.noTiket !== "D-002");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 2. Tiket terakhir (D-003) dihapus: nomor D-003 tidak boleh keluar lagi
daftar = tiga.filter((t) => t.noTiket !== "D-003");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 3. Cadangan diimpor di HP lain: penghitung di HP itu masih 0
assert.strictEqual(buatNoTiket(tiga, 0).noTiket, "D-004");

// 4. Lewat 999
assert.strictEqual(buatNoTiket([{ noTiket: "D-999" }], 999).noTiket, "D-1000");
assert.strictEqual(buatNoTiket([{ noTiket: "D-1000" }], 0).noTiket, "D-1001");

console.log("semua uji lulus");
```

Output: `semua uji lulus`. Keempat uji mewakili hapus di tengah, hapus tiket terakhir, impor di HP lain, dan nomor di atas 999. Koreksi ini dipakai di pseudocode FW1 (`04-algorithm.md`) dan menjadi kasus uji U01 di `05-testing.md`.

**Pilar CT:** Evaluation

## 4. Cek sebelum commit

- [ ] Setiap entri punya ketujuh bagian, dengan prompt yang disalin persis.
- [ ] Setiap penilaian `salah` atau `kurang` punya bukti pemeriksaan yang bisa diulang dan menyebut file atau commit tempat koreksinya dipakai.
- [ ] Tabel rekap sesuai dengan isi entri.
- [ ] Menjelang PTS: minimal 5 entri, termasuk 3 kesalahan AI dikoreksi. Menjelang PAS: minimal 3 entri baru, termasuk 1 kesalahan AI baru.

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### Rekap

| Fase | Jumlah entri | Kesalahan AI dikoreksi (kode entri) | Pilar CT yang tercakup |
|---|---|---|---|
| PTS | `5` | `J01, J03, J04, J05` | `Evaluation, Decomposition, Abstraction, Algorithm Design` |
| PAS | `<isi>` | `<isi>` | `<isi>` |

### Fase PTS

Salin blok di bawah ini untuk setiap entri. Nomori berurutan (J01, J02, dan seterusnya) dan lanjutkan nomornya di fase PAS.

#### J01 · `Format data lapangan N3 dan aturan privasi`

**Tanggal:** `22 November 2026`, minggu `PTS-4`

**Tujuan:** `Merapikan transkrip wawancara pelanggan laundry (N3) ke dalam format tabel 5.3A untuk file 01 data lapangan.docx.`

**Prompt:**

> (tool AI: `DeepSeek`) `Tolong buatkan rangkuman dan format tabel 5.3A (Narasumber) berdasarkan transkrip wawancara pelanggan laundry. Masukkan juga kutipan langsungnya. saya terakhir menitipkan cucian pada hari rabu 18 November 2026, karena ga punya nomor owner nya jadi saya langsung dateng[...]`

**Ringkasan jawaban AI:** `AI membuat tabel 5 pertanyaan dan jawaban ringkas dengan baik. Namun, AI mencantumkan nama asli pada bagian Peran. Pada bagian kutipan langsung, AI menyalin persis kalimat "Aduh klo express kyknya sekitar desember 2025 atau Januari 2026 [...]" tanpa menyaring informasi sensitif.`

**Penilaian saya:** `Salah (melanggar aturan privasi)`

**Koreksi & alasan:** `Saya mengoreksi output AI karena berdasarkan panduan 01 data lapangan, bagian 2.3 (Izin dan privasi) repo bersifat publik dan dilarang mencantumkan nama pribadi maupun data sensitif. AI gagal menerapkan aturan ini. maka koreksi yang saya lakukan: Mengganti nama narasumber menjadi kode N3, Mengubah kutipan langsung yang menyebutkan duka cita menjadi kutipan netral yang berfokus pada layanan: "Beneran sesuai sih misal hari ini nyerahinnya, besok sudah bisa diambil." Menghapus alasan sensitif dan menggantinya dengan "kebutuhan mendesak keluarga" pada tabel jawaban. Bukti: Hasil koreksi ini dipakai pada file 01-data-lapangan.md bagian 5.3A (N3) yang sudah di-commit ke GitHub`

**Pilar CT:** `Evaluation`

#### J02 · `Mengevaluasi pertanyaan untuk pemilik`

**Tanggal:** `24 November 2026`, minggu `PTS-3`

**Tujuan:** `Memeriksa lima pertanyaan wawancara pemilik terhadap Mom Test dan masalah utama`

**Prompt:**

> (tool AI: `Claude`) `dari pertanyaan di bawah ini, apakah sesuai dengan aturan the mom test dan masalah utama [...]`

**Ringkasan jawaban AI:** `AI menilai nomor 1 sesuai dan nomor 2-5 perlu diperbaiki. Kesalahannya antara lain pertanyaan ya/tidak ("pernah nggak...?"), menanyakan kebiasaan ("biasanyaa..") dan kalimat yang menggiring. AI memberi versi perbaikan untuk tiap nomor`

**Penilaian saya:** `benar`

**Koreksi & alasan:** `Tidak ada kesalahan AI. Saya memeriksa setiap penilaian terhadap aturan di panduan 01, lalu memakai versi perbaikan ("Kapan terakhir...?") untuk wawancara pemilik dipakai di docs/01-data-lapangan.md (N1)`

**Pilar CT:** `Evaluation`

#### J03 · `Koreksi Root Node dan Penomoran Pohon Masalah`

**Tanggal:** `5 Desember 2026`, minggu `PTS-03`

**Tujuan:** `Membuat kode Mermaid untuk Pohon Masalah di 02-decomposition.md berdasarkan masalah utama dan Fitur Wajib (FW) kasus Laundry Kiloan.`

**Prompt:**

> (tool AI: `DeepSeek`) `coba buatin versi R, A, A1, B, C gitu" melanjutan dari prompt sebelumnya: "buatkan pohon masalah untuk use case Laundry Kiloan. Akar masalahnya: Pelanggan laundry terus menanyakan status cucian lewat chat dan telepon[...]`

**Ringkasan jawaban AI:** `AI memberikan kode Mermaid dengan penomoran berjenjang R, A, B, C (level 1) dan A1, A11 (level 2). AI memetakan Fitur Wajib (FW1, FW2, FW3) ke dalam node yang sesuai dengan alur kerja. AI juga menyarankan untuk mengecek sintaks kodenya di mermaid.live`

**Penilaian saya:** `kurang`

**Koreksi & alasan:** `AI awalnya memberikan Root node yang terlalu umum dan hanya berfokus pada kerugian pelanggan, padahal berdasarkan kasus No.2 di bank kasus letak masalah utamanya adalah pemilik laundry yang kehilangan waktu karena harus terus membalas chat. Saya mengoreksi Root node menjadi: "pelanggan laundry terus menanyakan status cucian lewat chat dan telepon, sehingga pemilik kehilangan waktu kerja untuk membalasnya, terutama di pagi dan siang hari saat banyak cucian jatuh tempo. selain itu, AI juga sempat memberi saran struktur penomoran kurang rapi, jadi saya mengoreksinya dengan menggunakan format R, A, B, C, A1, A11 agar hierarki level 1, 2 dan 3 terlihat jelas dan memenuhi syarat penilaian dosen. dipakai di Kode Mermaid yang sudah dikoreksi menggunakan kalimat Root baru sekarang digunakan di 02-decomposition.md bagian 5.2 dan diperkuat dengan tabel bukti wawancara N1, N2, N3 di bagian 5.3 `

**Pilar CT:** `Decomposition`

#### J04 · `Penyederhanaan model data ERD dan abstraksi data`

**Tanggal:** `7 Desember 2026`, minggu `PTS-2`

**Tujuan:** `Mendapatkan rancangan model data (ERD) dan daftar data yang diabaikan untuk bagian 5.2 dan 5.3 di file 03 - Pattern & Abstraction.docx pada kasus Laundry Kiloan`

**Prompt:**

> (tool AI: `DeepSeek`) `nah sekarang saya sudah berhasil menyelesaikan kedua, selanjutnya tahap ketiga pada dokumen di atas, jadi bantu saya mengerjakannya 5.2 dan 5.3 dengan benar sesuai dengan apa yang dimaksud cara mengerjakan di file 03-pattern abstraction`

**Ringkasan jawaban AI:** `AI memberikan rancangan tabel model data untuk aplikasi Laundry. AI awalnya menyarankan penggunaan 3 entitas terpisah (PELANGGAN, PESANAN, LAYANAN) agar dianggap "lebih profesional". AI juga memberikan daftar panjang untuk bagian 5.3 yang mencakup detail fisik pakaian dan riwayat pelanggan.`

**Penilaian saya:** `kurang`

**Koreksi & alasan:** `Saran yang diberikan AI melanggar prinsip abstraction karena membuat entitas PELANGGAN terpisah yang tidak dibutuhkan, maka saya mengecek ulang kembali ke 3 fitur wajib dan data wawancara. Tidak ada fitur pelacakan poin sehingga data pelanggan cukup ditulis langsung di dalam tabel ORDER (sebagai namaPelanggan dan noWa). Saya juga mengoreksi model data menjadi 2 entitas saja yaitu ORDER dan LAYANAN, lalu menyederhanakan daftar di 5.3 agar fokus pada hal yang benar-benar tidak dibaca oleh FW, seperti membuang detail warna pakaian (karena harga dihitung berdasarkan berat beratKg). dipakai di aturan 03-pattern-abstraction.md hal 1 menyebutkan "Minimal 2 entitas." koreksi model 2 tabel ini dipakai di 03-pattern-abstraction.md bagian 5.2 dan 5.3`

**Pilar CT:** `Abstraction`

#### J05 · `Koreksi label cabang flowchart dan kasus tepi FW2`

**Tanggal:** `8 Desember 2026`, minggu `PTS-1`

**Tujuan:** `Mendapatkan flowchart mermaid untuk fitur hitung biaya (FW2) guna melengkapi 04-algorithm.md`

**Prompt:**

> (tool AI: `DeepSeek`) `Tolong buatkan kode Mermaid flowchart untuk fitur hitung biaya laundry (FW2). Inputnya beratKg dan kodeLayanan (REG/EXP). Kalau EXP tambah 10000/kg. Outputnya totalHarga.`

**Ringkasan jawaban AI:** `AI memberikan kode mermaid dengan struktur node yang benar (Mulai, keputusan, perhitungan, selesai) namun, pada belah ketupat keputusan AI tidak ada mencantumkan label "YA" dan "TIDAK" pada cabang panahnya. Maka AI juga tidak membuat validasi untuk input beratKg yang kurang dari atau sama dengan nol`

**Penilaian saya:** `kurang`

**Koreksi & alasan:** `di 04-algorithm.md bagian 2.2 mewajibkan setiap keputusan memiliki 2 cabang berlabel "YA" dan "TIDAK" agar tidak ada bug yang tersembunyi. Saya melakukan pengoreksian kode dengan menambahkan D1 -- "YA" --> ... dan D1 -- "TIDAK" --> ... Saya juga menambahkan node keputusan yaitu beratKg <= 0? sebagai kasus tepi (k1) karena berat tidak mungkin negatif, dipakai kode mermaid yang sudah dikoreksi di 04-algorithm.md bagian FW2`

**Pilar CT:** `Algorithm Design`

### Fase PAS

Entri setelah rilis `v-pts` ditulis di sini, dengan format yang sama.
