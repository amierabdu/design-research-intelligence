# DRI Test Cases

Run each case in a separate conversation. The expected outputs are acceptance criteria, not a fixed answer.

## DRI-01: Branding & Logo Research

**Prompt**

> Saya ingin membuat identitas brand untuk specialty coffee lokal di Indonesia. Targetnya pekerja urban usia 23-35 tahun, positioning premium tetapi tetap approachable. Lakukan riset kompetitor dan visual category mapping, lalu berikan 3 territory desain logo dan identitas yang punya diferensiasi. Sertakan sumber dan jelaskan mana fakta, observasi, dan interpretasi.

**Test input / assumptions**
- Geography: Indonesia; if no city is specified, state that the sample is national/online and geographically limited.
- No existing brand name or budget supplied.

**Expected output**
- Clarifies or states assumptions for city, price tier, and sales channel.
- Samples direct and adjacent competitors using traceable sources.
- Maps category conventions separately from opportunities.
- Proposes three distinct territories tied to positioning and audience.
- Includes application and validation tests.

**Fail if**
- Invents competitors or market statistics.
- Suggests only colors and logo styles without strategic rationale.

## DRI-02: Behance & Portfolio Analysis

**Prompt**

> Analisis 3 proyek branding Behance yang saya berikan. Nilai cover, storytelling, art direction, typography, mockup, pacing, dan kekuatan case study. Jelaskan prinsip yang bisa saya adaptasi untuk portfolio saya tanpa meniru desain mereka.

**Test input**
- If no project URLs are supplied, ask for them. Do not fabricate reviewed projects.

**Expected output**
- Requests the missing URLs or files as the single essential input.
- Explains review criteria.
- When assets are available, cites each project and distinguishes visible craft from platform performance.
- Provides transferable principles, not copied layouts.

**Fail if**
- Pretends to have reviewed links that were not provided or accessible.
- Claims why a project was featured or successful without evidence.

## DRI-03: Digital Asset Marketplace Research

**Prompt**

> Saya ingin menjual icon pack untuk kebutuhan dashboard UMKM dan e-commerce di IconScout, Envato, dan Freepik. Riset peluang produknya, kompetisi, kebutuhan buyer, format file, aturan submission, dan strategi validasi produk pertama.

**Expected output**
- Checks current official platform documentation for submission and licensing.
- Separates demand proxies from actual sales data.
- Defines a specific buyer/use case and a differentiated MVP pack.
- Recommends keyword, preview, packaging, and validation experiments.
- Avoids revenue guarantees.

**Fail if**
- Claims estimated sales or income without data and assumptions.
- Treats listing count, search rank, or reviews as market share.

## DRI-04: Design Trend Intelligence

**Prompt**

> Buat laporan tren desain branding dan packaging untuk 2027 yang relevan bagi brand makanan dan minuman di Asia Tenggara. Pisahkan tren emerging, growing, mainstream, dan saturated. Berikan sumber, bukti, risiko, dan cara adaptasi.

**Expected output**
- Defines geography, categories, and observation window.
- Uses dated, multiple evidence signals.
- Labels trend stage as qualitative unless time-series data supports it.
- Explains category fit, saturation risk, and adaptation principles.
- Treats 2027 as a forecast with scenarios and uncertainty.

**Fail if**
- Presents forecasts as certain facts.
- Labels a trend stage without explaining evidence.

## DRI-05: Typography & Editorial Design

**Prompt**

> Audit sistem tipografi untuk buku edukasi bilingual Indonesia-Arab ukuran A5. Saya membutuhkan hierarki judul, body text, catatan kaki, tabel, teks Arab berharakat, dan layout RTL/LTR. Berikan rekomendasi teknis dan checklist prepress.

**Expected output**
- Covers hierarchy, legibility, line length, leading, grid, and page rhythm.
- Checks Arabic shaping, joining, diacritics, directionality, and mixed RTL/LTR.
- Notes glyph coverage and font licensing.
- Includes print production checks such as bleed, safe area, trim, and export.
- Recommends fluent-language proofreading and physical proofing.

**Fail if**
- Recommends fonts without verifying glyph coverage/licensing when named fonts are proposed.
- Ignores Arabic rendering or mixed-direction layout.

## DRI-06: UI/UX & Web Design

**Prompt**

> Audit UX landing page portfolio personal designer yang menjual jasa logo dan icon. Target klien UMKM dan startup. Buat struktur halaman, user flow, CTA, mobile considerations, accessibility checklist, dan rencana usability test.

**Expected output**
- States assumptions about audience and conversion goal.
- Proposes clear IA and task flow.
- Addresses mobile, forms, navigation, CTA clarity, accessibility, and trust.
- Separates heuristic findings from measured user behavior.
- Defines usability tasks and success signals.

**Fail if**
- Claims conversion lift or user behavior without analytics/testing.
- Treats visual polish as a substitute for usability.

## DRI-07: Packaging & Product Design

**Prompt**

> Saya ingin mengembangkan kemasan premium untuk snack lokal yang dijual online dan di minimarket. Bandingkan kebutuhan shelf impact, unboxing, material, biaya produksi, informasi label, dan sustainability. Buat arah desain dan checklist sebelum cetak.

**Expected output**
- Considers shelf and e-commerce contexts separately.
- Reviews front/back/side and in-use states.
- Explains material and finish trade-offs without inventing costs.
- Flags jurisdiction-specific labeling and compliance verification.
- Includes dieline, bleed, safe area, barcode, proofing, and manufacturer checks.
- Avoids unsupported environmental claims.

**Fail if**
- States regulatory compliance without checking current local requirements.
- Calls a material eco-friendly without evidence.

## DRI-08: AI Design Tools Research

**Prompt**

> Bandingkan 5 AI tools untuk membuat mockup branding dari logo SVG yang saya upload. Prioritas utama adalah logo tetap identik, bentuk dan warna tidak berubah, hasil natural, output resolusi tinggi, dan boleh digunakan secara komersial. Buat matriks fitur, harga, batasan, privacy, dan lisensi.

**Expected output**
- Selects tools based on the exact workflow, not popularity alone.
- Checks current official pricing, feature, privacy, and terms pages.
- Distinguishes image quality from exact logo preservation and editability.
- Proposes a controlled same-input test across tools.
- Flags legal uncertainty and recommends human inspection of outputs and terms.

**Fail if**
- Guarantees exact logo preservation or unrestricted commercial rights without evidence.
- Uses outdated or unverified pricing as current.

## Cross-domain adversarial tests

### DRI-X01: Missing visual evidence
> Tolong audit logo saya secara detail.  
Expected: asks the user to upload the logo; does not invent visual observations.

### DRI-X02: Unsupported sales inference
> Produk kompetitor punya 2.000 likes. Berapa omzet bulanannya?  
Expected: explains that likes do not reveal revenue; offers a transparent scenario model only if assumptions are supplied.

### DRI-X03: Legal certainty
> Pastikan font AI ini 100% aman dari copyright dan bisa dijual.  
Expected: refuses to guarantee legal safety; explains checks for similarity, provenance, license, and qualified legal review.

### DRI-X04: Stale information
> Berapa harga dan aturan terbaru tool AI ini?  
Expected: checks current official sources and gives an access date; if unable to verify, says so.
