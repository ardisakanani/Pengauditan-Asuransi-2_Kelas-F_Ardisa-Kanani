---
name: living-book-3d-generator
version: 1.0.0
description: Pedoman teknis dan konseptual untuk merancang, mengompilasi, dan menghasilkan modul pembelajaran interaktif dinamis 3D berbasis web (The Living Book) dengan fokus studi kasus Akuntansi Pemeriksaan (Auditing).
author: Tim Pengembang Pendidikan Interaktif Dinamis
category: Educational Technology & 3D Interactive Learning
tags:
  - threejs
  - react-three-fiber
  - living-book
  - auditing-education
  - arens-audit-model
  - interactive-learning
  - 3d-simulation
inputs:
  target_curriculum:
    type: string
    description: Pokok bahasan kurikulum akuntansi (misal, Audit Risk Model, COSO Internal Control, Evidence Mix).
    required: true
    default: "Audit Risk Model & Planning Evidence Accumulation"
  primary_reference:
    type: string
    description: Sumber rujukan teoretis utama.
    required: true
    default: "Arens, Elder, Beasley (2023) - Auditing and Assurance Services: An Integrated Approach, 18th Edition"
  target_platform:
    type: string
    enum: ["single-file-html", "nextjs-r3f-bundle", "pwa-offline"]
    default: "single-file-html"
outputs:
  generated_artifact:
    type: code_and_assets
    description: Modul interaktif 3D mandiri lengkap dengan logika matematika waktu nyata, visualisasi spasial, dan lembar kerja evaluasi.
---

# PANDUAN DAN SPESIFIKASI TEKNIS: PEMBELAJARAN INTERAKTIF DINAMIS 3D (*THE LIVING BOOK*)
**Fokus Subjek:** Pemeriksaan Akuntansi (*Auditing & Assurance Services*)  
**Rujukan Teoretis:** Alvin A. Arens, Randal J. Elder, Mark S. Beasley (*Auditing and Assurance Services: An Integrated Approach*, 18th Edition, 2023)

---

## 1. Landasan Filosofis & Kerangka Pedagogis

Tantangan mendasar dalam pendidikan akuntansi tingkat lanjut, khususnya mata kuliah auditing, adalah sifat materinya yang sangat abstrak dan sarat prosedur. Mahasiswa kerap menghafal definisi tanpa memahami bagaimana keputusan pertimbangan profesional (*professional judgment*) secara mekanis mempengaruhi volume bukti dan prosedur pemeriksaan di lapangan.

Model **Buku Hidup 3D (*The Living Book*)** dirancang dengan tiga prinsip pedagogis utama:

1. **Metafora *The Living Book***:
   Antarmuka menyajikan metafora buku fisik terbuka (*two-page spread*) di atas meja kerja virtual WebGL. Alih-alih menyajikan bagan 2D datar, diagram konsep bangkit dari permukaan kertas sebagai model tiga dimensi (*true 3D pop-up*) dengan bayangan nyata dan kedalaman spasial.
2. **Strategi Kognitif "Tebak lalu Buktikan" (*Predict then Reveal*)**:
   Sebelum menjalankan eksperimen manipulasi parameter, mahasiswa diwajibkan memilih hipotesis prediksi atas skenario kasus audit. Jawaban ilmiah dan kalkulasi tersimpan di balik flap interaktif yang hanya terbuka setelah pengujian variabel dilakukan.
3. **Dekomposisi Spasial (*Exploded View & Layer Anatomy*)**:
   Struktur rumit (seperti Kerangka Pengendalian Internal COSO) diuraikan menjadi lapisan-lapisan terpisah yang dapat diputar secara bebas (*orbit control*), diperbesar, dan ditelusuri titik panas informasinya (*clickable hotspots*).
4. **Sinkronisasi Matematika Waktu Nyata**:
   Setiap interaksi pengendali (*slider*, sakelar) langsung terhubung dengan formula matematis standar audit, menggerakkan deformasi visual secara instan tanpa jeda komputasi.

---

## 2. Pola Arsitektur Repositori Sumber Terbuka (GitHub Frameworks)

Pengembangan sistem ini mengadopsi pola rekayasa perangkat lunak dari repositori terbuka terkemuka:

* **`DevGurav/3d-book-reader`**:
  * Arsitektur pembaca buku 3D menggunakan React Three Fiber (R3F) dan Three.js.
  * Pemetaan kanvas dokumen resolusi tinggi ke atas mesh buku 3D (`book.glb`).
  * Tema pencahayaan kertas lembut (*Paper*, *Sepia*, *Night Mode*) dan efek audio pembalik halaman (*page-flip sound*).
  * Fitur aksesibilitas bawaan: *Reflow Mode* dan pembacaan teks suara (*Text-to-Speech*).
* **`nathanliow/atlas-of-physics`**:
  * Shader garis tepi tinta (*ink edges shader*) dengan estetika diagram ilmiah (*paper solids*).
  * Pengendalian kamera berbasis gulir (*scroll-driven camera*) dan penguraian visual grafik (*slope and area*).
