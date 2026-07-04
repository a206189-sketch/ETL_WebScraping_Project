# 🕸️ Pokemon Web Scraping & Data Cleaning

> A Python-based web scraping project that collects Pokémon product data from Scrapeme.live, performs data cleaning with Pandas, visualizes the dataset, and exports clean CSV files.

---

# 📖 Project Overview

This project demonstrates a complete web scraping workflow using Python.

It scrapes Pokémon product information from the Scrapeme website, extracts additional product details, cleans the collected data, visualizes the results before and after cleaning, and exports the processed dataset for further analysis.

---

# ✨ Features

- 🌐 Scrape product information from multiple web pages
- 📦 Collect product details including:
  - Product Name
  - Price
  - Product URL
  - Image URL
  - Category
  - Tag
  - Stock Status
  - Description
- 🧹 Perform data cleaning using Pandas
- 📊 Visualize data before and after cleaning
- 💾 Export datasets into CSV format

---

# 🛠 Technologies Used

- Python
- Requests
- BeautifulSoup4
- Pandas
- Matplotlib

---

# 📂 Project Structure

```
Pokemon-Web-Scraping
│
├── scraper.py
├── scrapeme_raw_data.csv
├── scrapeme_cleaned_data.csv
├── README.md
└── images/ (Optional screenshots)
```

---

# 🚀 Workflow

## Step 1 — Web Scraping

- Scrape product information from 10 pages
- Collect:
  - Product Name
  - Price
  - Product URL
  - Image URL

---

## Step 2 — Product Detail Scraping

Visit every product page and extract:

- Category
- Tag
- Stock Availability
- Product Description

---

## Step 3 — Data Cleaning

The dataset is cleaned by:

- Removing the £ currency symbol
- Converting prices into numeric values
- Removing duplicate records
- Handling missing values
- Shortening long descriptions

---

## Step 4 — Data Visualization

Visualizations include:

- 📈 Scraping Progress
- 📊 Price Distribution (Before Cleaning)
- 📊 Price Distribution (After Cleaning)
- 📦 Boxplot (Before Cleaning)
- 📦 Boxplot (After Cleaning)

---

## Step 5 — Export Dataset

Generate two datasets:

- scrapeme_raw_data.csv
- scrapeme_cleaned_data.csv

---

# 📊 Dataset Information

Each record contains:

| Column |
|---------|
| Product Name |
| Price |
| Product URL |
| Image URL |
| Category |
| Tag |
| Stock |
| Description |

---

# ▶️ Installation

Clone the repository

```bash
git clone https://github.com/a206189-sketch/Pokemon-Web-Scraping.git
```

Install required libraries

```bash
pip install requests beautifulsoup4 pandas matplotlib
```

Run the project

```bash
python scraper.py
```

---

# 📈 Output

The project generates:

- Raw dataset
- Cleaned dataset
- Progress visualization
- Price distribution charts
- Boxplots

---

# 🎯 Learning Outcomes

Through this project, I learned:

- Web scraping using BeautifulSoup
- Sending HTTP requests with Requests
- HTML parsing
- Data cleaning using Pandas
- Data visualization using Matplotlib
- Exporting structured datasets into CSV format

---

# 🔮 Future Improvements

- Multi-threaded scraping
- Retry mechanism for failed requests
- Logging system
- Data analysis dashboard
- Automatic scheduling
- Interactive visualization using Plotly

---

# ⚠ Disclaimer

This project is developed for educational purposes only.

The scraped data belongs to the original website owners.

---

# 👨‍💻 Author

**LUO CHAOZHAO**

Software Engineering Student

Universiti Kebangsaan Malaysia (UKM)

GitHub:

https://github.com/a206189-sketch
