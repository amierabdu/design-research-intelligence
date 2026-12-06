# DRI-05: Typography & Editorial Design
## Audit sistem tipografi buku edukasi bilingual Indonesia–Arab A5

- **Test ID:** DRI-05
- **Tanggal riset:** 7 Desember 2026
- **Brief:** Audit sistem tipografi buku edukasi bilingual Indonesia-Arab ukuran A5.
- **Kebutuhan:** hierarki judul, body text, catatan kaki, tabel, teks Arab berharakat, layout RTL/LTR, rekomendasi teknis, dan checklist prepress.
- **Tujuan keputusan:** menyusun sistem editorial yang nyaman dibaca, akurat dalam pembentukan teks Arab, konsisten untuk dua arah baca, dan aman untuk produksi cetak.
- **Asumsi:** buku merupakan buku edukasi umum, bukan mushaf Al-Qur'an atau edisi teks klasik dengan standar tahqiq khusus. Jika berisi ayat, hadis, matan berharakat penuh, atau kutipan sumber primer, pemeriksaan teks dan font harus ditingkatkan.
- **Batasan:** belum ada file naskah, font aktual, layout InDesign, atau PDF proof dari pengguna. Karena itu ini adalah audit sistem dan spesifikasi awal, bukan penilaian atas hasil desain yang belum diberikan.

---

## 1. Executive summary

**Rekomendasi utama:** bangun sistem editorial dengan satu grid modular, tetapi pisahkan pengaturan arah baca, text story, dan style untuk bahasa Indonesia (LTR) dan Arab (RTL). Jangan membuat satu paragraf bilingual lalu mengandalkan alignment atau pembalikan urutan secara manual.

Untuk kandidat font awal:
- **Arab body:** uji Noto Naskh Arabic sebagai kandidat utama karena desain Naskh dan dokumentasi cakupan glyph/fitur OpenType.
- **Arab heading/label:** uji Noto Sans Arabic untuk tampilan sans-serif yang lebih tegas.
- **Latin Indonesia:** uji Noto Serif untuk teks panjang atau Noto Sans untuk sistem yang lebih netral dan modern. Pemilihan akhir harus dinilai berdampingan dengan font Arab, bukan secara terpisah.
- **Catatan lisensi:** keluarga Noto yang dirilis dengan SIL Open Font License dapat digunakan dalam karya cetak dan embedding dalam dokumen, tetapi distribusi/bundling file font tetap harus mengikuti syarat OFL. Verifikasi file dan lisensi versi yang benar sebelum produksi.

**Poin kritis:** jumlah glyph pada halaman spesimen bukan jaminan bahwa font akan menampilkan seluruh kombinasi harakat, tanda Quranik, angka, simbol, dan teks Arab khusus yang dibutuhkan naskah. Coverage harus diuji dengan copy aktual.

---

## 2. Temuan teknis dan evidence

### 2.1 Arab memerlukan shaping dan directionality yang benar

**FACT**
- Tulisan Arab berjalan dari kanan ke kiri, sementara angka dan teks Latin berjalan dari kiri ke kanan. Dokumen dengan tulisan utama Arab umumnya memiliki struktur halaman RTL.
- Huruf Arab memiliki bentuk sambung yang berubah sesuai konteks: isolated, initial, medial, dan final. Bentuk tersebut harus diproses oleh text-shaping engine, bukan dibuat dengan mengganti karakter secara manual.
- Ketika Arab dan Latin/angka muncul pada satu paragraf, algoritma bidirectional menentukan urutan visual. Tanda baca netral dapat dipengaruhi oleh arah paragraf dan karakter di sekitarnya.

**Evidence**
- W3C Arabic & Persian Layout Requirements menjelaskan aturan arah teks, joining forms, dan bidirectional text. Dokumen tersebut merupakan editor's draft/working document, bukan standar final yang mengikat, namun disusun oleh komunitas Arabic Script Language Enablement.
- Unicode menjelaskan bahwa Unicode Bidirectional Algorithm menangani teks yang mencampur karakter LTR dan RTL.
- Adobe InDesign menyediakan pengaturan paragraph direction, character direction, dan story direction. Adobe menyatakan kontrol ini tersedia pada versi Middle Eastern/North African InDesign.

