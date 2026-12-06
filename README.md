# SPK Rekomendasi Tanaman: eksperimen SAW dan Naive Bayes

Repo ini berisi notebook eksperimen untuk artikel "Sistem Rekomendasi Tanaman Berbasis Simple Additive Weighting dan Naive Bayes" (Kelompok 9, mata kuliah Sistem Pengambilan Keputusan, Universitas Negeri Makassar).

Pertanyaan yang dijawab: kalau diberi tujuh nilai kondisi lahan (N, P, K, suhu, kelembapan, pH, curah hujan), seberapa akurat Naive Bayes dan SAW memilih tanaman yang benar, dan apa yang terjadi kalau keduanya dipakai bergantian.

## Isi

```
GANTI: nama-notebook.ipynb     seluruh eksperimen, dari data sampai evaluasi
data/crop_recommendation.csv   dataset (2.200 baris, 22 tanaman x 100 baris)
requirements.txt
```

## Yang dikerjakan di notebook

Urutannya mengikuti Bab Metode di artikel. GANTI: cocokkan daftar ini dengan judul bagian di notebook-mu.

1. Praproses dan eksplorasi data: nilai kosong, duplikat, pencilan dengan aturan IQR, korelasi antar fitur, dan uji Shapiro-Wilk untuk asumsi Naive Bayes.
2. Rentang optimum tiap tanaman dari persentil ke-10 sampai ke-90 datanya sendiri.
3. Bobot kriteria dengan metode Entropy.
4. SAW: deviasi terhadap rentang optimum, skor kesesuaian, lalu nilai preferensi.
5. Gaussian Naive Bayes untuk peluang tiap tanaman.
6. Alur berurutan: Naive Bayes memilih dua atau tiga kandidat, SAW meranking kandidat itu.
7. Validasi silang berstrata 5 lipatan x 3 ulangan. Rentang, bobot, dan parameter dihitung ulang dari data latih di tiap lipatan, supaya data uji tidak ikut memengaruhi model.
8. Pembanding: Decision Tree, Random Forest, KNN, dan SVM, dengan hyperparameter dicari hanya dari data latih.
9. Analisis sensitivitas (rentang persentil 25-75 dan 5-95, bobot sama rata), analisis kesalahan, dan uji Wilcoxon signed-rank.

## Menjalankan

Butuh Python 3.9 atau lebih baru dan Jupyter.

```
pip install -r requirements.txt
jupyter notebook
```

Lalu buka notebook-nya dan jalankan semua sel dari atas. Pembagian lipatan memakai `RepeatedStratifiedKFold` dengan `random_state=42`, jadi angkanya bisa direproduksi. GANTI: pastikan `requirements.txt` memuat semua pustaka yang di-import di notebook (kemungkinan pandas, numpy, scikit-learn, scipy, dan matplotlib).

## Angka utama

Akurasi top-1 pada validasi silang 5 x 3:

| Skenario | Top-1 |
|---|---|
| SAW saja | 0,9855 |
| Naive Bayes saja | 0,9947 |
| Naive Bayes 2 kandidat lalu SAW | 0,9871 |
| Naive Bayes 3 kandidat lalu SAW | 0,9858 |

Naive Bayes saja paling tinggi. Alur dua tahap sedikit di bawahnya, tapi tanaman yang benar selalu ada di dua kandidat dan hasilnya bisa dijelaskan per kriteria. Angka pembanding (Decision Tree, Random Forest, KNN, SVM) ada di Tabel 5 artikel.

## Batasan

- Dataset berasal dari luar Indonesia dan sangat bersih (tanpa nilai kosong atau pencilan), jadi akurasi tinggi belum tentu berlaku untuk lahan di sini.
- Rentang optimum diambil dari data, bukan dari standar agronomi, dan belum dicek pakar.
- Asumsi kenormalan Naive Bayes tidak terpenuhi menurut uji Shapiro-Wilk, tapi hasilnya tetap baik.
- Bobot Entropy tidak lebih baik daripada bobot sama rata pada data ini.

## Sumber data

Crop Recommendation Dataset oleh Atharva Ingle di Kaggle: https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset
