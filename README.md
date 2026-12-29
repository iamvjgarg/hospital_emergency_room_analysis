# 🏥 Hospital Emergency Room Analysis – Excel Dashboard

An interactive Excel dashboard analysing 9,216 emergency room visits from April 2023 to October 2024. It covers patient volume, waiting times, satisfaction, admissions and department referrals.

![Hospital Emergency Room Dashboard](Hospital_Emergency_Room_Dashboard.png)

*The image shows April 2023. Use the year and month slicers to change the view.*

## 🎯 Objective

To help a hospital see how busy its emergency room is, how long patients wait, and where they are referred.

## 💡 Key Insights

Based on the full dataset:

- **Most patients wait more than 30 minutes.** Only 41% were seen within 30 minutes, and the average wait was 35.3 minutes.
- **Long waits are constant, not seasonal.** The monthly average stayed between 34.1 and 36.7 minutes.
- **Waits are similar across departments, weekdays and hours of the day**, so no single busy period explains them.
- **59% of patients had no department referral.** Among those referred, General Practice was the largest group (48%), followed by Orthopedics (26%).
- **Admissions are evenly split**, with 50% of patients admitted.
- **Satisfaction averages 5.0 out of 10**, but only 27% of patients gave a score, so this may not represent everyone.

## ✅ Recommendations

- Review the overall patient flow rather than only adding staff at peak times, since waits are long throughout the day.
- Track the share of patients seen within 30 minutes as a monthly target.
- Collect more satisfaction scores before making decisions based on them.

## 📊 What the Dashboard Shows

- Number of patients, average wait time and satisfaction score, with daily trends
- Admitted and not admitted patients
- Patients seen within 30 minutes
- Patients by age group, gender and department referral
- Year and month slicers

## 🛠️ Tools and Skills

- **Power Query:** data cleaning and transformation
- **Power Pivot:** data model, calendar table and calculated columns
- **Pivot tables and charts:** summaries and visuals
- **Slicers:** interactive filtering

## 🧹 Data Preparation

- Standardised gender values (Male/M and Female/F)
- Removed a duplicate admission column
- Changed admission values from true/false to Admitted/Not Admitted
- Split the admission date and time into separate columns
- Grouped ages into 10-year bands
- Marked each visit as on time (30 minutes or less) or delayed

## 📁 Files

| File | Description |
|---|---|
| `Hospital_ER_Dashboard.xlsx` | Excel workbook with the dashboard |
| `Hospital Emergency Room Data.csv` | Raw data |
| `Hospital_Emergency_Room_Dashboard.png` | Dashboard image |
| `Hospital_Logo.png` | Logo used in the dashboard |

## ▶️ How to Use

1. Download `Hospital_ER_Dashboard.xlsx` and open it in desktop Excel for Windows.
2. Use the year and month slicers to filter the dashboard.
3. To refresh the data, download the CSV as well. Then go to **Data → Get Data → Data Source Settings → Change Source** and select it.
