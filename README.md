# PRCP-1018-BikeRental: Exploratory Data Analysis & Bike Sharing Demand Prediction

## 📌 Project Overview
Bike-sharing systems are a modern generation of traditional bike rentals where the process from membership, rental, and return has become automatic. This project performs an in-depth **Exploratory Data Analysis (EDA)** and predictive analysis on bike rental patterns based on environmental, seasonal, and temporal factors.

The primary objective is to analyze key drivers influencing bike demand and understand how rental behaviors vary across hours, days, seasons, and weather conditions.

---

## 📊 Dataset Overview
The analysis utilizes two primary datasets containing daily and hourly aggregated bike sharing records:

- **`day.csv`**: 731 records representing daily aggregated counts.
- **`hour.csv`**: 17,379 records representing hourly aggregated counts.

### Key Attributes
- **`dteday`**: Date of record
- **`season`**: Season identifier (`1`: Spring, `2`: Summer, `3`: Fall, `4`: Winter)
- **`yr`**: Year (`0`: 2011, `1`: 2012)
- **`mnth`**: Month (`1` to `12`)
- **`hr`**: Hour of the day (`0` to `23`, present in `hour.csv`)
- **`holiday`**: Whether the day is a holiday (`1`) or not (`0`)
- **`weekday`**: Day of the week (`0`: Sunday to `6`: Saturday)
- **`workingday`**: `1` if neither a weekend nor a holiday, `0` otherwise
- **`weathersit`**:
  - `1`: Clear, Few clouds, Partly cloudy
  - `2`: Mist + Cloudy, Mist + Broken clouds, Mist
  - `3`: Light Snow, Light Rain + Thunderstorm
  - `4`: Heavy Rain + Ice Pallets + Thunderstorm + Mist
- **`temp`**: Normalized temperature in Celsius
- **`atemp`**: Normalized feeling temperature in Celsius
- **`hum`**: Normalized humidity
- **`windspeed`**: Normalized wind speed
- **`casual`**: Count of casual users
- **`registered`**: Count of registered users
- **`cnt`**: Total count of rental bikes (`casual` + `registered`)

---

## 🔑 Key Insights & Workflow

1. **Data Cleaning & Preprocessing**:
   - Checked for missing values and duplicates.
   - Converted data types where necessary for temporal analysis.

2. **Exploratory Data Analysis (EDA)**:
   - **Seasonal & Monthly Trends**: Higher rental volumes observed during Summer and Fall months compared to Spring and Winter.
   - **Hourly Patterns**: Peak rental hours occur around commuting times (8:00 AM and 5:00 PM – 6:00 PM) on working days.
   - **Weather Impact**: Clear weather significantly boosts bike rental demand, while severe weather reduces rental counts drastically.
   - **User Dynamics**: Registered users dominate commute hours, whereas casual users peak during weekends and afternoons.

3. **Feature Correlations**:
   - Strong positive correlation between temperature (`temp` / `atemp`) and rental counts (`cnt`).
   - Inverse relationship between high humidity/wind speed and total rentals.

---

## 📁 Repository Structure

```text
├── .gitignore                   # Files to ignore in Git version control
├── README.md                    # Project documentation
├── PRCP-1018-BikeRental.ipynb   # Main Jupyter Notebook containing EDA & analysis
├── day.csv                      # Daily bike rental dataset
├── hour.csv                     # Hourly bike rental dataset
└── requirements.txt             # Python dependencies
