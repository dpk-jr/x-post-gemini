# X Post Production Rules (`dpk-jr/x-post-gemini`)

Aturan resmi alur kerja, desain, copywriting, dan pengemasan aset untuk post X.

## 1. Alur Kerja (*Workflow*)
1. **Ide dulu, metode belakangan:** Saat brainstorming, berikan daftar **ide/topik** terlebih dahulu. Opsi **metode gambar** baru ditawarkan *setelah* topik dipilih.
2. **Selalu konfirmasi sebelum membuat:** Selalu tawarkan pilihan data/metrik, metode gambar, dan detail pendukung untuk dikonfirmasi sebelum proses render dimulai.

## 2. Bahasa, Hook & Self-Reply
3. **Wajib Bahasa Inggris:** Seluruh teks di dalam gambar, *hook* post utama, dan *self-reply* harus menggunakan **Bahasa Inggris**.
4. **Minimal 5 Saran Hook + Self-Reply Drafts:** Setiap koleksi wajib menyertakan file `00_hooks.md` berisi minimal **5 variasi *hook* X** dan **2–3 draf *self-reply*** (catatan metodologi/sumber, pertanyaan diskusi, atau CTA).

## 3. Standar Desain, Data & Optimasi
5. **Resolusi tinggi:** Dirender setajam mungkin tepat di bawah batas `4096 px` X agar tidak terkena *downscale* agresif.
6. **Optimasi ukuran file PNG (*lossless*):** Hindari filter *noise/film-grain* berat yang membengkakkan ukuran file dan jalankan optimasi PNG *lossless* agar cepat diunduh & di-upload tanpa mengurangi ketajaman.
7. **Tanpa watermark; sumber data tipis khusus metod data/grafik:** Semua gambar bebas watermark. Label sumber data kecil & tipis di pojok kanan bawah (`Data: <Source> · <Mon YYYY>`) diterapkan **khusus metod berbasis data/grafik** (`treemap`, `bubble scale`, `podium tower`, `clean curve`), sedangkan metod kartu/poster (`many carousel`, `kartu animasi`, `poster infografis`, `bento 2x2`) tetap bersih tanpa footer sumber.
8. **Color shading relevan & visual minimalis:** Sesuaikan palet warna/gradasi dengan identitas brand/proyek, jaga teks tetap seminimal mungkin (hanya informasi penting), dan lakukan pengecekan visual (*QA*) sebelum *push*.
9. **Data live & terverifikasi:** Ambil data terbaru dari sumber tepercaya (DefiLlama, CoinGecko, dokumen resmi protokol, dll.).

## 4. 8 Metode Gambar Resmi ([Detail & Sampel](./formats/README.md))
10. Rotasikan metode sesuai kecocokan topik:
    * **`many carousel`** (`1:5`, `800×4000 px`, 10–20 PNG) — ranking cepat / *poll* komunitas
    * **`treemap`** (`4:5`, `1600×2000 px`, 1 PNG) — dominasi & pangsa pasar sekali lihat
    * **`kartu animasi`** (`9:16`, `1080×1920 px`, 6–10 PNG) — simulasi alur *step-by-step* (`1 → 2 → 3`)
    * **`poster infografis`** (`3:16`, `750×4000 px`, ~10 PNG) — poster edukasi warna cerah + kotak *takeaway*
    * **`bento 2x2`** (`5:7`, `1470×2048 px`, 4–6 PNG) — grid 2×2 (4 panel per *slide*) untuk mini *case study*
    * **`bubble scale`** (`4:5`, `1600×2000 px`, 1 PNG, default *Light Editorial*) — perbandingan skala berbasis luas lingkaran proporsional
    * **`podium tower`** (`4:5`, `1600×2000 px`, 1 PNG, default *Light Editorial*) — ranking Top 5–8 menara vertikal berwarna + logo
    * **`clean curve`** (`4:5`, `1600×2000 px`, 1 PNG, default *Light Editorial*) — satu kurva tren historis minimalis ala *The Economist*

## 5. Struktur Repo & Penamaan `00_`
11. **Semua hasil langsung di-*push* ke `dpk-jr/x-post-gemini` (`main`)** dalam folder bernomor urut (`01-...`, `02-...`, dst.).
12. **Awalan `00_` di urutan paling atas setiap folder:**
    * `00_hooks.md` — minimal 5 saran *hook* X + 2–3 draf *self-reply*.
    * `00_preview_sheet.png` — pratinjau seluruh kartu (tidak masuk ZIP).
    * `00_<topik>.zip` — arsip ZIP berisi hanya PNG satuan siap upload.
13. **Update indeks** di [`README.md`](./README.md) setiap ada koleksi baru.
