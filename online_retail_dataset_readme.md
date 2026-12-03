# 🛒 Online Retail Dataset & Data Cleaning Pipeline

Welcome to the repository for the **Online Retail Dataset**. This repository contains both the untouched raw historical transaction data and a preprocessed, analysis-ready version prepared for database design and exploratory data analysis (EDA).

---

## 📁 Repository Structure

```text
├── data/
│   ├── raw/                  # Untouched historical CSV data
│   └── preprocessed/              # Processed dataset after anomaly handling
├── notebooks/
│   └── main.ipynb            # Python notebook for data inspection & cleaning
└── README.md
```

---

## 📊 Dataset Overview

All available historical transaction data is consolidated into a single CSV file. 

### Data Schema (Columns Provided)

| Column Name | Description |
| :--- | :--- |
| **`Invoice`** | Unique identifier assigned to each transaction/invoice. |
| **`StockCode`** | Unique product (item) code assigned to each distinct product. |
| **`Description`** | Product (item) name or description. |
| **`Quantity`** | The quantities of each product (item) per transaction. |
| **`InvoiceDate`** | The date and time when each transaction was generated. |
| **`Price`** | Unit price of the product (in Sterling / currency unit). |
| **`Customer ID`** | Unique identifier assigned to each customer. |
| **`Country`** | The name of the country where each customer resides. |

---

## 🧹 Data Versions

### 1. Raw Data (`data/raw/`)
* **Status:** Untouched / Original state.
* Contains all original historical records without any filtering, imputation, or formatting adjustments.

### 2. preprocessed Data (`data/preprocessed/`)
* **Status:** Processed & Validated.
* Prepared through a rigorous data inspection and cleaning pipeline before database ingestion.

---

## 🔍Analisis Data & Anomali (Data Analysis & Anomaly Handling)

Sebelum mendesain database, tim memeriksa data mentah menggunakan Python (`main.ipynb`). Pemeriksaan menemukan **20 jenis anomali**. Tiap anomali ditangani menurut solusi penanganan yang dianggap oleh tim paling sesuai. Pembersihan akhirnya mengurangi data sebanyak **40.302 baris**.

### Overview Anomali dan Penanganannya

*(Silakan lengkapi tabel di bawah ini dengan detail 20 anomali yang ditemukan di `main.ipynb`)*

| No. | Jenis Anomali (Anomaly Type) | Deskripsi / Contoh Kasus | Solusi Penanganan (Handling Strategy) | Dampak Baris (Row Impact) |
| :--- | :--- | :--- | :--- | :--- |
| 1 | *Contoh: Missing Customer ID* | *Transaksi tanpa ID pelanggan* | *Dihapus / Diisi dengan 'Guest'* | *-X baris* |
| 2 | *Contoh: Negative Quantity* | *Transaksi retur / pembatalan (Invoice diawali 'C')* | *Dipisahkan ke tabel retur / dihapus* | *-Y baris* |
| 3 | *Contoh: Zero or Negative Price* | *Harga barang $\le 0$* | *Dihapus dari dataset utama* | *-Z baris* |
| ... | ... | ... | ... | ... |
| 20 | *[Anomali ke-20]* | *[Deskripsi]* | *[Solusi]* | *[Dampak]* |
| **Total** | **20 Jenis Anomali** | **Keseluruhan proses pembersihan** | **Diterapkan pada `main.ipynb`** | **-40.302 baris** |

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/username/repository-name.git
   ```
2. **Explore the cleaning process:**
   Open `notebooks/main.ipynb` using Jupyter Notebook or VS Code to review the step-by-step anomaly detection and cleaning scripts.
3. **Load the data:**
   Use the preprocessed CSV file in `data/preprocessed/` for downstream database modeling, SQL queries, or business intelligence dashboards.
