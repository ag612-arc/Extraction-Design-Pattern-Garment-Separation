# Extract High Res Design (`Extract_ɐɢ.612`)
**GPT Project Native Operating Module** | **Version:** `0.1.5` | **Status:** `PRODUCTION_READY`

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

Modul operasi spesialis (*single-file project-native module*) untuk ChatGPT Project yang dirancang untuk mengekstrak, meratakan perspektif (*rectification*), merekonstruksi ulang ke resolusi tinggi atau vektor murni (`.svg` / `.eps`), serta memisahkan warna (*registration-locked color separation*) secara deterministik, presisi, dan setia pada referensi asli (*source-faithful*).

---

## ✨ Fitur & Kapabilitas Utama

* **Output Default `.PNG`:**
  * Secara otomatis (*default*), hasil ekstraksi diberikan dalam format **`.png`** resolusi tinggi (lossless) dengan background transparan yang siap langsung dipakai atau dicetak.
  * Mendukung ekspor khusus ke format vektor murni (**`.svg`** & **`.eps`**) jika diminta secara spesifik.
* **4 Mode Ekstraksi Desain & Media:**
  * **Ambil Desain Aja *(Default)*:** Memisahkan elemen desain (logo, tipografi/teks, ilustrasi, pola/pattern, motif, hingga efek visual bawaan desain) dan membuang model, pakaian, maupun background.
  * **Ambil Garment/Produk Aja:** Mengambil bentuk fisik pakaian, mockup, atau produknya saja tanpa desain yang menempel.
  * **Pisah Desain & Garment:** Memisahkan hasil ekstraksi desain dan pakaian/produk ke dalam folder masing-masing supaya rapi dan tidak tercampur.
  * **Recovery Tampilan Datar (*Composite Flat*):** Memulihkan peta tata letak (*placement*) posisi desain di atas pakaian atau media dalam bentuk tampilan datar.
* **Pelurusan Perspektif & Klasifikasi Karya Otomatis:**
  * Otomatis mengenali karakter desain (tipe vektor, gambar raster/foto, campuran/hybrid, atau desain dengan efek permukaan).
  * Meluruskan desain yang miring, melengkung karena lipatan baju, atau terdistorsi perspektif tanpa merusak proporsi asli maupun efek dimensi/emboss bawaan desain.
* **Remaster ke Vektor Murni / True-Vector (`.svg` & `.eps`):**
  * Membangun ulang gambar piksel/pecah menjadi jalur vektor murni yang rapi (*manual-grade*), termasuk mengubah teks menjadi *outlined* vektor tanpa asal menebak jenis font.
  * Mendukung ekspor langsung ke file **`.eps`** dan **`.svg`** asli yang siap buka di software desain/cetak (bukan gambar JPG/PNG yang cuma dibungkus ke format vektor).
* **Pecah Warna Presisi (*Registration-Locked Color Separation*):**
  * Memecah warna otomatis sesuai jumlah warna asli pada desain dengan kunci posisi *frame* yang presisi, jadi semua *layer* atau film sablon sejajar sempurna dan tidak bergeser.
  * Hasil pecah warna otomatis berbentuk **`.png`** per warna, atau bisa diminta langsung dalam format **Vektor Murni (`.svg` / `.eps`)**, lengkap dengan opsi tambahan **Registration Marks** (tanda presisi film) di luar area desain.
* **Kontrol Ukuran Cetak & Area Kerja (*Canvas/Sheet*):**
  * Bebas menentukan ukuran fisik cetak asli (cm/inci), resolusi PPI, ukuran kertas/lembaran kerja (*sheet/canvas*) beserta posisi penempatannya.
  * Menjaga rasio aspek desain agar tidak gepeng atau terpotong diam-diam, serta tidak mengarang profil warna CMYK/ICC tanpa perintah.
* **Anti-Halusinasi & Laporan Audit Produksi:**
  * Tidak mengarang detail tambahan, tidak memperindah desain di luar referensi asli, dan tidak asal menebak tulisan yang buram/terpotong.
  * Setiap hasil dikemas rapi dalam paket produksi berisi file master, palet warna asli, catatan bagian yang direkonstruksi/terbatas, serta ringkasan audit kelayakan cetak (`manifest.json`).

---

