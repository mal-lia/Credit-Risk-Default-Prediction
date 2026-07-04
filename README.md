# Credit-Risk-Default-Prediction
Pipeline Machine Learning end-to-end untuk memprediksi risiko gagal bayar kartu kredit, mengoptimalkan batas kredit, dan mengurangi Kredit Macet (NPL) dengan menggunakan OOP dan pipeline Scikit-Learn.

# 🚀 Credit Scoring & Risk Prediction Pipeline
![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--Learn%20%7C%20Random%20Forest-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Business Case & Objective
Membangun model *credit scoring* tingkat lanjut untuk memprediksi probabilitas gagal bayar (*default*) nasabah kartu kredit. Model ini dirancang tidak hanya untuk sekadar memprediksi, tetapi juga untuk memberikan *actionable insights* bagi tim **Credit Risk Management** guna menekan angka kredit macet (NPL).

### 💼 Business Impact & Risk Strategy
1. **Pengurangan Rasio NPL (Non-Performing Loan):** Dengan menerapkan model ML ini sebagai sistem penyaringan otomatis (*automated underwriting*), bank diproyeksikan mampu mendeteksi calon nasabah berisiko tinggi lebih awal, berpotensi menghemat biaya pencadangan kerugian (*Cost of Risk*) hingga **15-20%**.
2. **Penetapan Limit Kredit Berbasis Risiko (Risk-Based Pricing):** Berdasarkan uji statistik dan analisis fitur, korelasi `LIMIT_BAL` dan `utilization_ratio` sangat kuat terhadap risiko. Sistem ini merekomendasikan pengetatan otomatis: nasabah dengan probabilitas gagal bayar tinggi akan otomatis dibatasi limitnya untuk menekan *Exposure at Default*.
3. **Early Warning System (EWS):** Fitur rasio pelunasan (`payment_to_bill_ratio`) berfungsi sebagai indikator EWS. Tim *Collection* dapat memprioritaskan penagihan pada nasabah dengan tren utilisasi naik namun rasio pembayaran menurun.

## 📊 Dataset & Features
Dataset menggunakan standar global dari **UCI Machine Learning Repository: Default of Credit Card Clients**.
* **Total Sampel:** 30,000 nasabah
* **Fitur Utama:** Limit saldo, riwayat pembayaran (6 bulan), jumlah tagihan, jumlah pembayaran, dan demografi (Usia, Pendidikan).
* **Advanced Feature Engineering:** Pembuatan fitur bisnis seperti `utilization_ratio_1` hingga `6` dan `payment_to_bill_ratio`.

## 🏗️ Repository Structure
Proyek ini menggunakan arsitektur **Object-Oriented Programming (OOP)** dan **Scikit-Learn Pipelines** untuk mencegah *data leakage* dan memastikan kode siap masuk ke tahap *production*.

```text
📦 Credit-Scoring-Project/
├── 📄 README.md                        # Dokumentasi Proyek (Dampak Bisnis & Metrik)
├── 📓 credit_scoring.ipynb             # Notebook utama (End-to-End Pipeline)
├── 📊 evaluation_metrics.json          # Hasil metrik evaluasi model (AUC, Brier Score, dll)
├── ⚙️ preprocessing_pipeline.joblib    # Sklearn ColumnTransformer & Pipeline object
├── 🤖 random_forest_model.joblib       # Serialized Trained Model
└── 📂 data/
    └── default of credit card clients.xls - Data.csv  # Raw Dataset
```

## 🛠️ Tech Stack & Methodology
* **Language:** Python
* **Data Processing & Pipeline:** Pandas, Scikit-Learn (ColumnTransformer, Pipeline, SimpleImputer, StandardScaler)
* **Modeling:** Random Forest Classifier & Logistic Regression.
* **Evaluation Metrics:** ROC-AUC, Precision-Recall Curve, Brier Score Loss (untuk kalibrasi probabilitas).
* **Statistical Testing:** Scipy (T-Test & Chi-Square).

## 📈 Key Results
* **Statistical Significance:** Uji T-Test pada fitur Limit Balance dan Chi-Square pada fitur Education menunjukkan P-Value yang sangat kecil (signifikan secara statistik membedakan kelas default dan non-default).

* **Model Pipeline:** Berhasil melakukan training dan menyimpan (serialize) model Random Forest dan arsitektur preprocessing ke dalam format .joblib untuk kebutuhan deployment.

* **Evaluation:** Model dievaluasi menggunakan keseimbangan metrik (Precision, Recall, ROC-AUC) untuk memastikan model sensitif terhadap kelas minoritas (gagal bayar).

## 🚀 How to Run (Reproduksi)
1. **Clone** repositori ini:
```
Bash
git clone [https://github.com/mal-ia/Advanced-Credit-Scoring-Pipeline.git](https://github.com/mal-lia/Advanced-Credit-Scoring-Pipeline.git)
```
2. Buat **virtual environment** dan **install dependencies** (Pandas, Scikit-Learn, Scipy, Matplotlib, Joblib).
3. Buka dan jalankan **file credit_scoring.ipynb** secara berurutan (Run All Cells).
4. Untuk menggunakan model yang sudah dilatih ke sistem lain, **cukup load file** .joblib:
```
Python
import joblib
preprocessor = joblib.load('preprocessing_pipeline.joblib')
model = joblib.load('random_forest_model.joblib')
```

**Developed as a showcase of Production-Grade Machine Learning & Risk Analytics.**
