# GT — Grafik Tabranij

> **Teori Tabranij** *(struktur 8 angka faktual)* · **Metode Grafik** *(Gravitasi Ruang Angka Faktual Instrumen Keuangan)*

**GT (Grafik Tabranij)** adalah kerangka pemodelan dan analisis instrumen keuangan yang memisahkan secara tegas antara **fakta matematis** (8 unsur objektif dalam setiap periode harga) dan **metode pembacaan pasar** (hipotesis *gravitasi ruang* yang diuji secara empiris).

![Diagram sumber TABRANIJ](./tabranij-source.jpg)

---

## Arsitektur Konsep

```text
GT — Grafik Tabranij
├── T (Tabranij) = TEORI  → Sistem & hukum identitas 8 angka faktual:
│                           Tinggi · Atas · Bawah · Rendah · Awal · Neto · Inti · Julat
└── G (Grafik)   = METODE → Gravitasi Ruang Angka Faktual Instrumen Keuangan
                            (cara memetakan, mengukur tarikan, menguji, & menerapkan di grafik)
```

| Lapisan | Nama | Peran | Status Ilmiah |
| :--- | :--- | :--- | :--- |
| **T** | **Teori Tabranij** | Mendefinisikan 8 unsur faktual dan hukum identitas hubungannya | **Pasti / objektif** (identitas aritmetika di semua instrumen) |
| **G** | **Metode Grafik** | Mengukur potensi *gravitasi* (daya tarik/dorong) ruang angka faktual terhadap harga berikutnya | **Hipotesis kerja** (wajib diuji secara statistik & *forward test*) |

> **Prinsip Kejujuran Ilmiah:** Ke-8 angka faktual dan persamaan identitasnya berlaku universal pada setiap instrumen keuangan (forex, komoditas, saham, indeks, kripto). Namun, klaim bahwa ruang angka tersebut menghasilkan **"gravitasi"** prediktif tetap diperlakukan sebagai hipotesis yang harus dibuktikan melalui pengujian objektif terhadap *baseline* acak (*random walk*) setelah biaya transaksi (*spread*, komisi, *slippage*).

---

## T — Teori Tabranij (8 Unsur Faktual)

Nama **`TABRANIJ`** menyusun 8 unsur ruang harga secara runtut: **T**inggi, **A**tas, **B**awah, **R**endah, **A**wal, **N**eto, **I**nti, **J**ulat.

### Definisi Baku

| # | Huruf | Unsur | Simbol | Kelompok | Rumus / Definisi | Sifat Nilai |
| :---: | :---: | :--- | :---: | :--- | :--- | :--- |
| 1 | **T** | **Tinggi** | $T$ | Titik Harga | Harga tertinggi dalam periode | Koordinat ($T \ge R$) |
| 2 | **A** | **Atas** | $S_a$ | Besaran Ruang | $T - \max(A, I)$ | Panjang sumbu atas ($\ge 0$) |
| 3 | **B** | **Bawah** | $S_b$ | Besaran Ruang | $\min(A, I) - R$ | Panjang sumbu bawah ($\ge 0$) |
| 4 | **R** | **Rendah** | $R$ | Titik Harga | Harga terendah dalam periode | Koordinat ($R \le T$) |
| 5 | **A** | **Awal** | $A$ | Titik Harga | Harga pembukaan periode | Koordinat ($R \le A \le T$) |
| 6 | **N** | **Neto** | $N$ | Besaran Ruang | $I - A$ | Perpindahan bersih & arah ($+ / - / 0$) |
| 7 | **I** | **Inti** | $I$ | Titik Harga | Harga penutupan / harga kini | Koordinat ($R \le I \le T$) |
| 8 | **J** | **Julat** | $J$ | Besaran Ruang | $T - R$ | Total lebar ruang ($\ge 0$) |

> *Catatan untuk visualisasi 2D/3D:* Tinggi fisik tubuh kristal/lilin adalah $|N| = |I - A|$, sedangkan batas badan atas dan bawah adalah $\max(A, I)$ dan $\min(A, I)$. Koordinat batas badan **tidak** dinamai `Atas`/`Bawah` agar tidak tumpang tindih dengan panjang sumbu `Atas` ($S_a$) dan `Bawah` ($S_b$).

### Hukum Identitas Struktural

Keempat hubungan berikut selalu benar secara matematis pada setiap periode harga:

1. **Hukum Julat**
   $$J = T - R$$
2. **Hukum Neto**
   $$N = I - A$$
3. **Hukum Kekekalan Ruang**
   $$J = S_a + |N| + S_b$$
   Seluruh ruang `Julat` selalu terbagi habis tanpa sisa menjadi tiga bagian: sumbu **`Atas`**, badan mutlak **`|Neto|`**, dan sumbu **`Bawah`**.
4. **Hukum Keterurutan**
   $$T \ge \max(A, I) \ge \min(A, I) \ge R$$

---

## Memahami `Neto` (Agar Tidak Salah Paham)

**`Neto`** adalah **perpindahan harga bersih berarah** dari `Awal` menuju `Inti` ($N = I - A$). Ia membawa **dua informasi sekaligus**:
1. **Arah** — `+` (naik), `−` (turun), atau `0` (impas/seri).
2. **Ukuran bersih (`|Neto|`)** — tinggi fisik tubuh kristal/lilin dan porsi ruang dalam Hukum Kekekalan Ruang (`Julat = Atas + |Neto| + Bawah`).

