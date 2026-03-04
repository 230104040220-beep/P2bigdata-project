
# 🚀 Enterprise Batch Data Pipeline

**Batch Data Ingestion & Processing with Spark**
Program Studi Teknologi Informasi
UIN Antasari Banjarmasin

---

## 📌 Deskripsi Project

Project ini merupakan implementasi **Enterprise Batch Data Pipeline** menggunakan **PySpark** dalam lingkungan Linux (WSL).

Pipeline ini mensimulasikan proses data engineering pada perusahaan e-commerce:

* Load data transaksi (CSV)
* Data cleaning & validation
* Data transformation
* Business aggregation
* Penyimpanan ke Data Lake (Parquet)
* Partitioning untuk optimasi performa

Pipeline mengikuti konsep **Medallion Architecture (Raw → Clean → Curated)**.

---

## 🏗 Arsitektur Pipeline

```
CSV Source
   ↓
Raw Layer
   ↓
Cleaning & Validation
   ↓
Transformation
   ↓
Clean Layer (Parquet)
   ↓
Curated Layer (Aggregation)
   ↓
Partitioned Data Lake
```

---

## 🗂 Struktur Project

```
bigdata-project/
│
├── data/
│   ├── raw/
│   │   └── ecommerce_raw.csv
│   ├── clean/
│   │   ├── parquet/
│   │   └── partitioned_by_category/
│   └── curated/
│       ├── category_revenue/
│       ├── top_products/
│       └── avg_transaction/
│
├── logs/
│   └── batch_pipeline.log
│
├── scripts/
│   └── batch_pipeline_enterprise.py
│
├── venv/
└── README.md
```

---

## ⚙️ Teknologi yang Digunakan

* Python 3
* PySpark
* Apache Spark
* WSL (Ubuntu Linux)
* VS Code (Remote WSL)
* Parquet (Columnar Storage)

---

## 🧠 Konsep Big Data yang Diimplementasikan

### ✅ Batch Processing

Pemrosesan data dalam jumlah besar secara periodik.

### ✅ Distributed Computing

Spark membagi data ke banyak partisi dan memproses secara paralel.

### ✅ Medallion Architecture

* **Raw (Bronze)** → data mentah
* **Clean (Silver)** → data tervalidasi
* **Curated (Gold)** → data siap analitik

### ✅ Columnar Storage (Parquet)

* Ukuran file lebih kecil
* Query lebih cepat
* Mendukung compression

### ✅ Partitioning Strategy

Data dipartisi berdasarkan kolom `category` untuk:

* Query lebih cepat
* Mengurangi I/O
* Mendukung partition pruning

---

## 📥 Dataset

File yang digunakan:

```
data/raw/ecommerce_raw.csv
```

Minimal:

* 120.000+ baris
* Header tersedia
* Format tanggal: `yyyy-MM-dd`

Schema yang digunakan (explicit schema – production best practice):

* transaction_id (string)
* customer_id (string)
* product (string)
* category (string)
* price (double)
* quantity (integer)
* transaction_date (string → converted to date)

---

## ▶️ Cara Menjalankan Pipeline

### 1️⃣ Aktifkan Virtual Environment

```bash
source venv/bin/activate
```

### 2️⃣ Jalankan Script

```bash
python scripts/batch_pipeline_enterprise.py
```

---

## 📊 Output yang Dihasilkan

Saat pipeline berhasil, console akan menampilkan:

* Spark Version
* Total Raw Records
* Total Cleaned Records
* Top 5 Products
* Category Revenue
* Execution Time
* PIPELINE COMPLETED SUCCESSFULLY

---

## 💾 Output Storage

### Clean Layer

```
data/clean/parquet/
```

### Partitioned Data

```
data/clean/partitioned_by_category/
```

Contoh struktur:

```
category=Electronics/
category=Fashion/
```

### Curated Layer

```
data/curated/category_revenue/
data/curated/top_products/
data/curated/avg_transaction/
```

---

## 📈 Business Metrics yang Dihitung

1. Total Revenue per Category
2. Top 5 Products berdasarkan total quantity
3. Average Transaction Value per Customer

---

## 🔍 Optimasi yang Diterapkan

* Explicit schema (bukan inferSchema)
* dropDuplicates()
* dropna()
* Filter nilai negatif
* Columnar storage (Parquet)
* Partitioning by category
* Logging ke file
* Execution time tracking

---

## 📁 Logging

Log tersimpan di:

```
logs/batch_pipeline.log
```

Mencatat:

* Pipeline start
* Pipeline completion
* Status eksekusi

---

## 🎯 Checklist Validasi

Pastikan:

* ✅ Spark Session berjalan
* ✅ Data berhasil dibersihkan
* ✅ Parquet terbentuk
* ✅ Partition folder muncul
* ✅ Tidak ada error saat eksekusi
* ✅ Folder curated terisi

---

## 🏆 Enterprise Mindset yang Diterapkan

Project ini tidak hanya membuat script berjalan, tetapi:

* Tidak menimpa data mentah
* Menggunakan struktur data lake
* Menggunakan schema eksplisit
* Logging proses
* Optimasi storage
* Siap untuk scale ke cloud storage (S3, ADLS, GCS)

---

## 🏁 Status Keberhasilan

Jika muncul:

```
PIPELINE COMPLETED SUCCESSFULLY
```

dan folder berikut terbentuk:

```
data/clean/
data/curated/
```

maka praktikum dinyatakan:

> ✅ SUKSES (Enterprise Level)

---