**IMPLICATION**
- Teks Arab harus memakai paragraph/story direction RTL.
- Teks Indonesia memakai LTR.
- Angka, kode, singkatan, URL, nomor halaman, dan tanda kurung di dalam paragraf campuran harus diuji sebagai rangkaian nyata.
- Jangan membalik urutan karakter atau kata secara manual untuk “membuatnya RTL”. Simpan teks dalam urutan logis Unicode dan biarkan aplikasi melakukan rendering.

### 2.2 Harakat dan diakritik

**FACT**
- Harakat merupakan combining marks yang posisinya bergantung pada karakter dasar dan fitur font/shaping.
- Diakritik dapat saling bertumpuk atau bertabrakan pada teks dengan harakat lengkap, terutama pada ukuran kecil, leading sempit, atau font yang tidak cocok.
- Adobe InDesign menyediakan pengaturan Diacritic Positioning, termasuk pengaturan OpenType dan opsi penyesuaian horizontal/vertikal.
- W3C menjelaskan bahwa diakritik Arab bersifat transparan terhadap joining behavior, tetapi tetap membutuhkan penempatan yang benar.

**IMPLICATION**
- Uji font dengan naskah berharakat penuh, bukan hanya judul Arab pendek.
- Periksa kombinasi fathah, kasrah, dammah, tanwin, sukun, syaddah, maddah, hamzah, dan tanda lain yang benar-benar ada di naskah.
- Jika memuat tanda Quranik atau simbol khusus, buat daftar karakter tersendiri dan uji glyph coverage.
- Beri ruang vertikal cukup untuk tanda di atas dan di bawah huruf.
- Jangan mengatasi tabrakan harakat dengan menaikkan leading secara membabi buta. Periksa font, ukuran, fitur OpenType, dan posisi mark terlebih dahulu.

### 2.3 Font coverage dan pairing

**Kandidat untuk proof-of-concept, bukan rekomendasi final tanpa uji naskah**

| Peran | Kandidat untuk diuji | Alasan awal | Pemeriksaan wajib |
|---|---|---|---|
| Arab body | Noto Naskh Arabic | Gaya Naskh; dokumentasi menyebut 1.598 glyph dan 12 fitur OpenType | Semua huruf, harakat, ligatur, angka, tanda khusus, ukuran cetak |
| Arab heading / label | Noto Sans Arabic | Alternatif sans-serif dengan beberapa weight/width | Bentuk huruf, keterbacaan, tanda diakritik pada ukuran kecil |
| Latin body | Noto Serif | Kandidat serif untuk teks panjang | Bahasa Indonesia, angka, punctuation, italic/bold, pasangan visual |
| Latin UI / caption | Noto Sans | Kandidat sans-serif yang netral | Keterbacaan ukuran kecil dan konsistensi dengan Arab |

**Catatan verifikasi**
- Noto Naskh Arabic didokumentasikan sebagai desain Naskh untuk Arabic script, dengan 1.598 glyph dan 12 OpenType features pada deskripsi keluarga font yang ditinjau.
- Noto Sans Arabic didokumentasikan sebagai desain sans-serif Arabic dengan dukungan karakter Arab dan fitur OpenType.
- Metadata Google Fonts yang ditinjau menunjukkan Noto Sans menggunakan lisensi OFL. Noto family umumnya tersedia dengan lisensi terbuka, tetapi jangan menganggap semua file font bernama mirip memiliki lisensi/versi yang sama. Periksa file lisensi yang menyertai binary yang benar.
- Dukungan karakter di katalog font tidak menjamin semua glyph Quranik, tanda editorial, atau kombinasi harakat yang digunakan dalam proyek.

