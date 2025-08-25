# CEA Power Data Processor ⚡📊

This Python project **automates the retrieval, cleaning, and structuring of India's power generation installed capacity data** published by the **Central Electricity Authority (CEA)**.  
It dynamically discovers the latest Excel files from the CEA website, processes them, and exports a structured dataset for analysis.

---

## 🚀 Features
- **Dynamic URL Discovery** → Scrapes the CEA website to automatically find the latest Excel reports.  
- **Resilient Downloading** → Includes retry logic and multiple URL patterns for reliability.  
- **Data Cleaning**:
  - Removes metadata, duplicate summaries, and empty rows.  
  - Keeps only valid numerical data.  
- **Region & State Mapping** → Automatically assigns each entry to its respective **Region** and **State**.  
- **Formatted Dataset**:
  - Standardized columns → `Date, Region, State, Sector, Coal, Gas, Diesel, Thermal Total, Nuclear, Hydro, RES, Total`.  
  - Adds missing states (like Ladakh) with placeholders for manual updates.  
- **Excel Export** → Saves the processed dataset as:  
  ```
  CEA_Power_Data_<Month>_<Year>.xlsx
  ```

---

## 📂 Output Example
The processed dataset looks like this:

| Date       | Region     | State   | Sector  | Coal | Gas | Diesel | Thermal Total | Nuclear | Hydro | RES | Total |
|------------|------------|---------|---------|------|-----|--------|---------------|---------|-------|-----|-------|
| 30-07-2025 | Northern   | Delhi   | State   | 1500 | 200 | 50     | 1750          | 0       | 300   | 400 | 2450  |
| 30-07-2025 | Western    | Gujarat | Private | 3200 | 0   | 0      | 3200          | 0       | 500   | 600 | 4300  |

---

## 🛠️ Installation & Usage

### 1. Clone Repository
```bash
git clone https://github.com/your-username/cea-power-data-processor.git
cd cea-power-data-processor
```

### 2. Install Dependencies
Make sure you have Python 3.8+ installed. Then:
```bash
pip install -r requirements.txt
```

`requirements.txt` should include:
```
pandas
requests
beautifulsoup4
openpyxl
```

### 3. Run the Script
```bash
python main.py
```

The script will:
1. Scrape the **CEA Installed Capacity Reports** page.  
2. Find the **latest Excel report**.  
3. Clean & transform the data.  
4. Save a structured `.xlsx` file in the current directory.

---

## 📊 Data Cleaning Logic
- Drops metadata rows (`Figures`, `Note`, `Hydro Power`, etc.).  
- Removes duplicate rows after `Total` / `Sub Total`.  
- Keeps only rows with numeric values in generation columns.  
- Assigns each row to a **Region** and **State** using a predefined mapping.  
- Adds placeholder rows for **Ladakh** (as CEA often groups it with J&K).  

---

## 📅 Example Run
```bash
============================================================
🚀 CEA POWER DATA PROCESSOR - DYNAMIC URL DISCOVERY
============================================================
🔍 Scraping CEA website for Excel file URLs...
📋 Found 5 Excel file URLs
📥 Attempting to download: https://cea.nic.in/.../IC_July_2025_allocation_wise_approved.xlsx
✅ Successfully downloaded July 2025 data
📊 Processing July 2025 data (500 initial rows)
🧹 After initial cleaning: 430 rows
📊 After filtering: 410 rows
➕ Added 3 Ladakh rows for manual filling
✅ Successfully saved: CEA_Power_Data_July_2025.xlsx
📈 Final data: 413 rows
📅 Data period: July 2025
```

---

## 📌 Notes
- If CEA changes their file naming convention, the script falls back to **constructed URL patterns** for recent months.  
- Rows for **Ladakh** are added with `0` values by default and require manual updates if needed.  

---

## 🤝 Contributing
Feel free to submit issues or pull requests if:
- CEA changes its website structure.  
- You want to extend functionality (e.g., saving to database, visualizations).  

---

## 📜 License
This project is licensed under the **MIT License** – free to use and modify.
