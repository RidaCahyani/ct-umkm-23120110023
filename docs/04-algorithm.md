# 04 · Algorithm Design: Flowchart dan Pseudocode per Fitur Wajib

**Minggu:** PTS−1 · **Dinilai di:** PTS, kriteria *Algorithm (flowchart + pseudocode)* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Algorithm Design.** Setiap Fitur Wajib ditulis sebagai langkah yang cukup kaku untuk diterjemahkan ke kode, dan cukup jelas untuk dibaca pemilik UMKM. Bagian kasus tepi melatih **Evaluation**: kamu mencari di mana algoritmamu bisa salah sebelum kodenya ada.

## 1. Yang harus ada

Untuk **setiap** Fitur Wajib (FW1, FW2, dan seterusnya, sama dengan README bagian 5), ada empat bagian:

- [ ] **Input dan output**: data apa yang masuk (nama atribut dari `03`) dan apa yang keluar, termasuk pesan galat.
- [ ] **1 flowchart Mermaid** dengan node `Mulai` dan `Selesai`, dan **minimal 1 keputusan** (belah ketupat) yang punya **tepat 2 cabang berlabel** (misalnya `Ya` dan `Tidak`).
- [ ] **Pseudocode** yang memakai **nama atribut yang sama persis** dengan model data di `03`.
- [ ] **Minimal 1 kasus tepi**, dengan hasil yang diharapkan.

Ditambah satu bagian untuk seluruh file:

- [ ] **1 uji tangan** untuk FW yang paling rumit: satu contoh input yang kamu jalankan sendiri baris demi baris sampai keluar output.

## 2. Cara mengerjakan

### 2.1 Aturan pseudocode

- Kata kunci: `JIKA ... MAKA ... SELAIN ITU`, `UNTUK SETIAP ... DALAM ...`, `SELAMA`, `KEMBALIKAN`. Nama proses ditulis `NAMA_PROSES(input)`.
- Satu langkah satu baris. Isi blok ditulis menjorok.
- Tidak ada kata yang tidak bisa diprogram: "secukupnya", "segera", "biasanya", "kalau perlu".
- Angka aturan ditulis jelas, dan asalnya ada di `03` (misalnya `estimasiHari` dari pola P2).

### 2.2 Aturan flowchart

- Oval untuk mulai dan selesai: `S(["Mulai"])`. Kotak untuk langkah: `A["Hitung total"]`. Belah ketupat untuk keputusan: `D{"Stok kurang dari 5?"}`.
- Setiap keputusan punya tepat 2 cabang berlabel: `D -- "Ya" --> ...` dan `D -- "Tidak" --> ...`. Cabang tanpa label adalah tempat bug bersembunyi.
- Perulangan digambar sebagai panah yang kembali ke keputusan sebelumnya.
- Label selalu diberi tanda kutip, dan jangan memakai `end` sebagai ID node.

### 2.3 Mencari kasus tepi

Bug paling sering muncul di batas, bukan di tengah. Tanyakan untuk setiap input:

- Bagaimana kalau kosong, nol, atau negatif?
- Bagaimana kalau tepat di batas aturan, dan satu langkah di luar batas?
- Bagaimana kalau datanya sangat banyak atau sangat besar?
- Bagaimana kalau ada dua pilihan sekaligus, atau data yang sama dimasukkan dua kali?
- Bagaimana kalau hasilnya jatuh di hari libur atau jam tutup?

Kasus tepi di sini menjadi bahan kasus uji di `05-testing.md`.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini hanya menunjukkan **satu** fitur (FW2), dan FW2 juga dipilih untuk uji tangan karena paling rumit. File milikmu memuat empat bagian untuk **setiap** FW, ditambah satu uji tangan.

### FW2 · Janji ambil otomatis

