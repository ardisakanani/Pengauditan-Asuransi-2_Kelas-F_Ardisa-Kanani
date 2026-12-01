# Evaluasi Matematis *Upper Misstatement Bound* (UMB) — Fase III (Langkah 12–14)

Dokumen ini membedah secara sistematis langkah evaluasi hasil sampel *Monetary Unit Sampling* (MUS / PPS) merujuk pada metodologi **Arens, Elder, Beasley, & Hogan (Edisi ke-18, Bab 17, hal. 623–628)** dengan menggunakan input langsung dari **Kertas Kerja Eksekusi Langkah 11** pada Fase II.

---

## 1. Ringkasan Parameter & Input Kertas Kerja Eksekusi

Berdasarkan parameter perencanaan Fase I dan hasil pengujian substantif Fase II, data input untuk mesin evaluasi Fase III adalah sebagai berikut:

* **Nilai Buku Populasi ($BV_{\text{pop}}$):** $\$207,295$
* **Ukuran Sampel ($n$):** $32$ unit logis (dolar)
* **Interval Sampling ($I$):** 
  $$I = \frac{\$207,295}{32} \approx \$6,478$$
* **Risiko Salah Penerimaan ($\text{ARIA}$):** $10\%$
* **Salah Saji Dapat Ditoleransi ($\text{TM}$):** $\$15,000$

### Rekapitulasi Temuan Salah Saji (Dari Kertas Kerja Langkah 11)

Dari $32$ sampel yang diuji, dua item terbukti mengandung salah saji lebih saji (*overstatement*) aktual, sementara beda waktu (*cash in transit* pada `SMP-04`) dikeluarkan karena bukan salah saji klien:

| ID Sampel | Nama Debitur | Nilai Buku ($BV_i$) | Nilai Audit ($AV_i$) | Salah Saji ($BV_i - AV_i$) | Rasio *Tainting* ($t_i$) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **SMP-09** | PT Cakrawala Teknik | $\$12,500$ | $\$10,000$ | $\$2,500$ | $\frac{\$2,500}{\$12,500} = 20.0\%$ |
| **SMP-22** | PT Global Niaga | $\$5,400$ | $\$4,320$ | $\$1,080$ | $\frac{\$1,080}{\$5,400} = 20.0\%$ |
| *30 Item Lain* | *Sesuai / Beda Waktu* | — | — | $\$0$ | $0.0\%$ |

> **Catatan Kritis *Top-Stratum* (Item $\ge$ Interval):** 
> Perhatikan bahwa **SMP-09** memiliki nilai buku $\$12,500$, yang **lebih besar daripada interval sampling** ($I = \$6,478$). Dalam evaluasi matematis MUS, setiap item dengan nilai buku $BV_i \ge I$ telah diuji **100%** (pasti terpilih), sehingga salah sajinya **tidak diproyeksikan** dan **tidak dikenakan beban presisi tambahan (*incremental allowance*)**. Sebaliknya, **SMP-22** ($\$5,400 < \$6,478$) berasal dari populasi yang disampel sehingga harus diproyeksikan menggunakan persentase *tainting*-nya.

---

## 2. Langkah 12: Proyeksi Salah Saji (*Point Estimate*)

 Auditor menghitung estimasi titik salah saji (*projected misstatement*) untuk setiap kelompok strata:

1. **Kelompok Item $\ge$ Interval (`SMP-09`):**
   $$\text{Projected Misstatement}_1 = \$2,500 \quad (\text{100\% aktual, tanpa proyeksi})$$

2. **Kelompok Item $<$ Interval (`SMP-22`):**
   $$\text{Projected Misstatement}_2 = t_2 \times I = 20.0\% \times \$6,478 = \$1,295.60 \approx \$1,296$$

3. **Total *Point Estimate* Salah Saji Populasi:**
   $$\text{Total Point Estimate} = \$2,500 + \$1,296 = \$3,796$$

---

## 3. Langkah 13: Menghitung *Upper Misstatement Bound* (UMB)

Untuk mengantisipasi risiko sampling pada $\text{ARIA} = 10\%$, auditor menggunakan **Tabel Faktor Keyakinan MUS (Tabel 17-5 Arens)** untuk menentukan batas atas salah saji (*Upper Misstatement Bound* / UMB).

### A. Faktor Keyakinan (*Confidence Factors*) pada $\text{ARIA} = 10\%$

Dari tabel distribusi Poisson untuk *overstatement* pada risiko $10\%$:
* **Faktor untuk $0$ salah saji ($CF_0$):** $2.31$
* **Faktor untuk $1$ salah saji ($CF_1$):** $3.89$

*(Catatan: Karena `SMP-09` $\ge I$ dievaluasi terpisah sebagai item 100%, hanya terdapat **$1$ salah saji** yang dihitung dalam tabel probabilitas sampling, yaitu `SMP-22`).*