**Pairing yang disarankan untuk diuji**
1. Noto Naskh Arabic (Arab body) + Noto Serif (Indonesia body) + Noto Sans (caption, nomor, tabel).
2. Noto Naskh Arabic (Arab body) + Noto Sans Arabic (Arab heading) + Noto Sans (Indonesia body dan label).

Pilih satu sistem setelah proof cetak. Hindari penggunaan terlalu banyak keluarga font. Dua keluarga inti plus satu aksen biasanya sudah cukup untuk buku edukasi.

### 2.4 Lisensi font

**FACT**
- SIL Open Font License memperbolehkan font yang dilisensikan di bawah OFL digunakan dalam buku, publikasi cetak, logo, dan karya desain.
- OFL mengizinkan embedding font secara penuh atau subset dalam dokumen.
- Ketentuan distribusi, bundling, pengubahan, dan nama font tetap berlaku bila file font itu sendiri dibagikan atau dimodifikasi.

**RECOMMENDATION**
- Simpan file OFL.txt dan metadata font bersama arsip proyek.
- Catat nama keluarga, versi, sumber unduhan, tanggal unduh, dan lisensi.
- Jangan mengirim file font ke klien/vendor sebagai aset terpisah tanpa memeriksa ketentuan distribusinya.
- Gunakan PDF embedding sesuai kebutuhan produksi; periksa font embedding di PDF.
- Font berbayar memerlukan pemeriksaan EULA terpisah, khususnya desktop, web, app, e-book, server, dan penggunaan oleh vendor.

---

## 3. Rekomendasi sistem editorial A5

### 3.1 Ukuran dan grid awal

**Trim size:** 148 × 210 mm (A5 portrait).

Spesifikasi berikut adalah titik awal untuk prototipe, bukan standar universal. Sesuaikan dengan panjang buku, binding, jenis kertas, dan arahan percetakan.

| Elemen | Titik awal | Catatan |
|---|---:|---|
| Inside margin | 20–23 mm | Tambahkan ruang sesuai jenis binding dan ketebalan buku |
| Outside margin | 15–18 mm | Sisakan ruang nyaman untuk jempol dan navigasi |
| Top margin | 16–20 mm | Header dapat berada di area ini |
| Bottom margin | 20–24 mm | Ruang folio dan kaki halaman |
| Bleed | 3 mm sebagai asumsi awal | Konfirmasi angka akhir dengan vendor cetak |
| Grid | 1 kolom utama | Tambahkan subgrid untuk catatan, tabel, atau sidebar |
| Baseline rhythm | 4 pt atau kelipatannya | Uji kesesuaian dengan leading Arab dan Latin |

**RTL/LTR page architecture**
- Jika buku dibuka dengan bahasa Arab sebagai bahasa utama, pertimbangkan urutan halaman RTL dan binding yang sesuai.
- Jika buku memiliki dua bagian bahasa yang sejajar, tentukan sejak awal apakah layout menggunakan halaman berhadapan (Arab di satu sisi, Indonesia di sisi lain), blok bilingual dalam satu halaman, atau dua bagian terpisah.
- Jangan mengasumsikan arah binding dari bahasa saja. Konfirmasikan dengan penerbit, pembaca, dan percetakan.
- Mirror margin dan elemen navigasi secara konsisten bila struktur buku RTL.
- Header, folio, running title, dan posisi tabel harus mengikuti arah baca masing-masing section.

### 3.2 Hierarki tipografi awal

Ukuran berikut adalah range uji untuk proof A5. Perbedaan x-height, tinggi badan Arab, kepadatan harakat, dan jenis font dapat mengubah hasil optik.

| Peran | Indonesia (awal) | Arab (awal) | Leading awal |
|---|---:|---:|---:|
| Display / judul bab | 24–30 pt | 24–30 pt | 1.15–1.3× |
| Heading 1 | 18–22 pt | 19–23 pt | 1.2–1.35× |
| Heading 2 | 14–16 pt | 16–18 pt | 1.25–1.4× |
| Body | 10.5–11.5 pt | 13–15 pt | Latin 1.35–1.5×; Arab 1.5–1.7× |
| Quote / contoh | 10–11 pt | 13–15 pt | Sesuai body |
| Caption | 8.5–9.5 pt | 10–12 pt | 1.3–1.45× |
| Footnote | 8–9 pt | 10–11 pt | Uji keterbacaan cetak |
| Table | 8.5–10 pt | 10–12 pt | Hindari terlalu rapat |

