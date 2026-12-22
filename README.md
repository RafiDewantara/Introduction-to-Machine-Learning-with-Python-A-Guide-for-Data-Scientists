# Introduction to Machine Learning with Python — Notebooks

Repositori ini berisi rangkaian Jupyter Notebook (`.ipynb`) dari **Chapter 1 hingga Chapter 8** berdasarkan buku *Introduction to Machine Learning with Python* (Andreas C. Müller & Sarah Guido). Seluruh notebook telah diseragamkan agar *self-contained*, *reproducible*, dan siap dijalankan langsung di Google Colab maupun Jupyter / VS Code.

## Fitur Utama
* **Self-Contained & Siap Jalan:** Setiap notebook dilengkapi bagian `## Setup` (termasuk instalasi `!pip install -q mglearn` bila diperlukan) sehingga bisa dijalankan secara mandiri tanpa bergantung pada notebook lain.
* **Reproducible:** Menggunakan `random_state=0` di eksperimen dan pembagian data utama agar hasil konsisten.
* **Penjelasan Terstruktur:** Dilengkapi ringkasan teori, rumus matematis LaTeX, *callout* peringatan (`> **Important:**`) untuk konsep krusial seperti *data leakage*, serta visualisasi pendukung.

## Daftar Notebook

| Chapter | Topik | File Notebook | Ringkasan Materi |
| :--- | :--- | :--- | :--- |
| **1** | Introduction | `01.introduction.ipynb` | Pengantar `scikit-learn`, dataset Iris, `train_test_split`, *pair plot*, dan model `KNeighborsClassifier`. |
| **2** | Supervised Learning | `02.supervised_learning.ipynb` | *Model complexity* k-NN, *Linear Models* (`LinearRegression`, `Ridge`, `Lasso`, `LogisticRegression`), *Decision Tree*, `RandomForest`, dan `GradientBoosting`. |
| **3** | Unsupervised Learning & Preprocessing | `03.unsupervised_learning_and_preprocessing.ipynb` | *Scaling* (`StandardScaler`, `MinMaxScaler`), reduksi dimensi (`PCA`), serta *clustering* (`KMeans`). |
| **4** | Representing Data & Engineering Features | `04.representing_data_and_engineering_features.ipynb` | *One-Hot Encoding*, fitur polinomial & interaksi (`PolynomialFeatures`), serta seleksi fitur otomatis (`SelectPercentile`). |
| **5** | Model Evaluation & Improvement | `05.model_evaluation_and_improvement.ipynb` | *Cross-Validation*, `GridSearchCV`, *Confusion Matrix*, *Precision*, *Recall*, *F1-Score*, dan *ROC-AUC*. |
| **6** | Algorithm Chains & Pipelines | `06.algorithm_chains_and_pipelines.ipynb` | Mencegah *data leakage*, `Pipeline`, `make_pipeline`, *grid search* dengan notasi `step__param`, dan perbandingan multi-model. |
| **7** | Working with Text Data | `07.working_with_text_data.ipynb` | *Bag-of-Words* (`CountVectorizer`), pembobotan `TfidfVectorizer`, serta klasifikasi teks dengan `Pipeline`. |
| **8** | Wrapping Up | `08.wrapping_up.ipynb` | Membuat *custom transformer* (`BaseEstimator`, `TransformerMixin`) dan menyimpan/memuat model dengan `joblib`. |

## Cara Menggunakan

### 1. Google Colab
Buka salah satu file `.ipynb` di atas pada repositori GitHub Anda, lalu klik badge **Open in Colab** di bagian atas notebook. Jalankan sel secara berurutan atau pilih **Runtime → Run all**.

*(Catatan: Anda dapat mengganti URL di badge `Open in Colab` pada masing-masing notebook agar mengarah langsung ke `<username>/<repo>/blob/main/<nama_file>.ipynb` milik Anda.)*

### 2. Lokal (Jupyter / VS Code)
```bash
git clone https://github.com/<username>/<repo>.git
cd <repo>
pip install numpy pandas matplotlib scikit-learn mglearn joblib
jupyter notebook
```

## Referensi
* Müller, A. C., & Guido, S. (2016). *Introduction to Machine Learning with Python: A Guide for Data Scientists*. O'Reilly Media.
