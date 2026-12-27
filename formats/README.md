# Visual Format Playbook (X / Twitter)

Standar baku 6 metode gambar untuk konten X. Semua teks di dalam gambar dan *hook* menggunakan **Bahasa Inggris**, dirender **resolusi tinggi** (di bawah batas `4096 px` X), dengan optimasi PNG *lossless*, serta setiap folder koleksi menyertakan `00_hooks.md` (minimal 5 saran *hook* X + 2–3 draf *self-reply*), `00_preview_sheet.png`, dan `00_<topik>.zip` di urutan paling atas.

Unduh semua sampel sekaligus: [`00_samples.zip`](./samples/00_samples.zip)

---

## Ringkasan Cepat

| # | Nama Metode | Rasio & Resolusi Target | Jumlah Gambar | Fungsi Utama |
|---|---|---|---|---|
| 1 | **`many carousel`** | `1:5` (`800 × 4000 px`) | 10–20 PNG | Ranking cepat / *poll* komunitas |
| 2 | **`treemap`** | `4:5` (`1600 × 2000 px`) | 1 PNG | Dominasi & pangsa pasar sekali lihat |
| 3 | **`kartu animasi`** | `9:16` (`1080 × 1920 px`) | 6–10 PNG | Simulasi uang / biaya *step-by-step* |
| 4 | **`poster infografis`** | `3:16` (`750 × 4000 px`) | ~10 PNG | Edukasi visual / *cheat sheet* (*high bookmark*) |
| 5 | **`bento 2x2`** | `5:7` (`1470 × 2048 px`) | 4–6 PNG | Mini *case study* / *moodboard* 4-panel per slide |
| 6 | **`poster tema`** | `3:4` (`1500 × 2000 px`) | 10–20 PNG | *Tribute / worldbuilding* ekosistem bertema seragam (*blueprint*) |

---

## 1. `many carousel`
* **Referensi:** `@_Jamisky`, `@BuzzMalx`, `@Curdineth`
* **Spesifikasi:** `800 × 4000 px` (`1:5`), 10–20 kartu PNG.
* **Anatomi Kartu:**
  * 35% atas gelap pekat → gradasi warna brand pekat di tengah-bawah → *tint* terang di ujung bawah.
  * Konten **rata tengah** di area ~40%–62%: ikon/logo, nama + ticker/label, angka besar, sub-label singkat (atau tanpa angka untuk varian *poll*).
* **Gaya Hook:** 1 baris singkat *lowercase* tanpa titik (contoh: `meme coins with the highest market cap of all time`).
* **Sampel:**

![many carousel sample](./samples/01_many_carousel.png)

---

## 2. `treemap`
* **Referensi:** `@shownotover`
* **Spesifikasi:** `1600 × 2000 px` (`4:5`), 1 gambar PNG utuh (15–26 kotak).
* **Anatomi Gambar:**
  * Latar & jarak antar-kotak hitam pekat, sudut kotak membulat.
  * Luas kotak memakai skala terkompresi (`area ∝ √value`) agar peringkat bawah tetap terbaca.
  * Tiap kotak berisi 4 elemen konsisten: logo (kiri atas), `#Rank` (kanan atas), nama/domain & angka tebal (kiri bawah). Kontras teks otomatis hitam/putih.
  * *Footer* bawah mencantumkan sumber data, periode, dan catatan skala.
* **Gaya Hook:** 2 baris — fakta netral + *punchline* opini dalam kurung.
* **Sampel:**

![treemap sample](./samples/02_treemap.png)

---

## 3. `kartu animasi`
* **Referensi:** `@bigchog`
* **Spesifikasi:** `1080 × 1920 px` (`9:16`), 6–10 kartu PNG (~2 kartu tampak berdampingan di *feed* X).
* **Anatomi Kartu:**
  * Latar gelap bernuansa warna brand + garis grid tipis.
  * Header ikon + nama platform di kiri atas.
  * Alur vertikal 3 kotak (`1 INPUT` → `2 FEE / CHANGE` → `3 NET RESULT`) dihubungkan panah ke bawah.
  * 1 *pill* catatan biaya tersembunyi atau keunggulan di paling bawah (misal `$0 gas` hijau vs `+ gas & priority`).
* **Gaya Hook:** Simulasi skenario uang pribadi (contoh: `here is how much you get if you swap $500 on these platforms`).
* **Sampel:**

![kartu animasi sample](./samples/03_kartu_animasi.jpg)

---

## 4. `poster infografis`
* **Referensi:** `@polymetai`
* **Spesifikasi:** `750 × 4000 px` (`3:16`), ~10 kartu PNG.
* **Anatomi Kartu:**
  * Latar **warna solid cerah (*color-blocking*)** berbeda di tiap kartu agar kontras di *timeline*.
  * Header tipis di atas (`topic` di kiri, `01 / 10` di kanan), diikuti judul 1–2 kata besar + subjudul 2 baris.
  * Bagian tengah berupa **diagram visual vertikal** (alur waktu, perbandingan berdampingan, atau *step-by-step*).
  * Kotak *footer* berisi **aturan/prompt siap pakai** sebagai pemicu *bookmark*.
* **Gaya Hook:** Daftar edukasi/referensi ringkas (contoh: `10 UI animations worth adding to your next app`).
* **Sampel:**

![poster infografis sample](./samples/04_poster_infografis.jpg)

---

## 5. `bento 2x2`
* **Referensi:** `@CedrikStephen`
* **Spesifikasi:** `1470 × 2048 px` (rasio ~`5:7`), 4–6 gambar PNG (1 gambar = 4 kartu *bento*).
* **Anatomi Gambar:**
  * Bingkai putih tipis membagi 1 gambar menjadi **grid 2×2** berisi 4 kartu vertikal membulat.
  * Setiap panel punya peran berbeda: (1) *Hook/Headline* besar, (2) Logo & narasi utama, (3) Bukti UI / data / *mockup* produk, (4) Kartu ringkasan / aktivitas / statistik.
  * Palet tiap *slide* konsisten (kombinasi gelap + krem + 1–2 warna aksen), menghasilkan **rasio *bookmark* sangat tinggi (~92%)**.
* **Gaya Hook:** *Proof-of-work* + kurasi singkat di post utama, lalu link/CTA diletakkan di *self-reply* pertama.
* **Sampel:**

![bento 2x2 sample](./samples/05_bento_2x2.jpg)

---

## 6. `poster tema`
* **Referensi (diadaptasi & divariasikan dari):** `@MixemaCrypto`
* **Spesifikasi:** `1500 × 2000 px` (`3:4`), 10–20 kartu PNG.
* **Anatomi Kartu (*Technical Blueprint Variation*):**
  * Latar biru tua arsip (*deep cyanotype* `#061224`) dengan grid presisi mayor/minor, bingkai tipis, dan *corner brackets*.
  * Header teknis tipis (`SPEC-01 // CATEGORY` di kiri, `BLUEPRINT EDITION` di kanan).
  * Tengah: emblem/logo proyek bergaya *wireframe schematic* putih-cyan di dalam lingkaran kalibrasi & *callout* teknis.
  * Bawah: nama proyek besar + subjudul tema/lore (*WORLD SETTLEMENT COMPUTER*) + baris kaki `EST. YEAR // TYPE`. Tanpa angka finansial.
* **Gaya Hook:** 1 baris singkat menyebut ekosistem & edisi temanya (contoh: `ethereum builders, blueprint edition.`).
* **Sampel:**

![poster tema sample](./samples/06_poster_tema.png)
