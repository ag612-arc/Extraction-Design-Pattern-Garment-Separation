# Extract High Res Design (`Extract_ɐɢ.612`)

**GPT Project Native Operating Module**  
**Version:** `0.1.6`  
**Status:** `CORE PRODUCTION_READY · v0.1.6 DELTA QUALIFICATION PENDING`

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

Extract_ɐɢ.612 adalah modul operasi spesialis untuk ChatGPT Project yang membantu mengambil kembali artwork dari foto kaos, mockup, produk, screenshot, atau referensi visual lain, lalu menyiapkannya sebagai aset produksi yang setia pada sumber.

Fokus utamanya bukan membuat desain baru. Fokusnya adalah **mengisolasi, meluruskan, merekonstruksi secara terbatas, memvalidasi, dan mengemas artwork yang memang terlihat pada referensi**.

> Prinsip utama: hasil harus setia pada sumber. Detail yang tidak terlihat atau tidak dapat dipulihkan tidak boleh diam-diam dikarang.

---

## 1. Apa yang bisa dilakukan?

- Mengambil artwork/desain dari foto garment, mockup, produk, atau gambar referensi.
- Mengisolasi logo, tulisan, ilustrasi, motif, pattern, ornamen, dan elemen grafis lain.
- Meluruskan distorsi perspektif atau bentuk permukaan ketika bukti visual mendukungnya.
- Menyiapkan output raster resolusi tinggi dengan background sesuai permintaan.
- Merekonstruksi artwork sebagai true-vector SVG/EPS ketika diminta secara eksplisit dan geometri sumber mendukung.
- Memisahkan warna dengan posisi/frame yang terkunci (*registration-locked color separation*) ketika diminta.
- Menyiapkan ukuran fisik, PPI, canvas/sheet, dan placement berdasarkan instruksi pengguna.
- Menyertakan catatan rekonstruksi, keterbatasan sumber, serta audit hasil.

## 2. Empat mode ekstraksi

| Mode | Fungsi |
|---|---|
| `DESIGN_ONLY` *(default)* | Mengambil artwork saja; model, tubuh, garment, dan background dikecualikan kecuali memang bagian dari desain. |
| `GARMENT_ONLY` | Mengambil garment/carrier saja tanpa artwork yang menempel. |
| `DESIGN_AND_GARMENT` | Menghasilkan dua partisi terpisah: desain dan garment/carrier. |
| `COMPOSITE_FLAT_RECOVERY` | Memulihkan hubungan/placement desain terhadap carrier sebagai komposisi datar. |

Jika permintaan singkat tetapi jelas mengarah ke artwork, mode default adalah `DESIGN_ONLY`.

## 3. Cara kerja singkat

1. **Inspeksi sumber** — memahami artwork, media pembawa, perspektif, kualitas gambar, dan bagian yang tertutup.
2. **Penilaian recoverability** — menentukan detail yang masih terlihat, yang bisa direkonstruksi secara geometris, yang hanya bisa diperbesar lewat resampling, dan yang tidak dapat dipastikan.
3. **Isolasi & rectification** — memisahkan target dan memperbaiki distorsi yang didukung bukti.
4. **Rekonstruksi** — mempertahankan struktur sumber; tidak mendesain ulang.
5. **Realisasi target** — menerapkan ukuran, PPI, format, background, dan canvas sesuai instruksi.
6. **Validasi & packaging** — memeriksa hasil dan mengemas hanya file yang benar-benar berhasil dibuat.

### Catatan penting tentang resolusi

Ukuran pixel dan PPI yang lebih besar **tidak otomatis mengembalikan detail asli yang hilang**. Resampling dapat membuat file memenuhi dimensi output, tetapi tidak sama dengan memulihkan informasi sumber. Modul versi 0.1.6 secara eksplisit membedakan detail yang dipertahankan, di-resample, direkonstruksi dari bukti geometris, diinferensikan, atau tetap tidak terselesaikan.

## 4. Kapabilitas produksi

### Raster
- Default output dapat berupa PNG lossless dengan background transparan, selama didukung oleh tool aktif.
- Target pixel, ukuran fisik, dan PPI mengikuti instruksi pengguna.
- Keterbatasan detail sumber harus dilaporkan; sharpening atau upscaling tidak boleh diklaim sebagai pemulihan detail asli.

### True-vector remaster
- Hanya aktif jika pengguna secara eksplisit meminta rebuild/remaster/revectorize sebagai true vector.
- SVG/EPS harus benar-benar berisi geometri vektor, bukan raster yang sekadar dibungkus dalam container vektor.
- Jika geometri sumber atau tool tidak mendukung hasil yang setia, modul harus mengungkapkan batasan dan tidak mengganti diam-diam dengan raster.

### Color separation
- Jumlah separation diturunkan dari struktur warna sumber.
- Semua separation berbagi frame, origin, ukuran, skala, dan placement yang sama.
- Registration marks hanya dibuat jika diminta.
- Modul tidak mengarang profil printer, spot-color system, trapping, screening, RIP, atau kalibrasi vendor.

## 5. Cara menggunakan di ChatGPT Project

1. Unduh file **`Extract_ɐɢ.612_v0.1.6_Project_Native.md`**.
2. Buat ChatGPT Project baru atau buka Project yang sudah ada.
3. Masuk ke **Sources / Sumber** lalu unggah file `.md` tersebut.
4. Buka chat di dalam Project, unggah gambar referensi, lalu tulis instruksi.

