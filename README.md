# 🌬️ Patagonia Wind Energy Potential — Chile & Argentina

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://patagonia-wind-energy.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Languages:** English | [Português](README.pt-BR.md) | [Español](README.es.md) — the app itself speaks 10 languages (see below).

**Independent Field Research — Wind Energy Potential Analysis**
Punta Arenas · Puerto Natales · Río Gallegos · Puerto Williams · Nov 2024–Oct 2025
**Author:** Amauri Almeida de Souza Junior

---

## ❓ Research Question

> "What is the real wind energy generation potential in the windiest cities of Patagonia, and how does direct field experience reinforce the scientific data on the strength and consistency of the region's Westerlies?"

**Answer:** The four cities studied concentrate an estimated installable potential of about **9,500 MW** (Punta Arenas 4,200 · Río Gallegos 3,500 · Puerto Natales 1,800; Puerto Williams is a reference point for extreme wind and has no MW figure). Average winds of 22–30 km/h and gusts up to 130 km/h, with per-city capacity factors of **52–63 %** in the dashboard (the commonly cited world average is ~35 %).

---

## 📊 Data Summary

| City | Country | Avg. wind | Max gust | Potential | Capacity factor |
|---|---|---|---|---|---|
| Punta Arenas | 🇨🇱 Chile | 30.2 km/h | 130 km/h | 4,200 MW | 63 % |
| Río Gallegos | 🇦🇷 Argentina | 27.1 km/h | 100 km/h | 3,500 MW | 61 % |
| Puerto Natales | 🇨🇱 Chile | 26.8 km/h | 104 km/h | 1,800 MW | 55 % |
| Puerto Williams | 🇨🇱 Chile | 22.0 km/h | 95 km/h | — (reference point) | 52 % |

| Indicator | Value |
|---|---|
| Combined installable potential (3 cities) | ≈ 9,500 MW (author's estimate, not a feasibility study) |
| Capacity factor in the dashboard | 52–63 % per city (vs. ~35 % world average) |
| Field research period | Nov 2024 – Oct 2025 (11 months) |
| Wind data | Open-Meteo Historical API (ECMWF ERA5 reanalysis), hourly, 2020–2024 |
| Simulator | 1–500 turbines × 2–8 MW; households at 4.2 MWh/yr; CO₂ avoided at 0.42 t/MWh |

---

## 🔵 Key Findings

- **Punta Arenas is the windiest city** of the study: 30.2 km/h average, 130 km/h gusts and the highest single-city potential (4,200 MW).
- **Capacity factors of 52–63 %**, well above the ~35 % world average cited: each installed MW would produce far more than in a conventional region.
- **Seasonality:** winds peak in austral spring–summer (Oct–Jan) and are weakest in autumn (Apr–Jun), a ≈15–20 % difference between extremes.
- **A cross-border resource:** the same Westerlies regime crosses Chile and Argentina, which favors coordinated planning and transmission.
- **Simulator example:** 100 turbines × 4 MW in Punta Arenas (CF 63 %) ⇒ ≈ 2,208 GWh/year.
- **Puerto Williams** is the extreme-wind reference point: field observation (Oct 2025), including the M7+ earthquake of 2 May 2025.

---

## ⚙️ The Physics of Wind

```
Power density  →  P/A = ½ · ρ · v³   (doubling the speed gives 8× the energy)
Air density    →  ~1.20 kg/m³ at sea level
Westerlies     →  40°S–60°S, nearly unobstructed over open ocean
GWh/year       →  MW × N × CF × 8,760 h / 1000
```

---

## 🔬 Methodology

1. **Field observation** (Nov 2024–Oct 2025) in the four cities.
2. **Wind data:** hourly speeds from Open-Meteo (ERA5 reanalysis) for Punta Arenas, Puerto Natales and Río Gallegos, 2020–2024.
3. **Cross-check with literature:** Global Wind Atlas (DTU/World Bank), MDPI Sustainability 2024 (DOI 10.3390/su16146082), BNP Paribas CIB technical note on capacity factors.
4. **Potential and capacity factor** per city (author's estimates).
5. **Turbine simulator** (interactive).

---

## 🖥️ Dashboard Overview

Five tabs: **Map & Analysis** (Folium map with circles sized by mean speed, monthly/annual series, wind rose) · **Methodology & Pipeline** (pipeline, physics, turbine simulator) · **What We Found** · **In the Field** (photos and notes per city) · **Sources & Credits**.

### 🌐 10 native languages
Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`, RTL) · Ελληνικά (`el`) · Afrikaans (`af`)

A language selector sits at the top of the app; the choice is also kept in the URL (`?lang=xx`). Arabic is rendered right-to-left, and decimal/thousand separators follow each language. All text lives in a separate file, `translations.py`.

---

## ⚠️ Known Limitations / Transparency

- **Capacity factor:** earlier versions of this README said ">60 %". The dashboard's per-city values are 52–63 %; cite the range.
- **CO₂ avoided:** an earlier README quoted ≈700,000 t/yr for 20 % buildout (≈1,900 MW). With the simulator's own factor (0.42 t/MWh) and CF ≈ 0.6, that capacity would avoid on the order of 4 Mt/yr, so the two figures are not consistent; use the simulator's formula and treat the old number as unverified.
- **Data nature:** ERA5 is reanalysis, not tower measurements; the MW potential is the author's estimate, not a feasibility study.
- **Puerto Williams** has no MW figure (reference point only).

---

## 🛠️ Tech Stack

Python 3.11 · Streamlit · Folium + streamlit-folium · Plotly · Pandas/NumPy · Pillow · Open-Meteo/ERA5 · Global Wind Atlas (reference)

---

## 📁 Repository Structure

```
patagonia-wind-energy/
├── app.py              # Dashboard (5 tabs, language selector, turbine simulator)
├── translations.py     # All texts in 10 languages
├── requirements.txt
├── README.md · README.pt-BR.md · README.es.md
└── assets/campo/       # Field photos
```

---

## 🚀 Run Locally

```bash
git clone https://github.com/amaurialmeida/patagonia-wind-energy.git
cd patagonia-wind-energy
pip install -r requirements.txt
streamlit run app.py
```

🔗 **Live app:** [patagonia-wind-energy.streamlit.app](https://patagonia-wind-energy.streamlit.app/)

---

## 📚 References

Open-Meteo Historical Weather API (ECMWF ERA5) · Global Wind Atlas (DTU/World Bank) · MDPI Sustainability, DOI 10.3390/su16146082 · BNP Paribas CIB wind technical note · Climates to Travel / Weather Spark.

## 🔗 Academic / Professional Links

| Platform | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Environmental Portfolio

Part of the author's environmental research portfolio: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2024–2026 · Amauri Almeida de Souza Junior · Independent Field Research · Portfolio Project