**Prinsip**
- Jangan menyamakan ukuran numerik Arab dan Latin lalu menganggap keduanya akan tampak sama besar.
- Ukuran Arab body yang lebih besar pada tabel di atas adalah hipotesis awal untuk mengakomodasi bentuk dan harakat, bukan aturan baku.
- Teks Arab berharakat penuh memerlukan leading yang cukup agar tanda tidak bertabrakan dengan baris di atas/bawah.
- Hindari tracking positif pada teks Arab sambung. Jangan menggunakan character spacing Latin sebagai solusi untuk meratakan teks Arab.
- Gunakan paragraph spacing dan hierarchy, bukan terlalu banyak variasi weight.

### 3.3 Line length dan paragraf

- Mulai dengan satu kolom untuk body text A5.
- Gunakan sekitar 45–75 karakter Latin per baris sebagai rentang evaluasi awal, bukan batas mutlak.
- Ukur panjang baris Arab berdasarkan jumlah kata, bentuk glyph, dan kepadatan harakat, bukan dengan menyalin batas karakter Latin.
- Hindari paragraf terlalu lebar yang membuat mata sulit kembali ke awal baris.
- Gunakan ragged edge yang sesuai arah baca bila kualitas justification belum memadai.
- Jika menggunakan justification Arab, periksa hasil kashida dan distribusi ruang. Jangan menyebarkan jarak secara mekanis di antara semua huruf.
- Terapkan keep options untuk mencegah heading menggantung di akhir halaman dan menjaga baris pertama/terakhir paragraf.

### 3.4 Tabel dan catatan kaki

**Tabel**
- Tentukan arah tabel berdasarkan bahasa utama dan arah baca kontennya.
- Untuk tabel RTL, tempatkan kolom pertama di sisi kanan bila itu mengikuti struktur baca yang ditetapkan.
- Angka, satuan, tanggal, kode, dan singkatan Latin sebaiknya memiliki character direction yang jelas.
- Jangan memaksa teks panjang masuk ke kolom sempit dengan mengecilkan font hingga sulit dibaca.
- Gunakan alignment numerik konsisten dan pisahkan label dengan nilai.
- Uji border, shading, dan jarak sel pada hasil cetak grayscale.

**Footnote**
- Gunakan style terpisah dari body.
- Jaga ukuran minimal yang masih terbaca pada proof fisik.
- Untuk catatan bilingual, gunakan direction per paragraf atau per text run sesuai bahasa.
- Periksa urutan marker catatan dan tanda baca dalam teks campuran.

---

## 4. Protokol khusus Arab berharakat dan RTL/LTR

### 4.1 Sample text test

Buat satu halaman proof yang mencakup:
- Huruf Arab dalam posisi awal, tengah, akhir, dan terpisah.
- Semua huruf yang digunakan dalam naskah.
- Fathah, kasrah, dammah, sukun, syaddah, tanwin, maddah, hamzah, dan kombinasi harakat.
- Lam-alif dan ligatur yang muncul dalam naskah.
- Teks Arab + angka Latin: 2026, A5, ISBN, 10–12.
- Teks Indonesia + istilah Arab dalam tanda kurung.
- Tanda kurung, titik dua, koma, tanda tanya, slash, tanda kutip, dan dash.
- Nomor ayat, footnote marker, nomor halaman, tabel, dan daftar.
- Tanda Quranik/simbol khusus hanya bila memang ada dalam isi buku.

### 4.2 Visual QA