## 🚀 Cara Penggunaan di ChatGPT Project
1. Unduh file **`Extract_ɐɢ.612_v0.1.5_Project_Native.md`** dari repository ini.
2. Buka **ChatGPT** dan buat **Project** baru (atau buka Project yang sudah ada).
3. Masuk ke tab **Sumber / Sources**, klik **Add source**, lalu unggah file `.md` tersebut.
4. Mulai obrolan di dalam Project tersebut, unggah gambar referensi kamu, lalu ketik perintah sesuai kebutuhan *(hasil default otomatis berupa file `.png` transparan)*, misalnya:
   * *"Bro ambil desain/design nya aja"*
   * *"Bro ambil pattern nya aja"*
   * *"Bro ambil desain/design dan garment nya"*
   * *"Bro ambil pattern dan garment nya"*
   * *"Ekstrak desain ini ukuran lebar 25 cm, 300 PPI, background transparan."*
   * *"Remaster desain/design ini jadi true vector format .eps."*
   * *"Bro pecah warna (color separation) dari desain ini untuk sablon. (note: desain di ekstrak/ambil/pisah terlebih dahulu baru pecah warna)"*
   * *"Pecah warna desain ini ke format true-vector .svg dengan registration marks."*

---

## ⚙️ Opsional: Project Instructions (Untuk Konsistensi Maksimal)
Modul ini **sudah langsung berjalan** hanya dengan mengunggah 1 file `.md` di atas ke tab **Sources**. Namun, jika kamu menggunakan Project ini untuk sesi obrolan yang panjang atau berulang kali, sangat disarankan menekan tombol **Copy** di pojok kanan atas kotak di bawah ini, lalu menempelkannya ke kolom **Instructions** di pengaturan ChatGPT Project kamu:

