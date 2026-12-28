# Teknik-Optimasi-Analisis-Sensitivitas-

# Kajian Kritis Model Linear Programming: Penjualan Toko Anggrek Plastik

Implementasi komputasional untuk Ujian Akhir Semester mata kuliah **Teknik Optimasi**, Program Studi Sains Data, FMIPA, Universitas Negeri Surabaya.

Repositori ini mereproduksi dan mengevaluasi model *linear programming* (LP) dari artikel Wakiden dkk. (2024).

## Anggota Kelompok 10

| Nama | NIM |
|---|---|
| Frista Reynata Budi Atmaja | 23031554154 |
| Reiviena Bellia Agitha | 23031554143 |
| Darren Eduardo Manuel Simanjuntak | 23031554187 |

## Model

$$\max Z=\sum_{i=1}^{9} c_i x_i \quad \text{dengan} \quad \sum_{i=1}^{9} a_i x_i \le 35.000.000,\quad 0 \le x_i \le b_i$$

- $x_i$: jumlah unit produk ke-$i$
- $c_i$: laba per unit
- $a_i$: koefisien modal (mengikuti artikel)
- $b_i$: batas penjualan

## Hasil Utama

| Model | Hasil |
|---|---|
| Batas "≥" (seperti tertulis di artikel) | Tidak layak (*infeasible*) |
| Batas "≤" | Z\* = Rp419.428,57 (x4 = 60, x7 = 50, x8 = 26,29) |
| Solusi bilangan bulat | Z\* = Rp419.000 (x8 = 26) |
| Harga bayangan modal | 0,004286 per rupiah |

**Catatan:** koefisien modal pada artikel merupakan modal total (jumlah terjual × harga satuan), bukan modal per unit. Skenario dengan harga satuan sebagai modal per unit adalah asumsi kelompok.

## Isi Notebook

`UAS_TO_Kelompok_10_revisi.ipynb` berisi:

1. Data dari artikel
2. Uji model dengan batas "≥" dan "≤"
3. Rasio laba per rupiah modal
4. Simpleks tabel buatan sendiri
5. Analisis sensitivitas
6. Solusi bilangan bulat dan model perbaikan
7. Perbandingan skenario, alokasi modal, dan grafik

## Cara Menjalankan

**Google Colab:** unggah notebook, lalu pilih *Runtime* → *Run all*.

**Komputer lokal:**

```bash
pip install numpy pandas "scipy>=1.9" matplotlib jinja2 notebook
jupyter notebook UAS_TO_Kelompok_10_revisi.ipynb
```

## Referensi

Y. Wakiden, D. Wungguli, N. Achmad, dan N. Abbas, "Analisis Sensitivitas Model Linear Programming dalam Optimalisasi Penjualan Produk di Toko Anggrek Plastik," *Euler: Jurnal Ilmiah Matematika, Sains dan Teknologi*, vol. 12, no. 1, hlm. 82-89, 2024. DOI: [10.37905/euler.v12i1.21625](https://doi.org/10.37905/euler.v12i1.21625)