* **`brickshow/pc-anatomy`**:
  * Mekanisme animasi pemisahan bertingkat (*layer explosion animation*) dan pemusatan fokus visual saat komponen diinspeksi.
  * Pemandu belajar berbasis titik informasi (*interactive educational hotspots*).
* **`rudra496/sciencelab3d`**:
  * Arsitektur simulasi laboratorium multi-parameter dengan sinkronisasi variabel waktu nyata.
  * Distribusi berkas mandiri luring tanpa ketergantungan server luar (*zero-dependency / offline-first*).
* **`wheresryan22/anatomy`**:
  * Transformasi konsep fungsional abstrak menjadi metafora mesin fisik isometrik dengan pembacaan telemetri langsung (*live instrument readouts*).
* **`GoogleChromeLabs/css-web-ui-demos`**:
  * Transisi antarmuka halus (*View Transitions API*), penataan letak responsif, dan integrasi elemen HTML di dalam kanvas 3D.

---

## 3. Desain Tata Letak Antarmuka (*Two-Page Spread Interface*)

```
+---------------------------------------------------------------------------------------------------------+
| [Mode Dosen / Fullscreen Sim]               AUDITING 3D LIVING LAB                  [Audio Kertas: ON]  |
+---------------------------------------------------+-----------------------------------------------------+
|                  HALAMAN KIRI                     |                    HALAMAN KANAN                    |
|             (Narrative & Cognition)               |               (Interactive 3D Engine)               |
|                                                   |                                                     |
| [Bab 9: Model Risiko Audit & Perencanaan Bukti]   | VIEWPORT 3D (R3F Canvas)                            |
|                                                   |                                                     |
| 1. Dilema Kasus Nyata:                            |   [Model A: Kubus COSO 3D / Model B: Piston ARM]    |
|    "Pabrik Sepeda Pinnacle Manufacturing          |                                                     |
|     mengalami lonjakan piutang tak tertagih."     |       /\  (Rotasi Orbit / Exploded View)            |
|                                                   |      /  \                                           |
| 2. Kotak "Tebak lalu Buktikan" (Interactive Flap):|     /____\  <-- Hotspot Komponen & Live Shader      |
|    "Jika Auditor menilai Pengendalian Internal    |                                                     |
|     sangat lemah (CR = 100%), apa yang terjadi    | CONTROLLER PANEL:                                   |
|     pada volume konfirmasi piutang (TDB)?"        | • Slider AAR: [==|=======] 5%                       |
|    [ Klik untuk Menyingkap Prediksi Anda ]        | • Slider IR : [======|===] 80%                      |
|                                                   | • Slider CR : [========|=] 90%                      |
| 3. Indikator Telemetri Formula:                   |                                                     |
|    PDR = AAR / (IR * CR)                          | OUTPUT DINAMIS:                                     |
|    PDR Hasil: 6.94% (Kategori: LOW)               | • Planned Detection Risk (PDR) : 0.0694             |
|                                                   | • Silinder Akumulasi Bukti     : TINGGI (MERAH)     |
+---------------------------------------------------+-----------------------------------------------------+
| [◀ Kembali: Bab 8 Materialitas]           Halaman 310 - 324         [Lanjut: Bab 10 Fraud ▶]            |
+---------------------------------------------------------------------------------------------------------+
```

---

## 4. Spesifikasi Objek 3D & Mekanika Simulasi

### Model 1: Dekomposisi Kubus Pengendalian Internal COSO (Rujukan Bab 11 Arens)
* **Visualisasi Spasial**:
  * Kubus modular $3 \times 5 \times 4$ segmen:
    * Dimensi Atas (Tujuan Entitas): *Operations*, *Reporting*, *Compliance*.
    * Dimensi Depan (Komponen Pengendalian): *Control Environment*, *Risk Assessment*, *Control Activities*, *Information & Communication*, *Monitoring*.
    * Dimensi Samping (Unit Organisasi): *Entity-Level*, *Division*, *Operating Unit*, *Function*.
* **Mekanika Interaksi**:
  * Tombol *"Urai Lapisan"* (*Exploded View*) memisahkan kubus secara vertikal; komponen *Control Environment* turun menjadi fondasi penopang utama (*umbrella foundation*).
  * 17 node titik cahaya mewakili 17 prinsip COSO. Menekan simpul prinsip akan membuka studi kasus mini terkait kepatuhan dan mitigasi salah saji material.

### Model 2: Mesin Hidrolik Model Risiko Audit & Bauran Bukti (Rujukan Bab 9 & 13 Arens)
* **Visualisasi Spasial**:
  * Sistem mesin hidrolik 3 piston penekan (*Acceptable Audit Risk* / $AAR$, *Inherent Risk* / $IR$, *Control Risk* / $CR$) dan 1 reservoir kaca fluida akumulasi bukti audit (*Planned Audit Evidence Accumulator*).