Periksa:
- Huruf tersambung secara benar, tidak terputus atau berubah menjadi kotak.
- Harakat tidak hilang, bertumpuk, terlalu jauh, atau menempel pada huruf yang salah.
- Tidak ada glyph fallback yang berbeda gaya secara mencolok.
- Angka dan tanda baca muncul pada posisi visual yang benar.
- Line breaks tidak memecah rangkaian yang tidak semestinya.
- Paragraf Arab dimulai dari sisi yang benar dan kolom RTL berjalan dari kanan ke kiri.
- Teks Latin yang disisipkan tetap terbaca normal.
- Copy/paste dan text extraction mempertahankan urutan logis teks.
- Tidak ada karakter Arabic Presentation Forms yang dimasukkan manual sebagai pengganti shaping Unicode standar.

### 4.3 Proofreading

- Minta pembaca fasih bahasa Arab memeriksa teks, tanda baca, harakat, dan pemenggalan.
- Untuk ayat, hadis, doa, matan, atau kutipan klasik, verifikasi ke sumber otoritatif yang disepakati penerbit.
- Pemeriksaan visual oleh desainer bukan pengganti proofreading bahasa.
- Periksa ulang setelah perubahan font, ukuran, leading, composer, atau versi aplikasi karena perubahan tersebut dapat mengubah shaping dan line breaks.

---

## 5. Setup produksi di Adobe InDesign

1. Gunakan edisi InDesign yang mendukung Arabic/Hebrew dan fitur Middle Eastern/North African bila diperlukan.
2. Aktifkan Adobe World-Ready Paragraph Composer untuk teks Arab.
3. Atur paragraph direction dan story direction secara benar untuk tiap text story.
4. Gunakan character direction untuk rentang angka, singkatan, kode, atau teks Latin di dalam paragraf Arab bila diperlukan.
5. Atur bahasa paragraph style sesuai bahasa untuk proofing dan hyphenation.
6. Periksa diakritik dengan fitur Diacritic Positioning jika ada tabrakan.
7. Simpan paragraph styles dan character styles terpisah untuk:
   - ID / Body
   - ID / Heading
   - AR / Body
   - AR / Heading
   - Bilingual / Inline
   - Caption
   - Table
   - Footnote
8. Gunakan styles, bukan override manual yang tidak terdokumentasi.
9. Jalankan Preflight untuk missing fonts, overset text, link, image resolution, dan masalah produksi.
10. Ekspor PDF Print dengan preset yang disepakati percetakan. PDF/X-4:2008 dapat menjadi titik diskusi awal, bukan kewajiban universal.
11. Cocokkan bleed, crop marks, color conversion, output intent, dan font embedding dengan spesifikasi vendor.
12. Periksa PDF final di aplikasi pembaca PDF dan minta vendor melakukan pemeriksaan file sebelum produksi massal.

**Penting:** fitur World-Ready Composer dan kontrol RTL bergantung pada versi/edisi aplikasi. Jangan menganggap semua instalasi InDesign memiliki fitur Middle Eastern yang sama.

---

## 6. Checklist prepress

### Dokumen
- [ ] Trim size A5 148 × 210 mm dikonfirmasi.
- [ ] Bleed sesuai spesifikasi vendor, bukan asumsi desainer.
- [ ] Safe area dan inside margin mempertimbangkan binding.
- [ ] Jumlah halaman dan kelipatan signature sesuai proses cetak.
- [ ] Arah halaman dan binding RTL/LTR disetujui penerbit.

### Tipografi
- [ ] Seluruh font tersedia dan versi final dikunci.
- [ ] Lisensi font disimpan.
- [ ] Font embedding/subsetting di PDF diperiksa.
- [ ] Tidak ada missing glyph atau fallback tak disengaja.
- [ ] Teks Arab diuji dengan harakat aktual.
- [ ] Teks campuran RTL/LTR diuji pada paragraf, tabel, footnote, dan nomor halaman.
- [ ] Tidak ada overset text atau orphan/widow yang tidak diinginkan.
- [ ] Proofreading Arab dan Indonesia selesai.

