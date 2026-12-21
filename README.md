# Review Paper dan GitHub: Review Prediksi Risiko Putus Sekolah pada Siswa Sekolah Menengah Atas Menggunakan Machine Learning

**Nama:** Silmy Syufiana
**NPM:** 1052600070 
**Mata kuliah:** Implementasi AI – Pertemuan 11

---

## 1. Permasalahan

Putus sekolah merupakan salah satu permasalahan dalam dunia pendidikan yang dapat memengaruhi masa depan siswa. Salah satu tantangan yang dihadapi sekolah adalah mengidentifikasi siswa yang memiliki risiko putus sekolah sejak dini. Permasalahan tersebut dapat dibantu dengan penerapan Machine Learning. Review ini membahas penelitian tentang prediksi risiko putus sekolah pada siswa sekolah menengah dengan memperhatikan dua aspek, yaitu ketepatan prediksi dan keadilan algoritma. Keadilan algoritma penting agar sistem tidak menghasilkan prediksi yang merugikan kelompok siswa tertentu berdasarkan karakteristik demografisnya

**Jenis data:** data tabular

## 2. Referensi

| | |
|---|---|
| **Judul paper** | Examining the Algorithmic Fairness in Predicting High School Dropouts |
| **Penulis & tahun** | Chenguang Pan dan Zhou Zhang (2024) |
| **Jurnal / konferensi** | Proceedings of the 17th International Conference on Educational Data Mining, halaman 262–269 |
| **DOI / link paper** |  https://doi.org/10.5281/zenodo.12729810 |
| **Repositori GitHub** | https://github.com/cgpan/HSLSdropout |

## 3. Metode

Penelitian membandingkan empat algoritma Machine Learning yang memiliki karakteristik berbeda. Logistic Regression digunakan sebagai model dasar atau baseline. Random Forest yang menggabungkan sejumlah Decision Tree untuk menghasilkan prediksi, kemudian hasilnya digabungkan untuk menentukan klasifikasi akhir. XGBoost yang dapat digunakan untuk mempelajari pola yang kompleks pada data siswa. Dan SVM yang digunakan untuk membedakan siswa yang berisiko putus sekolah dan siswa yang tidak putus sekolah.

## 4. Alur Proses

1. **Data:** dataset High School Longitudinal Study of 2009 (HSLS:09) dari National Center for Education Statistics (NCES), Amerika Serikat.
2. **Pra-pemrosesan:** dari data tabular, memilih variabel prediktor dan target, membersihkan data, menangani nilai yang hilang dengan Multiple Imputation, membagi data menjadi 80% data latih dan 20% data uji, serta mengatasi ketidakseimbangan kelas menggunakan Borderline-SMOTE dan pembobotan kelas pada SVM.
3. **Pemodelan:** Model dilatih dengan empat algoritma Machine Learning untuk mengenali pola yang membedakan siswa yang pernah mengalami putus sekolah dan siswa yang tidak mengalami putus sekolah.
4. **Evaluasi:** Keempat model diuji menggunakan data uji terpisah. Kinerja model dibandingkan berdasarkan akurasi, precision, recall, dan AUC. Random Forest memperoleh akurasi tertinggi sebesar 82,5%, sedangkan SVM memperoleh nilai AUC tertinggi sebesar 0,788.

## 5. Kelebihan

- Menggunakan data cukup besar, yaitu 17.332 data siswa.
- Membandingkan empat algoritma Machine Learning.
- Menggunakan beberapa metrik evaluasi, seperti accuracy, precision, recall, dan AUC.
- Mempertimbangkan aspek keadilan model terhadap kelompok siswa yang berbeda.

## 6. Keterbatasan

- Data berasal dari Amerika Serikat sehingga belum tentu sesuai dengan kondisi siswa di Indonesia.
- Hasil prediksi masih memiliki keterbatasan. Akurasi tertinggi hanya 82,5%.
- Precision beberapa model masih rendah, misalnya Logistic Regression sebesar 29,4%, sehingga prediksi siswa yang berisiko putus sekolah masih dapat keliru.

## 7. Insight

Insight: Pemilihan algoritma memengaruhi hasil prediksi. Random Forest menghasilkan akurasi tertinggi (82,5%), sedangkan SVM memiliki recall (71,1%) dan AUC (0,788) tertinggi. Artinya, setiap algoritma memiliki keunggulan berbeda dalam mengidentifikasi siswa yang berisiko putus sekolah.

## 8. Uji Coba di Google Colab

**Notebook yang dicoba:** notebook HSLSdropout di Google Colab.
![image alt](https://github.com/silmysyu/review-m11-silmysyufiana/blob/main/Screenshot_2026-12-21-20-31-38-993_com.android.chrome.jpg)
![image alt](https://github.com/silmysyu/review-m11-silmysyufiana/blob/main/Screenshot_2026-12-21-20-31-11-636_com.android.chrome.jpg)
![image alt](https://github.com/silmysyu/review-m11-silmysyufiana/blob/main/Screenshot_2026-12-21-20-30-28-721_com.android.chrome.jpg)
![image alt](https://github.com/silmysyu/review-m11-silmysyufiana/blob/main/Screenshot_2026-12-21-20-29-40-293_com.android.chrome.jpg)
![image alt](https://github.com/silmysyu/review-m11-silmysyufiana/blob/main/Screenshot_2026-12-21-20-24-35-900_com.android.chrome.jpg)

## 9. Sumber

1. Pan, C., & Zhang, Z. (2024). Examining the Algorithmic Fairness in Predicting High School Dropouts. Proceedings of the 17th International Conference on Educational Data Mining, 262–269. https://doi.org/10.5281/zenodo.12729810
2. Pan, C., & Zhang, Z. (2024). HSLSdropout: Codes and Data for Examining the Algorithmic Fairness in Predicting High School Dropouts. GitHub. https://github.com/cgpan/HSLSdropout