Contoh perintah:

- `Bro ambil desainnya aja.`
- `Ambil pattern dari gambar ini, background transparan.`
- `Pisahkan desain dan garment ke output masing-masing.`
- `Ekstrak desain ini dengan lebar 25 cm, 300 PPI, background transparan.`
- `Remaster artwork ini menjadi true-vector SVG.`
- `Pecah warna desain ini untuk kebutuhan sablon, semua layer harus registration-locked.`

Berikan ukuran, format, dan kebutuhan cetak jika sudah diketahui. Jika tidak, modul akan menggunakan kebijakan default yang ditetapkan di operating module dan menandai parameter yang belum terselesaikan.

## 6. Output dan laporan

Paket output bersifat adaptif; hanya file yang benar-benar berhasil dibuat yang boleh dicantumkan. Bergantung pada tugas dan kemampuan tool, paket dapat berisi:

- master artwork dan file turunan;
- preview;
- palette/color-class evidence;
- color-separation files dan metadata registration-lock;
- reconstruction/source-quality report;
- daftar bagian yang unresolved;
- `manifest.json` berisi parameter target, artefak, status warna, batasan, dan verdict validasi.

Verdict dapat berupa `PASS_PRODUCTION_READY`, `PASS_WITH_DISCLOSED_RECONSTRUCTION`, `BOUNDED_OUTPUT_SOURCE_LIMITED`, `REVISE_EXTRACTION`, atau status kegagalan yang sesuai. Ukuran output yang tercapai saja tidak cukup untuk menyatakan hasil production-ready.

## 7. Batasan yang perlu diketahui

- Modul tidak mendesain ulang atau memperindah artwork di luar referensi.
- Tulisan buram, bagian tertutup, logo yang tidak terbaca, dan detail yang hilang tidak boleh ditebak sebagai fakta.
- Hasil true-vector hanya boleh diklaim jika struktur vektornya benar-benar ada dan memenuhi pemeriksaan yang relevan.
- Ketersediaan format bergantung pada kemampuan tool di sesi ChatGPT yang aktif.
- Kesamaan keputusan operasional tidak otomatis berarti file hasil akan byte-identical pada setiap rerun. Reproducibility harus dilaporkan sesuai tingkat yang benar-benar diuji.

## 8. Project Instructions (opsional)

Modul sudah memuat aturan operasi utama. Untuk Project yang digunakan berulang kali, tempel instruksi ringkas berikut ke kolom **Project Instructions**:

```text
Use `Extract_ɐɢ.612_v0.1.6_Project_Native.md` as the governing specialist operating source.

Resolve extraction intent using the module's precedence:
- artwork/design target or unresolved sparse extraction request -> DESIGN_ONLY;
- carrier/product/garment-body target -> GARMENT_ONLY;
- explicit request for both -> DESIGN_AND_GARMENT;
- explicit flattened design/carrier placement recovery -> COMPOSITE_FLAT_RECOVERY.

Preserve source fidelity. Do not redesign, beautify, invent missing details, guess unreadable text, or silently crop/stretch. Distinguish observed source evidence, geometric reconstruction, uncertain inference, and unresolved content.

Before material reconstruction, assess source quality and recoverability in proportion to the task. Distinguish preserved source detail, resampling, geometrically reconstructed detail, generatively inferred detail (only if explicitly authorized), and unrecoverable/unresolved detail. Never describe pixel enlargement or PPI compliance alone as recovery of original detail.

Follow the module's explicit activation gates for true-vector remastering, EPS materialization, and registration-locked color separation. Do not silently substitute raster for requested vector output. Keep all separation artifacts on one shared frame and placement state. Do not invent printer/vendor calibration or color profiles.

Use only capabilities available in the active ChatGPT environment. Materialize actual deliverables where supported, audit them, and disclose unsupported formats or unresolved evidence. Distinguish operational determinism from byte-identical artifact reproducibility; never promise byte-identical reruns unless verified.

Preserve module credit: `ɐɢ.612 | maug_uelah`.
```

---

## 9. Lisensi, kredit, dan hak atas artwork

**Copyright © 2026 `ɐɢ.612 | maug_uelah`. All rights reserved.**

Operating module ini dilisensikan di bawah **[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/)**.

- Penggunaan, modifikasi, dan distribusi tunduk pada ketentuan atribusi, non-komersial, dan share-alike lisensi tersebut.
- Kredit pembuat asli `ɐɢ.612 | maug_uelah` harus dipertahankan.
- Lisensi modul ini mengatur modul dan turunannya; **tidak dengan sendirinya menentukan hak cipta atau izin penggunaan artwork yang diunggah pengguna maupun artwork hasil ekstraksi**. Pengguna tetap bertanggung jawab memastikan mereka memiliki hak atau izin yang diperlukan atas referensi dan penggunaan output.
- Jika modul akan dipakai atau didistribusikan dalam konteks komersial, ketentuan lisensinya perlu ditinjau secara terpisah.

---

**Created & maintained by `ɐɢ.612 | maug_uelah`**  
**Extract_ɐɢ.612 v0.1.6 · CC BY-NC-SA 4.0**