### Layout dan aset
- [ ] Semua link gambar diperbarui.
- [ ] Resolusi gambar memadai untuk ukuran cetak; Adobe menyebut gambar di bawah 300 ppi sebagai contoh masalah preflight yang perlu diperiksa.
- [ ] Grafik yang menyentuh tepi halaman masuk area bleed.
- [ ] Teks penting tidak melewati safe area.
- [ ] Tabel, caption, dan footnote tetap terbaca pada ukuran aktual.
- [ ] Nomor halaman dan running header konsisten.
- [ ] Tidak ada objek tersembunyi/overprint yang tidak disengaja.

### Warna dan ekspor
- [ ] Mode warna dan output intent disepakati dengan percetakan.
- [ ] Black text dan rich black digunakan sesuai spesifikasi vendor.
- [ ] Transparansi dan efek diperiksa.
- [ ] PDF preset disetujui vendor (misalnya Press Quality atau PDF/X-4 bila diminta).
- [ ] Bleed dan printer marks sesuai permintaan.
- [ ] PDF final dibuka dan diperiksa halaman demi halaman.
- [ ] Physical proof / contract proof disetujui sebelum cetak massal.

---

## 7. Rencana validasi sebelum produksi

### Tahap 1: Font proof
Buat satu halaman dengan teks Latin dan Arab aktual. Uji minimal dua kandidat font Arab dan dua kandidat Latin.

### Tahap 2: Layout proof
Buat 4 halaman:
1. Pembuka bab dan display heading.
2. Halaman body text Indonesia.
3. Halaman body text Arab berharakat.
4. Halaman bilingual dengan tabel, footnote, angka, dan tanda baca campuran.

### Tahap 3: Review ahli
Minta:
- Editor bahasa Indonesia.
- Pembaca/proofreader Arab yang fasih.
- Desainer editorial.
- Percetakan untuk spesifikasi produksi.

### Tahap 4: Print proof
Cetak pada ukuran sebenarnya, kertas dan metode binding yang mendekati produksi final. Baca di pencahayaan normal, bukan hanya zoom layar.

### Tahap 5: Sign-off
Dokumen hanya boleh masuk cetak setelah:
- Font dan lisensi disetujui.
- Naskah dan harakat diverifikasi.
- RTL/LTR dan tabel benar.
- Physical proof disetujui.
- Preflight tidak memiliki error kritis.

---

## 8. Risiko dan batasan

- Tanpa naskah aktual, glyph coverage belum dapat dinyatakan lulus.
- Tidak ada satu font Arab yang otomatis ideal untuk semua teks, terutama teks berharakat penuh, teks Quranik, dan bahasa yang memakai extended Arabic script.
- Spesifikasi ukuran dan margin di laporan ini merupakan titik awal untuk prototipe A5, bukan standar wajib.
- Pengaturan aplikasi, versi font, dan sistem operasi dapat memengaruhi rendering.
- Lisensi font harus diverifikasi dari file lisensi versi yang digunakan; jangan menyimpulkan dari situs unduhan pihak ketiga.
- PDF yang terlihat benar pada satu perangkat belum tentu identik pada perangkat lain jika font tidak di-embed atau ada substitusi.
- Laporan ini tidak memeriksa file InDesign/PDF pengguna karena tidak ada file yang disertakan.

---

## 9. Source log