**Input:** `tglMasuk` (tanggal), `kodePekerjaan` (daftar kode), tabel `JENIS_PEKERJAAN` (`kode`, `estimasiHari`).
**Output:** `janjiAmbil` (tanggal), atau pesan galat. Kios tutup hari Minggu, jadi lama pengerjaan dihitung dalam hari kerja.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca tglMasuk dan kodePekerjaan"]
    I --> D1{"kodePekerjaan kosong?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Pilih minimal satu pekerjaan"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> L0["lama ← 0"]
    L0 --> D2{"Masih ada kode yang belum dicek?"}
    D2 -- "Ya" --> D3{"Kode ada di JENIS_PEKERJAAN?"}
    D3 -- "Tidak" --> E2["Tampilkan galat: Pekerjaan tidak dikenal"]
    E2 --> X
    D3 -- "Ya" --> M["lama ← MAKS(lama, estimasiHari)"]
    M --> D2
    D2 -- "Tidak" --> J0["janjiAmbil ← tglMasuk; sisa ← lama"]
    J0 --> D4{"sisa > 0?"}
    D4 -- "Ya" --> J1["janjiAmbil ← janjiAmbil + 1 hari"]
    J1 --> D5{"janjiAmbil hari Minggu?"}
    D5 -- "Ya" --> D4
    D5 -- "Tidak" --> J2["sisa ← sisa - 1"]
    J2 --> D4
    D4 -- "Tidak" --> O["Tampilkan janjiAmbil"]
    O --> X
```

**Pseudocode**

```text
HITUNG_JANJI_AMBIL(tglMasuk, kodePekerjaan, JENIS_PEKERJAAN)
  JIKA kodePekerjaan kosong MAKA
    KEMBALIKAN galat "Pilih minimal satu pekerjaan"
  lama ← 0
  UNTUK SETIAP kode DALAM kodePekerjaan
    JIKA kode tidak ada di JENIS_PEKERJAAN MAKA
      KEMBALIKAN galat "Pekerjaan tidak dikenal: " + kode
    lama ← MAKS(lama, JENIS_PEKERJAAN[kode].estimasiHari)
  janjiAmbil ← tglMasuk
  sisa ← lama
  SELAMA sisa > 0
    janjiAmbil ← janjiAmbil + 1 hari
    JIKA janjiAmbil bukan hari Minggu MAKA
      sisa ← sisa - 1
  KEMBALIKAN janjiAmbil
```

`MAKS`, bukan jumlah: jam T11 (mesin dan kaca) selesai dalam 4 hari kerja, sama dengan lama mesin saja. Cek ke data `01`: dengan aturan ini, 20 dari 20 tiket contoh selesai paling lambat pada janji ambilnya.

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `kodePekerjaan` kosong | Galat "Pilih minimal satu pekerjaan"; tiket tidak disimpan | FW1: setiap tiket memuat pekerjaan |
| K2 | Masuk Sabtu, pekerjaan `KCA` (1 hari) | `janjiAmbil` = Senin, Minggu dilewati | Kios tutup Minggu (`01`) |
| K3 | Pekerjaan `MSN` dan `KCA` sekaligus | `lama` = 4, bukan 5 | Pola P2 dan tiket T11 |

**Uji tangan (FW2, fitur paling rumit):** masuk Rabu, `kodePekerjaan` = `["MSN", "KCA"]`

| Langkah | `lama` | `janjiAmbil` | `sisa` |
|---|---|---|---|
| Kode `MSN`: MAKS(0, 4) | 4 | | |
| Kode `KCA`: MAKS(4, 1) | 4 | | |
| Mulai hitung hari | 4 | Rabu | 4 |
| +1 hari | 4 | Kamis | 3 |
| +1 hari | 4 | Jumat | 2 |
| +1 hari | 4 | Sabtu | 1 |
| +1 hari, Minggu dilewati | 4 | Minggu | 1 |
| +1 hari | 4 | Senin | 0 |

Output: `janjiAmbil` = **Senin**.

## 4. Cek sebelum commit

- [ ] Setiap FW di README punya bagian di file ini.
- [ ] Setiap flowchart punya Mulai, Selesai, dan keputusan dengan dua cabang berlabel, serta tampil sebagai gambar di github.com.
- [ ] Nama atribut di pseudocode sama persis dengan model data di `03`.
- [ ] Setiap FW punya minimal 1 kasus tepi, dan ada 1 uji tangan untuk FW paling rumit yang sudah kujalankan sendiri.
- [ ] Langkah dan keputusan di flowchart sama dengan pseudocode-nya (cek diri, supaya kode nanti tidak bingung mengikuti yang mana).

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

Salin blok FW di bawah ini sekali untuk setiap FW. Nomori kasus tepi berurutan di seluruh file (K1, K2, dan seterusnya). Uji tangan ditulis sekali saja, di bagian paling bawah.

### FW1 · `Input Order`

**Input:** `namaPelanggan (teks), noWa (teks), beratKg (angka), kodeLayanan (teks), tglMasuk (tanggal)`
**Output:** `Objek ORDER baru yang tersimpan (dengan kodeOrder otomatis dan status awal "diterima") atau pesan galat`

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> A["Baca namaPelanggan, noWa, beratKg, kodeLayanan, tglMasuk"]
    A --> D1{"namaPelanggan kosong ATAU beratKg <= 0?"}
    D1 -- "YA" --> E1["Tampilkan galat: Data tidak valid"]
    E1 --> Z(["Selesai"])
    D1 -- "TIDAK" --> B["Buat kodeOrder otomatis"]
    B --> C1["Ambil estimasiHari dari LAYANAN"]
    C1 --> C2["Hitung janjiSelesai = tglMasuk + estimasiHari"]
    C2 --> C3["Hitung totalHarga dengan FW2"]
    C3 --> C["Simpan data (termasuk janjiSelesai & totalHarga) dengan status 'diterima'"]
    C --> F["Tampilkan pesan: Order berhasil dibuat"]
    F --> Z
```

**Pseudocode**

```text
INPUT_ORDER(namaPelanggan, noWa, beratKg, kodeLayanan, tglMasuk)
  JIKA namaPelanggan == "" ATAU beratKg <= 0 MAKA
    KEMBALIKAN galat "Data tidak valid"
  
  kodeOrder <- BUAT_KODE_OTOMATIS()
  status <- "diterima"

  layanan <- CARI_LAYANAN_DI_DATABASE(kodeLayanan)

  janjiSelesai <- tglMasuk + layanan.estimasiHari

  totalHarga <- HITUNG_BIAYA(beratKg, kodeLayanan)

  SIMPAN_KE_DATABASE(kodeOrder, namaPelanggan, noWa, beratKg, kodeLayanan, tglMasuk, janjiSelesai, status, totalHarga)

  KEMBALIKAN "Order berhasil dibuat dengan kode: " + kodeOrder
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `namaPelanggan dikosongkan` | `Muncul galat "Data tidak valid"; data tidak disimpan` | `FW1: form input wajib diisi` |
| K2 | `beratKg diisi 0 atau minus` | `Muncul galat "Data tidak valid"` | `FW2: perhitungan butuh berat > 0` |

### FW2 · `harga per kg + layanan express`

**Input:** `beratKg (angka), kodeLayanan (teks)`
**Output:** `totalHarga (angka) atau pesan galat`

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> A["Baca beratKg dan kodeLayanan"]
    A --> D1{"beratKg <= 0?"}
    D1 -- "YA" --> E1["Tampilkan galat: Berat harus lebih dari 0"]
    E1 --> Z(["Selesai"])
    D1 -- "TIDAK" --> B["Ambil tarifPerKg dari tabel LAYANAN berdasarkan kodeLayanan"]
    B --> C["totalHarga = beratKg * tarifPerKg"]
    C --> F["Kembalikan totalHarga"]
    F --> Z
```

**Pseudocode**

```text
HITUNG_BIAYA(beratKg, kodeLayanan)
  JIKA beratKg <= 0 MAKA
    KEMBALIKAN galat "Berat tidak valid"
  
  JIKA kodeLayanan == "" MAKA
    kodeLayanan <- "REG"  // Standarisasi jika kosong (sesuai K3)

  layanan <- CARI_LAYANAN_DI_DATABASE(kodeLayanan)

  JIKA layanan == NULL MAKA
    KEMBALIKAN galat "Layanan tidak ditemukan"

  totalHarga <- beratKg * layanan.tarifPerKg

  KEMBALIKAN totalHarga
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K3 | `kodeLayanan tidak diisi (kosong)` | `Dianggap layanan reguler (tidak kena biaya express)` | `FW2: standardisasi input layanan` |
| K4 | `beratKg berupa desimal (misal 2.5)` | `Perhitungan tetap berjalan (2.5 * 6000 = 15000)` | `Data N1 (ada berat 2,6 kg)` |

### FW3 · `cek status pakai kode order`

**Input:** `kodeOrder (teks)`
**Output:** `status (teks) dan detail pesanan, atau pesan galat`

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> A["Baca input kodeOrder"]
    A --> B["Cari kodeOrder di database"]
    B --> D1{"kodeOrder ditemukan?"}
    D1 -- "TIDAK" --> E1["Tampilkan galat: Kode order tidak ditemukan"]
    E1 --> Z(["Selesai"])
    D1 -- "YA" --> C["Ambil data status dari database"]
    C --> F["Tampilkan status cucian"]
    F --> Z
```

**Pseudocode**

```text
CEK_STATUS(kodeOrder)
  JIKA kodeOrder == "" MAKA
    KEMBALIKAN galat "Masukkan kode order"

  order <- CARI_DI_DATABASE(kodeOrder)

  JIKA order == NULL MAKA
    KEMBALIKAN galat "kode order tidak ditemukan"

  KEMBALIKAN order.status
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K5 | `Input kode huruf kecil semua` | `Tetap ditemukan (sistem mengubah ke huruf besar)` | `Data N2 (pelanggan sering typo)` |
| K6 | `Kode order salah ketik / tidak ada` | `Muncul galat "Kode order tidak ditemukan"` | `FW3: validasi pencarian` |

### Uji tangan: `FW2`

Input yang dicoba: `beratKg = 3.5, kodeLayanan = "EXP" (Asumsi: di database, tarifPerKg untuk "EXP" adalah 16000)`

| Langkah | `beratKg` | `kodeLayanan` | `layanan.tarifPerKg` | `totalHarga` |
|---|---|---|---|---|
| `Baca input` | `3.5` | `"EXP"` | `-` | `-` |
| `Cek berat > 0? (Ya)` | `3.5` | `"EXP"` | `-` | `-` |
| `Cek layanan "EXP" di database` | `3.5` | `"EXP"` | `16000` | `-` |
| `Cek layanan ditemukan? (Ya)` | `3.5` | `"EXP"` | `16000` | `-` |
| `Hitung: 3.5 * 16000` | `3.5` | `"EXP"` | `16000` | `56000`|

Output: `totalHarga = 56000`