### B. Komponen 1: *Basic Precision* (Presisi Dasar)

*Basic Precision* adalah cadangan ketidakpastian sampling meskipun ditemukan nol salah saji dalam sampel:

$$\text{Basic Precision} = CF_0 \times I = 2.31 \times \$6,478 = \$14,964.18 \approx \$14,964$$

### C. Komponen 2: Salah Saji Terproyeksi & *Incremental Allowance* (Item $<$ Interval)

Untuk satu temuan salah saji di bawah interval (`SMP-22` dengan $t = 20\%$):

1. **Kenaikan Faktor Keyakinan ($\Delta CF_1$):**
   $$\Delta CF_1 = CF_1 - CF_0 = 3.89 - 2.31 = 1.58$$

2. **Batas Atas Sebelum Penyesuaian *Tainting*:**
   $$\text{Upper Bound (100\% tainting)} = \Delta CF_1 \times I = 1.58 \times \$6,478 = \$10,235.24$$

3. **Batas Atas Tertimbang *Tainting* ($t = 20\%$):**
   $$\text{Adjusted Bound}_2 = \$10,235.24 \times 20.0\% = \$2,047.05 \approx \$2,047$$

*(Secara ekuivalen, angka $\$2,047$ terdiri dari Proyeksi Salah Saji sebesar $\$1,296$ ditambah Incremental Allowance for Sampling Risk sebesar $\$751$).*

### D. Komponen 3: Salah Saji Item $\ge$ Interval (`SMP-09`)

Karena `SMP-09` ($\$12,500 \ge \$6,478$) tidak mengandung risiko sampling, salah sajinya ditambahkan secara langsung tanpa faktor pengali:

$$\text{Top-Stratum Misstatement} = \$2,500$$

---

## 4. Rekapitulasi Total *Upper Misstatement Bound* (UMB)

$$\text{UMB} = \text{Basic Precision} + \text{Adjusted Bound (Item } < I\text{)} + \text{Misstatement (Item } \ge I\text{)}$$

| Komponen Evaluasi UMB | Formula Matematis | Nilai Dolar |
| :--- | :--- | :---: |
| 1. *Basic Precision* ($0$ error) | $2.31 \times \$6,478$ | $\$14,964$ |
| 2. Temuan $<$ Interval (`SMP-22`, $t = 20\%$) | $(3.89 - 2.31) \times \$6,478 \times 20\%$ | $\$2,047$ |
| 3. Temuan $\ge$ Interval (`SMP-09`, $100\%$ diuji) | $\$2,500 \times 1.00$ | $\$2,500$ |
| **Total *Upper Misstatement Bound* (UMB)** | **$\sum \text{Komponen}$** | **$\$19,511$** |

---

## 5. Langkah 14: Keputusan Audit & Analisis Sensitivitas

### Perbandingan dengan *Tolerable Misstatement* ($\text{TM}$)

$$\text{UMB } (\$19,511) > \text{Tolerable Misstatement } (\$15,000) \implies \text{Selisih Kelebihan} = \$4,511$$

### Kesimpulan Audit & Tindakan Korektif (Arens, Hal. 627–628)

Karena **$\text{UMB}$ ($\$19,511$) melampaui $\text{TM}$ ($\$15,000$)**, auditor **tidak dapat menerima populasi nilai buku piutang sebesar $\$207,295$ sebagai wajar** pada tingkat risiko salah penerimaan $10\%$. Sesuai standar audit, auditor memiliki empat opsi tindakan:

1. **Mengusulkan Penyesuaian Audit (*Audit Adjustment*):** Meminta klien membukukan jurnal koreksi atas salah saji faktual yang ditemukan sebesar $\$3,580$ ($\$2,500 + \$1,080$). Jika klien menyetujui penyesuaian penuh atas `SMP-09` dan `SMP-22`, maka salah saji tersisa menjadi $\$0$, sehingga $\text{UMB}$ turun menjadi sebesar *Basic Precision* ($\$14,964 \le \$15,000$) dan populasi dapat diterima.
2. **Memperluas Ukuran Sampel ($n$):** Menambah jumlah sampel dolar sehingga memperkecil Interval Sampling ($I$) dan menurunkan *Basic Precision*.
3. **Mengubah Metode Evaluasi:** Mengevaluasi ulang menggunakan metode klasik variabel (*Difference* atau *Ratio Estimation*) jika tingkat salah saji diyakini lebih rendah daripada batas konservatif MUS.
4. **Modifikasi Opini Audit:** Menerbitkan opini Wajar Dengan Pengecualian (*Qualified*) atau Tidak Wajar (*Adverse*) apabila klien menolak menyesuaikan salah saji material tersebut.