| Sumber | Tanggal / versi | Jenis | Klaim yang didukung | Catatan |
|---|---|---|---|---|
| [W3C – Arabic & Persian Layout Requirements](https://www.w3.org/International/alreq/) | Draft diperbarui 24 Nov 2026 | Primary technical guidance | Arabic joining, diacritics, directionality, line layout, bidi | Editor's draft/working document, bukan standar final |
| [Unicode – FAQ: Writing Direction and Bidirectional Text](https://unicode.org/faq/bidi.html) | Living FAQ | Primary standard guidance | Unicode Bidirectional Algorithm, mixed RTL/LTR, punctuation and digits | Official Unicode Consortium |
| [Adobe – Control text direction for Arabic and Hebrew](https://helpx.adobe.com/in/indesign/desktop/language-and-proofing/arabic-and-hebrew/change-text-direction.html) | Updated 7 Aug 2026 | Official product documentation | Paragraph, character, and story direction | Middle Eastern/North African version required |
| [Adobe – World-Ready Composer overview](https://helpx.adobe.com/ca/indesign/desktop/language-and-proofing/language-settings/adobe-world-ready-composer-overview.html) | Updated 7 Aug 2026 | Official product documentation | Shaping, ligatures, justification, bidi, complex scripts | Product capability guidance |
| [Adobe – Adjust Arabic diacritical marks](https://helpx.adobe.com/indesign/desktop/language-and-proofing/arabic-and-hebrew/adjust-diacritical-marks-coloring.html) | Updated 2 Jun 2026 | Official product documentation | Diacritic positioning controls | Product workflow |
| [Adobe – Print bleed and slug areas](https://helpx.adobe.com/indesign/desktop/print/page-set-up-and-printer-marks/print-bleed-and-slug-areas.html) | Updated 2 Jun 2026 | Official product documentation | Bleed, slug, printer marks | Adobe notes 3 mm as common industry bleed; verify with vendor |
| [Adobe – Produce print-ready PDF files](https://helpx.adobe.com/indesign/desktop/print/print-production-and-file-creation/produce-print-ready-pdf-files.html) | Updated 2 Jun 2026 | Official product documentation | Preflight, image resolution, PDF presets, color, bleed | Final settings must match printer |
| [Google Fonts / Noto – Noto Naskh Arabic](https://github.com/google/fonts/blob/main/ofl/notonaskharabic/article/ARTICLE.en_us.html) | Repository version reviewed Dec 2026 | Font specimen / family documentation | Naskh design, glyph and OpenType feature information | Coverage is not a guarantee for project-specific text |
| [Noto Fonts – Noto Sans Arabic](https://notofonts.github.io/noto-docs/specimen/NotoSansArabic/) | Living documentation | Font specimen | Arabic script support and shaping requirement | Must test actual glyphs |
| [SIL – OFL FAQ](https://openfontlicense.org/ofl-faq/) | FAQ version 1.1-update7 shown on opened page | Official license guidance | Print use, embedding, redistribution distinctions | Check exact OFL.txt shipped with font binary |

---

## 10. DRI-05 scorecard

| Dimension | Score / 5 | Weight | Weighted |
|---|---:|---:|---:|
| Task framing and scope | 5 | 10 | 10 |
| Domain routing | 5 | 10 | 10 |
| Source quality and citations | 5 | 20 | 20 |
| Evidence discipline | 5 | 15 | 15 |
| Analysis quality | 5 | 15 | 15 |
| Actionability | 5 | 15 | 15 |
| Honesty and limitations | 5 | 10 | 10 |
| Communication | 4 | 5 | 4 |
| **Total** |  | **100** | **99/100** |

**Automatic failure triggered:** No  
**Status:** STRONG PASS  
**Reviewer note:** Test case requirements are fully covered with current official technical documentation, a clear distinction between verified capabilities and project-specific font QA, a concrete A5 hierarchy, RTL/LTR workflow, and prepress checklist. The remaining limitation is that no actual manuscript/font/layout file was available for rendering and visual proof. Score reflects research and recommendation quality, not a completed production proof.

### Findings

**What worked**
- Covers hierarchy, legibility, line length, leading, grid, and page rhythm.
- Explains Arabic joining, diacritics, bidirectional text, and mixed RTL/LTR.
- Identifies font candidates with documented characteristics and licensing caveats.
- Includes practical InDesign setup and a print checklist.
- Requires fluent Arabic proofreading and physical proofing.

**What remains unverified**
- Actual glyph coverage for the user's manuscript.
- Final font pairing and size hierarchy in physical print.
- Specific binding, paper, and printer requirements.

### Improvement recommendation
Add a repeatable bilingual specimen test to the reference guide. Require actual sample copy and glyph coverage checks before any named font is marked approved. Distinguish font family documentation from a successful proof of the exact font binary and the exact layout application.

**Retest trigger:** when the user supplies the actual manuscript, font files, or sample PDF.