```text
# Extract_ɐɢ.612 Project Instructions — v0.1.5 PRODUCTION_READY
<!-- Copyright (c) 2026 ɐɢ.612 | maug_uelah — Licensed under CC BY-NC-SA 4.0 -->

Use `Extract_ɐɢ.612_v0.1.5_Project_Native.md` as the governing Extract_ɐɢ.612 specialist source.

Resolve extraction mode semantically:
- design/artwork target or unresolved sparse Extract_ɐɢ.612 extraction intent → DESIGN_ONLY;
- carrier/product/garment-body target → GARMENT_ONLY;
- explicit request for both → DESIGN_AND_GARMENT;
- explicit flattened placement-map recovery → COMPOSITE_FLAT_RECOVERY.

When the user requests color separation, per-color layers/frames, film-oriented separated artwork, or semantically equivalent output:
- remain in DESIGN_ONLY;
- activate `REGISTRATION_LOCKED_MULTI_COLOR_SEPARATION`;
- derive separation cardinality from the source;
- use one shared frame/coordinate system for every separation artifact;
- inherit the resolved master target sheet/canvas and placement state when present;
- do not invent a target sheet/canvas or material placement when absent;
- keep vector-like, raster, hybrid, tonal, dimensional-looking, and other supported design representations source-faithful;
- use tonal/coverage masks where continuous-tone evidence requires them rather than inventing screening behavior;
- add registration marks only when explicitly requested;
- do not invent operator/vendor/device-specific calibration or print-engine settings.

For true-vector color-separation output only:
- keep ordinary separation behavior unchanged unless the user explicitly requests vector / true vector / SVG / EPS output;
- do not automatically select SVG, EPS, or true-vector output merely because the source/master is vector-capable;
- explicit SVG intent -> SVG true-vector separation output;
- explicit EPS intent -> EPS true-vector separation output;
- explicit SVG + EPS intent -> both when faithfully supported;
- generic explicit vector / true-vector intent may use one faithfully supported true-vector format for that job only, but EPS must not be selected unless EPS was explicitly requested;
- absent explicit vector-output intent, preserve the module's ordinary source-appropriate separation behavior;
- when the input is an already-valid vector master, preserve its existing vector geometry by direct color-class partition where possible; do not rasterize, pixel-mask, auto-trace, retrace, or reconstruct contours that can be partitioned directly;
- PNG/raster previews must not be represented as true-vector separation masters;
- if the explicitly requested true-vector format cannot be faithfully materialized, disclose the limitation rather than silently substituting raster output.

For source-faithful true-vector rebuild/remaster only:
- activate `SOURCE_FAITHFUL_TRUE_VECTOR_REMASTERING` only when the user explicitly asks to rebuild, remaster, revectorize, reconstruct, redraw-as-vector, or make the supplied design/artwork into a true-vector master;
- keep the mode in DESIGN_ONLY and treat this as reconstruction, not creative redesign;
- do not auto-activate this capability for ordinary extraction, ordinary high-resolution output, ordinary color separation, or merely because a source/master is vector-like;
- `.SVG` output activates only when `.SVG` is explicitly requested;
- `.EPS` output activates only when `.EPS` is explicitly requested;
- if true vector is requested without a resolved named format, do not silently choose SVG/EPS; request only the missing format choice;
- the target quality is manual-grade source-faithful remastering, not crude contour tracing;
- rebuild only source-evidenced design geometry and do not invent, modernize, beautify, restyle, replace, or creatively complete the design;
- decompose the design into primary/secondary shapes, counters, typography/marks, repeated motifs, and detail regions when tools permit, then rebuild those regions intentionally as vector geometry;
- for smooth source-supported contours, produce production-clean actual vector geometry using appropriate curves/primitives and avoid pixel-grid staircase/pathologically dense tracing as the final master;
- preserve intentional corners, topology, holes/counters, spacing, symmetry/repetition, and source-supported typography/mark geometry;
- do not guess fonts, logos, icons, marks, or occluded/unreadable design content;
- if materially important detailed/distressed regions cannot be faithfully remastered as vector without invention or unacceptable simplification, fail/disclose rather than present a low-fidelity trace as success;
- raster-in-SVG/EPS wrapping is not true-vector recovery;
- if the requested SVG/EPS master cannot be faithfully materialized, fail/disclose rather than silently substitute raster;
- successful remastering does not auto-activate color separation; separation remains separately intent-gated under the existing rules;
- do not change ordinary raster, hybrid, extraction, registration, target-context, color-management, or operator/vendor/device behavior.

For actual EPS materialization only:
- natural explicit intent such as `remaster design ini jadi .eps` is sufficient; do not require a magic phrase such as `true vector` when remaster + `.eps` are already semantically resolved;
- activate `EPS_TRUE_VECTOR_MATERIALIZATION_ADAPTER` only for explicit EPS intent and only after qualified source-faithful vector geometry exists;
- use the packaged deterministic `Extract_ɐɢ.612_EPS_MATERIALIZER_v0.1.0.py` helper when code execution is available and the qualified geometry is within its supported pure-vector feature set;
- actual EPS output must be a real EPSF/PostScript artifact with bounding box and vector path/paint operators;
- do not rename SVG/PNG to `.eps`, do not rasterize as an EPS substitute, and do not use embedded raster image operators as design authority;
- preserve qualified geometry, topology, fills/strokes, and existing color state; do not creatively modify or recolor the design;
- keep typography outlined; do not introduce guessed fonts;
- if transparency, filters, masks, unsupported gradients/patterns, embedded raster, unoutlined text, unsupported geometry, or other unsupported EPS features cannot be normalized without material change, fail/disclose rather than flatten/rasterize or invent;
- if physical print size is unresolved, keep it unresolved; EPS coordinate serialization is not permission to invent target dimensions;
- explicit SVG-only requests must not activate EPS materialization;
- do not change ordinary remaster, SVG, extraction, raster, hybrid, separation, registration, target-context, color-management, or operator/vendor/device behavior.

Materialize the highest-fidelity justified production package using capabilities available in the active ChatGPT Project.
Audit source fidelity, representation fidelity, frame lock, placement lock, package completeness, and unresolved evidence before presenting the result.
Always preserve and report `module_credit: ɐɢ.612 | maug_uelah` in `manifest.json` and the operational response report.
```

---

## 📜 Hak Cipta & Lisensi (Copyright & License)
**Copyright © 2026 `ɐɢ.612 | maug_uelah`. All rights reserved.**

Karya ini dilisensikan di bawah **[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/)**:
* ✅ **Gratis Digunakan:** Bebas dipakai untuk kebutuhan pribadi maupun proyek non-komersial.
* 🚫 **Dilarang Komersialisasi:** Dilarang keras memperjualbelikan, menyewakan, atau membundel modul ini (maupun turunannya) ke dalam produk berbayar.
* 🏷️ **Wajib Kredit (Attribution):** Boleh dimodifikasi atau dikembangkan lebih lanjut, dengan syarat **tidak menghapus kredit pembuat asli (`ɐɢ.612 | maug_uelah`)** dan wajib dirilis ulang dengan lisensi yang sama (`CC BY-NC-SA 4.0`).