### Contoh Angka

Misal: `Awal = 100`, `Tinggi = 115`, `Rendah = 95`, `Inti = 104`.

- `Julat` = `115 − 95` = **20** *(lebar total medan pertarungan)*
- **`Neto`** = `104 − 100` = **`+4`** *(hasil bersih naik 4)*
- `Atas` = `115 − 104` = **11**
- `Bawah` = `100 − 95` = **5**
- Cek kekekalan ruang: `11 + |+4| + 5` = **20** (`= Julat`)

Jika dibalik (`Awal = 104`, `Inti = 100`), **`Neto = −4`** — tinggi tubuh tetap `4`, tetapi arahnya berbalik turun.

### 4 Salah Paham yang Umum

1. **Bukan harga/level:** `Inti` adalah titik akhir (`104`); `Neto` adalah jarak bersih (`+4`).
2. **Bukan total gerak harga:** `Julat = 20` adalah rentang bolak-balik; `Neto = +4` adalah sisa bersihnya.
3. **Jangan hapus tanda arahnya:** `Neto` menyimpan arah (`+ / − / 0`), sementara `|Neto|` dipakai khusus saat menghitung porsi ruang/tinggi tubuh.
4. **`Neto = 0` bukan berarti pasar sepi:** Jika `Julat` besar dan `Neto = 0`, dorongan beli dan jual sama kuat hingga kembali ke `Awal`.

---

## G — Metode Grafik (Gravitasi Ruang Angka Faktual)

**Metode Grafik** menerapkan 8 angka faktual dari Teori Tabranij untuk membaca dinamika harga lintas periode (`GT3`, `GT2`, `GT1`, `GT LIVE`, dan seterusnya).

Agar *gravitasi* tidak berhenti sebagai metafora, Metode Grafik dirumuskan untuk menjawab 4 hal secara terukur:

1. **Sumber Massa / Bobot** — Faktor faktual apa yang membentuk kekuatan tarik sebuah level atau ruang (misalnya besar `Julat` & `|Neto|`, rasio `Atas`/`Bawah` terhadap `Julat`, atau penumpukan titik `Tinggi`/`Rendah`/`Awal`/`Inti` antar periode).
2. **Fungsi Jarak & Arah** — Bagaimana jarak harga saat ini terhadap pusat ruang memengaruhi kecenderungan tarikan atau penolakan.
3. **Ambang Keseimbangan vs Lepas Orbit** — Kondisi objektif saat harga cenderung kembali ke dalam ruang versus menembus `Tinggi`/`Rendah` (*breakout*).
4. **Uji Falsifiabilitas** — Tolok ukur statistik yang tegas untuk menerima atau menolak hipotesis gravitasi pada data nyata.

---

## Protokol Pengujian & Validasi

1. **Uji Historis Terpisah (*In-Sample* & *Out-of-Sample*)** — Menghindari *overfitting* dan *look-ahead bias*.
2. **Pembanding Acak (*Baseline*)** — Membandingkan hasil dengan *random walk* pada jumlah sampel yang sama.
3. **Lintas Instrumen & Timeframe** — Diuji pada beberapa jenis aset dan durasi periode berbeda.
4. **Biaya Nyata Pasar** — Memperhitungkan *spread*, komisi, *swap*, dan *slippage*.
5. **Replikasi Independen & *Forward Test*** — Rumus transparan agar dapat diuji ulang pihak lain dan bertahan pada data masa depan.

---

## Status Penyelarasan Ekosistem GT

- [x] **Dokumen induk konsep** (`tabranij/README.md`)
- [x] **Diagram sumber asli** (`tabranij/tabranij-source.jpg`) — *label `Atas`/`Bawah` sudah menunjuk sumbu atas/bawah.*
- [ ] **Web Lab 3D** (`warvida.github.io/tabranij` / repo sumber `galrei/tabranij`)
  - Ubah rumus & teks `Atas` dari `max(Awal, Inti)` → `Tinggi − max(Awal, Inti)` (sumbu atas).
  - Ubah rumus & teks `Bawah` dari `min(Awal, Inti)` → `min(Awal, Inti) − Rendah` (sumbu bawah).
  - Tegaskan `Neto` sebagai `Inti − Awal` (berarah) dan pisahkan dari tinggi 3D kristal `|Neto|`.
  - Pastikan kalkulasi geometri 3D tetap memakai koordinat `max/min(Awal, Inti)` secara terpisah.
  - Tambahkan Hukum Kekekalan Ruang `Julat = Atas + |Neto| + Bawah`.
- [ ] **Expert Advisor MT5** (`gt.mq5`)
  - Ganti label `Jangkauan` → `Julat`.
  - Ganti nama garis `Atas`/`Bawah` pada visualisasi chart (yang menunjuk batas badan) menjadi `Batas Badan Atas` / `Batas Badan Bawah` agar konsisten dengan tabel angka.

---

## Pencipta & Status

* **Pencipta Konsep:** Mochamad Tabrani *(Ringin Bambu, 2026)*
* **Tautan Demo:** [warvida.github.io/tabranij](https://warvida.github.io/tabranij/)
* **Status Dokumen:** Draf v0.1 — Fondasi Teori Tabranij terkunci; Metode Grafik dalam tahap perumusan & pengujian.
