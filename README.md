# Bengaluru Air Quality Index Trends Across Zones (2017–2023)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DevodG/bengaluru-aqi-zones-dev-aat/blob/main/DEV_AAT_Bengaluru_AQI.ipynb)

AAT mini project for **Data Exploration and Visualization (23CS5PCDEV)**, Department of Computer Science and Engineering, B. M. S. College of Engineering, Bengaluru (2026–27).

**Team:** Shantanu (1WA24CS264), Shashwat (1WA24CS268), Sakshee Jaiswal (1WA24CS250), Saranya (1WA24CS259)
**Guide:** Rachana S, Assistant Professor, BMSCE

## About

The project studies hourly Air Quality Index (AQI) readings from January 2017 to December 2023 for three Bengaluru monitoring stations that represent different land uses:

| Station | Zone type |
|---|---|
| Jayanagar 5th Block | Residential |
| BTM Layout | Mixed residential and commercial |
| Peenya | Industrial |

## Data

The `data/` folder holds the three station files from the OpenCity dataset [Bengaluru Hourly Air Quality Reports](https://data.opencity.in/dataset/bengaluru-hourly-air-quality-reports) (KSPCB / CPCB, Public Domain):

| File | Station |
|---|---|
| `d876781f-fe2d-4c5c-b8cc-48b107335b2d.csv` | Jayanagar 5th Block |
| `89e0bc19-3209-4ead-8197-741d620a1bed.csv` | BTM Layout |
| `24334749-f793-4e5d-ba0b-1f8e7f021d85.csv` | Peenya |

## Notebook

`DEV_AAT_Bengaluru_AQI.ipynb` runs the whole workflow:

1. Parsing the stacked monthly blocks of the raw files into one hourly table
2. Data cleaning: missing values, duplicates, invalid values, stuck-sensor runs (12 or more identical hours), short-gap interpolation, IQR outliers
3. Univariate, bivariate and multivariate analysis with Matplotlib and Seaborn
4. Central tendency, dispersion and non-parametric tests (Kruskal-Wallis, Friedman, Mann-Whitney)
5. COVID-19 lockdown and Diwali episode analysis

In Google Colab, click the badge above and choose **Runtime → Run all**. The notebook downloads the data files from this repository on its own.

To run it locally:

```bash
pip install -r requirements.txt
jupyter notebook DEV_AAT_Bengaluru_AQI.ipynb
```

## Key findings

- Mean hourly AQI: Jayanagar 77.4, BTM Layout 72.2, Peenya 70.7
- AQI peaks at about 9 PM in all three zones
- The monsoon is the cleanest season; winter is the worst for Jayanagar and BTM Layout, and March for Peenya
- AQI fell by 23–36% during the 2020 lockdown
- Diwali nights are 55–105 AQI points above normal nights in most years
