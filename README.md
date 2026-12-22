# Introduction to Machine Learning with Python

Repositori ini berisi reproduksi kode, ringkasan materi, dan penjelasan teoritis dari setiap bab buku **Introduction to Machine Learning with Python: A Guide for Data Scientists** karya **Andreas C. Müller & Sarah Guido** (O'Reilly Media).

Repositori ini disusun untuk memenuhi **Tugas 2 (Enrichment for Deep Learning Classes) — Individual Task**.

## Tujuan
- Memperdalam pemahaman konsep inti *Machine Learning* melalui reproduksi kode secara langsung.
- Menyediakan dokumentasi yang terstruktur berupa penjelasan teori untuk setiap implementasi kode menggunakan **Python** dan **scikit-learn**.
- Merangkum alur kerja praktis *data science*, mulai dari persiapan data, pemodelan, evaluasi, hingga pemrosesan teks.

## Daftar Isi & Ringkasan Bab

| No | File Notebook | Judul Bab | Ringkasan Materi |
| :--- | :--- | :--- | :--- |
| 1 | `01_Introduction.ipynb` | **Introduction** | Konsep dasar *machine learning* (*supervised* vs. *unsupervised*), pengenalan pustaka inti (`NumPy`, `SciPy`, `matplotlib`, `pandas`, `mglearn`), serta studi kasus pertama klasifikasi bunga Iris menggunakan *k-Nearest Neighbors* (*k-NN*). |
| 2 | `02_Supervised_Learning.ipynb` | **Supervised Learning** | Konsep generalisasi, *overfitting*, dan *underfitting*. Eksplorasi berbagai algoritma klasifikasi dan regresi: *k-NN*, *Linear Models* (OLS, Ridge, Lasso, Logistic Regression, LinearSVC), *Naive Bayes*, *Decision Trees*, *Random Forests*, *Gradient Boosting*, *Kernelized SVM*, *Neural Networks (MLP)*, serta estimasi ketidakpastian prediksi (`decision_function`, `predict_proba`). |
| 3 | `03_Unsupervised_Learning_and_Preprocessing.ipynb` | **Unsupervised Learning and Preprocessing** | Teknik *preprocessing* dan *scaling* (`StandardScaler`, `MinMaxScaler`, `RobustScaler`, `Normalizer`), reduksi dimensi dan ekstraksi fitur (`PCA`, `NMF`, `t-SNE`), serta algoritma *clustering* (`k-Means`, `Agglomerative Clustering`, `DBSCAN`) beserta evaluasinya. |
| 4 | `04_Representing_Data_and_Engineering_Features.ipynb` | **Representing Data and Engineering Features** | Representasi data dan rekayasa fitur (*feature engineering*): variabel kategorikal (*One-Hot Encoding*), *binning*/diskritisasi, interaksi & fitur polinomial, transformasi nonlinear univariat, seleksi fitur otomatis, dan pemanfaatan *expert knowledge*. |
| 5 | `05_Model_Evaluation_and_Improvement.ipynb` | **Model Evaluation and Improvement** | Teknik evaluasi dan *tuning* model: *cross-validation* (termasuk *Stratified k-Fold*), *Grid Search* dengan *cross-validation*, serta metrik evaluasi untuk klasifikasi biner, multikelas, dan regresi. |
| 6 | `06_Algorithm_Chains_and_Pipelines.ipynb` | **Algorithm Chains and Pipelines** | Menggabungkan tahapan *preprocessing* dan pemodelan ke dalam `Pipeline` dan `make_pipeline` untuk mencegah kebocoran data (*data leakage*), serta melakukan *grid search* lintas tahapan dan pemilihan model. |
| 7 | `07_Working_with_Text_Data.ipynb` | **Working with Text Data** | Pemrosesan data teks dengan studi kasus analisis sentimen ulasan film: *Bag-of-Words*, *stopwords*, *tf-idf*, *n-grams*, tokenisasi lanjutan (*stemming* & *lemmatization*), dan *topic modeling* menggunakan *Latent Dirichlet Allocation* (LDA). |
| 8 | `08_Wrapping_Up.ipynb` | **Wrapping Up** | Ringkasan konseptual mengenai pendekatan menyelesaikan masalah *machine learning*, peran *human in the loop*, transisi dari prototipe ke produksi, dasar pembuatan estimator kustom, serta arahan topik lanjutan. |

## Struktur Repositori

```text
Introduction-to-Machine-Learning-with-Python/
├── README.md
├── requirements.txt
├── 01_Introduction.ipynb
├── 02_Supervised_Learning.ipynb
├── 03_Unsupervised_Learning_and_Preprocessing.ipynb
├── 04_Representing_Data_and_Engineering_Features.ipynb
├── 05_Model_Evaluation_and_Improvement.ipynb
├── 06_Algorithm_Chains_and_Pipelines.ipynb
├── 07_Working_with_Text_Data.ipynb
└── 08_Wrapping_Up.ipynb
