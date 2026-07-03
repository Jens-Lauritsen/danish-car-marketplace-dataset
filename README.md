# 🇩🇰 Danish Car Marketplace Dataset

A real-world dataset of **28,303 used car listings** scraped from the Danish market, last updated **June 5, 2026**. Designed for practicing data science on messy, real-world data.

> ⚠️ **This dataset is raw and uncurated.** Expect inconsistencies, mixed formats, and missing values — just like real data in the wild. A cleaned version is maintained in a [separate repository](#).

## 📊 Quick Stats

|                   |                                               |
| ----------------- | --------------------------------------------- |
| **Listings**      | 28,303                                        |
| **Columns**       | 17                                            |
| **Price range**   | 1,500 kr – 12,000,000 kr (median: 169,500 kr) |
| **Model years**   | 2006 – 2026 (mean: 2019)                      |
| **Mileage range** | 1,000 km – 2,019,000 km (mean: ~104,000 km)   |

### Fuel Type Distribution

| Fuel Type         | Count  |
| ----------------- | ------ |
| Benzin (Gasoline) | 10,711 |
| El (Electric)     | 10,439 |
| Diesel            | 4,530  |
| Plug-in Hybrid    | 2,171  |
| Hybrid            | 452    |

### Transmission

| Type      | Count  |
| --------- | ------ |
| Automatic | 18,858 |
| Manual    | 9,444  |

## 📁 Dataset Structure

The dataset is a single CSV file: [`raw_cars_filtered.csv`](./raw_cars_filtered.csv)

### Columns

| Column              | Description                             | Example                                             |
| ------------------- | --------------------------------------- | --------------------------------------------------- |
| `model`             | Full car model name (brand + variant)   | `VW Passat 2,0 TDi 170 Highline Variant DSG BMT 5d` |
| `pris`              | Formatted price string                  | `39.900 kr`                                         |
| `pris_int`          | Price as integer (DKK)                  | `39900`                                             |
| `modelar`           | Model year                              | `2011`                                              |
| `registrering`      | Registration date (month/year)          | `5/2011`                                            |
| `kilometertal`      | Mileage                                 | `365.000 km`                                        |
| `drivmiddel`        | Fuel / drivetrain type                  | `Diesel`, `El`, `Benzin`                            |
| `braendstofforbrug` | Fuel consumption                        | `18,9 km/l`                                         |
| `periodisk_afgift`  | Periodic tax                            | `Ejerafgift 4.960 kr/år`                            |
| `ydelse`            | Horsepower                              | `170 hk`                                            |
| `acceleration`      | 0–100 km/h time                         | `Accel. 8,8 sek`                                    |
| `geartype`          | Transmission type                       | `Automatisk gear` / `Manuelt gear`                  |
| `traekvaegt`        | Towing capacity                         | `1.800 kg trækvægt`                                 |
| `doere`             | Number of doors                         | `5`                                                 |
| `scraped_at`        | Timestamp when listing was scraped      | `2026-06-20 10:42:37`                               |
| `updated_at`        | Timestamp when listing was last updated | `2026-06-20 10:42:37`                               |
| `expires_at`        | Timestamp when listing expires          | `2026-12-17 10:42:37`                               |

### Note on Locale

The dataset uses **Danish number formatting**:

- Thousand separator: `.` (dot) → `242.000 km`
- Decimal separator: `,` (comma) → `18,9 km/l`
- Values embed units and labels: `70 hk`, `Ejerafgift 1.860 kr/år`, `Automatisk gear`

This is part of the cleaning challenge — you'll need to parse and normalize these fields before analysis.

## 🧹 Cleaning Challenges

This dataset is intentionally raw. Here's what you'll need to handle:

- **Parse numeric values** out of formatted strings (`"242.000 km"` → `242000`)
- **Handle Danish decimal/thousand separators** (`.` vs `,`)
- **Extract horsepower** from `"170 hk"`, acceleration from `"Accel. 8,8 sek"`, towing from `"1.800 kg trækvægt"`
- **Normalize fuel types** — group `El` / `Diesel` / `Benzin` / `Plug-in` / `Hybrid`
- **Parse dates** from `MM/YYYY` format
- **Handle missing values** (some fields are empty)
- **Detect and handle outliers** in price, mileage, and year

A **cleaned version** of this dataset (with parsed numerics, normalized categories, and fixed formatting) will be available in a separate repository.

## 💡 Project Ideas

### 1. Exploratory Data Analysis (EDA)

What does the Danish used car market look like? Explore distributions of prices, mileage, model years, and how they vary by brand, fuel type, and transmission.

### 2. Price Prediction

Build a regression model to predict listing price from features like model year, mileage, fuel type, horsepower, and transmission. Compare linear regression, tree-based models, and neural networks.

### 3. Diesel vs. Gasoline vs. Electric

With nearly equal counts of gasoline (10,711) and electric (10,439) cars, this is a great dataset for comparative analysis:

- How does depreciation differ between fuel types?
- What's the price premium for electric cars at different price points?
- How does mileage accumulation vary?

### 4. Depreciation Curves

Model how car value drops with age and mileage for different brands and fuel types. Does an electric car hold value differently than a diesel?

### 5. Brand & Model Analysis

- Which brands dominate the Danish market?
- What's the most popular car per price bracket?
- How do Danish preferences compare to other markets?

### 6. Data Cleaning Pipeline

Practice building a reproducible cleaning pipeline (Python/pandas, R/tidyverse, etc.) that handles the Danish locale quirks and produces clean, analysis-ready data.

### 7. Dashboard / Visualization

Create an interactive dashboard (Streamlit, Shiny, Tableau) exploring the Danish used car market by brand, fuel type, price range, and region.

## 🚀 Getting Started

```python
import pandas as pd

df = pd.read_csv("raw_cars_filtered.csv")

print(df.shape)
print(df.dtypes)
print(df["drivmiddel"].value_counts())
```

## 📝 License

This dataset is scraped from publicly available listings. Use it for educational and research purposes.

## 🔗 Related Repositories

- **Cleaned Dataset** — Coming soon

---

_Data last scraped: June 20, 2026. Expiry dates extend to December 2026._