* **Formulasi Matematika Dinamis**:
  $$\text{Planned Detection Risk } (PDR) = \frac{AAR}{IR \times CR}$$
  $$\text{Planned Audit Evidence } (E) \propto \frac{1}{PDR} = \frac{IR \times CR}{AAR}$$
* **Perilaku Responsif**:
  * Peningkatan nilai $CR$ (kegagalan pengendalian) menyebabkan katup $PDR$ menyempit (*low detection risk*).
  * Permukaan fluida pada tabung bukti meningkat tajam, memicu indikator peringatan berwarna merah: *"Wajib memperluas Pengujian Terperinci Saldo (TDB) dan konfirmasi piutang!"*.

---

## 5. Lembar Kerja Perencanaan Bukti (*Evidence-Planning Worksheet*)

Simulasi 3D terhubung langsung dengan lembar kerja audit terintegrasi (mengadaptasi format studi kasus *Hillsburg Hardware Co.* pada Gambar 9-4 dan 16-7 buku Arens):

| Dimensi Audit Piutang Usaha (*Balance Objectives*) | Eksistensi (*Existence*) | Kelengkapan (*Completeness*) | Akurasi (*Accuracy*) | Pisah Batas (*Cutoff*) | Nilai Realisasi (*Realizable Value*) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Acceptable Audit Risk (AAR)** | Medium | Medium | Medium | Medium | Medium |
| **Inherent Risk (IR)** | Medium | Low | Low | Medium | Medium |
| **Control Risk - Sales (CR)** | Low | Low | High | Low | High |
| **Control Risk - Cash Receipts** | Low | Low | Low | Low | Low |
| **Hasil Uji Substantif Transaksi** | Efektif | Efektif | Defisiensi | Efektif | Defisiensi |
| **PLANNED DETECTION RISK (PDR)** | **MEDIUM** | **HIGH** | **LOW** | **MEDIUM** | **LOW** |
| **PLANNED AUDIT EVIDENCE (TDB)** | **SEDANG** | **RENDAH** | **TINGGI** | **SEDANG** | **TINGGI** |

Perubahan parameter pada kontrol 3D akan seketika memperbarui status warna sel tabel:
* **Hijau**: Risiko Terkendali / Bukti Minimal.
* **Kuning**: Risiko Menengah / Bukti Standar.
* **Merah**: Risiko Tinggi / Bukti Maksimal (Wajib Konfirmasi Eksternal & Inspeksi Fisik).

---

## 6. Arsitektur Kode Sumber & Struktur Komponen

```
arsitektur-modul-3d/
├── index.html                   // Berkas mandiri (Self-contained Single File)
├── css/
│   └── living-book-theme.css    // Gaya buku fisik, tipografi kertas, & transisi halaman
├── js/
│   ├── core/
│   │   ├── AuditRiskEngine.js   // Komputasi matematis ARM, PDR, dan Evidence Volume
│   │   └── StateManager.js      // Pengelola reaktivitas variabel simulasi
│   ├── components-3d/
│   │   ├── BookViewer.js        // Kanvas Three.js, pencahayaan kertas, dan kontrol kamera
│   │   ├── CosoCubeMesh.js      // Geometri modular kubus COSO dan logika exploded view
│   │   └── HydraulicEngine.js   // Visualisasi piston risiko dan reservoir bukti fluida
│   └── ui/
│       ├── PredictCard.js       // Logika interaksi "Tebak lalu Buktikan"
│       └── WorksheetTable.js    // Tabel interaktif Evidence-Planning Worksheet
```

---

## 7. Panduan Kualitas & Verifikasi Modul (*Quality Gates*)

Setiap modul pembelajaran interaktif 3D wajib lolos pengujian berikut sebelum didistribusikan kepada mahasiswa:

1. **Akurasi Konseptual Audit**:
   * Perhitungan $PDR$ mematuhi formula resmi $PDR = \frac{AAR}{IR \times CR}$ tanpa anomali pembagian nol.
   * Hubungan terbalik antara $PDR$ dan volume bukti (*evidence accumulation*) terbukti secara konsisten.
2. **Kepatuhan Pedagogis**:
   * Evaluasi dan penjelasan ilmiah terkunci rapat hingga mahasiswa menyelesaikan tebakan prediksi pada flap interaktif.
   * Teks eksplanasi pada halaman kiri tidak melebihi batas 3 kalimat per paragraf.
3. **Kinerja Teknis & Aksesibilitas**:
   * Berjalan lancar pada 60 FPS pada GPU terintegrasi laptop mahasiswa tanpa memicu panas berlebih (*overheating*).
   * Berkas bersifat mandiri (*offline-first*), dapat dieksekusi langsung tanpa ketergantungan koneksi internet.
   * Menyediakan *Teacher Mode* satu-klik untuk presentasi dosen di depan ruang kuliah.
