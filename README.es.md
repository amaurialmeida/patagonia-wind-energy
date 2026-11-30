# 🌬️ Potencial eólico de la Patagonia — Chile y Argentina

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://patagonia-wind-energy.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | [Português](README.pt-BR.md) | Español — la app habla 10 idiomas (ver abajo).

**Investigación de campo independiente — análisis del potencial de energía eólica**
Punta Arenas · Puerto Natales · Río Gallegos · Puerto Williams · nov. 2024–oct. 2025
**Autor:** Amauri Almeida de Souza Junior

---

## ❓ Pregunta de investigación

> "¿Cuál es el potencial real de generación eólica en las ciudades más ventosas de la Patagonia y cómo la experiencia de campo refuerza los datos científicos sobre la fuerza y constancia de los Westerlies?"

**Respuesta:** las cuatro ciudades concentran un potencial instalable estimado de unos **9.500 MW** (Punta Arenas 4.200 · Río Gallegos 3.500 · Puerto Natales 1.800; Puerto Williams es un punto de referencia de viento extremo y no tiene cifra en MW). Vientos medios de 22–30 km/h y rachas de hasta 130 km/h, con factores de capacidad de **52–63 %** por ciudad en el tablero (la media mundial citada es ~35 %).

---

## 📊 Resumen de datos

| Ciudad | País | Viento medio | Racha máx. | Potencial | Factor de capacidad |
|---|---|---|---|---|---|
| Punta Arenas | 🇨🇱 Chile | 30.2 km/h | 130 km/h | 4,200 MW | 63 % |
| Río Gallegos | 🇦🇷 Argentina | 27.1 km/h | 100 km/h | 3,500 MW | 61 % |
| Puerto Natales | 🇨🇱 Chile | 26.8 km/h | 104 km/h | 1,800 MW | 55 % |
| Puerto Williams | 🇨🇱 Chile | 22.0 km/h | 95 km/h | — (punto de referencia) | 52 % |

| Indicador | Valor |
|---|---|
| Potencial instalable combinado (3 ciudades) | ≈ 9.500 MW (estimación del autor, no un estudio de viabilidad) |
| Factor de capacidad en el tablero | 52–63 % por ciudad (vs. ~35 % media mundial) |
| Período de campo | nov. 2024 – oct. 2025 (11 meses) |
| Datos de viento | Open-Meteo Historical API (reanálisis ERA5 del ECMWF), horarios, 2020–2024 |
| Simulador | 1–500 aerogeneradores × 2–8 MW; hogares a 4,2 MWh/año; CO₂ evitado a 0,42 t/MWh |

---

## 🔵 Hallazgos principales

- **Punta Arenas es la ciudad más ventosa** del estudio: 30,2 km/h de media, rachas de 130 km/h y el mayor potencial individual (4.200 MW).
- **Factores de capacidad de 52–63 %**, muy por encima de la media mundial citada (~35 %): cada MW instalado produciría mucho más que en una región convencional.
- **Estacionalidad:** vientos más fuertes en primavera-verano austral (oct–ene) y más débiles en otoño (abr–jun), con ≈15–20 % de diferencia entre extremos.
- **Recurso transfronterizo:** el mismo régimen de Westerlies cruza Chile y Argentina, lo que favorece planificación y transmisión coordinadas.
- **Ejemplo del simulador:** 100 aerogeneradores de 4 MW en Punta Arenas (FC 63 %) ⇒ ≈ 2.208 GWh/año.
- **Puerto Williams** es el punto de referencia de viento extremo: observación de campo (oct. 2025), incluido el terremoto M7+ del 2 de mayo de 2025.

---

## ⚙️ La física del viento

```
Densidad de potencia →  P/A = ½ · ρ · v³   (duplicar la velocidad da 8× más energía)
Densidad del aire    →  ~1,20 kg/m³ a nivel del mar
Westerlies           →  40°S–60°S, casi sin obstáculos sobre el océano
GWh/año              →  MW × N × FC × 8.760 h / 1000
```

---

## 🔬 Metodología

1. **Observación de campo** (nov. 2024–oct. 2025) en las cuatro ciudades.
2. **Datos de viento:** velocidades horarias de Open-Meteo (reanálisis ERA5) para Punta Arenas, Puerto Natales y Río Gallegos, 2020–2024.
3. **Contraste con la literatura:** Global Wind Atlas (DTU/Banco Mundial), MDPI Sustainability 2024 (DOI 10.3390/su16146082), nota técnica de BNP Paribas CIB sobre factores de capacidad.
4. **Potencial y factor de capacidad** por ciudad (estimaciones del autor).
5. **Simulador de aerogeneradores** interactivo.

---

## 🖥️ Resumen del tablero

Cinco pestañas: **Mapa y Análisis** (mapa Folium con círculos proporcionales a la velocidad media, series mensuales/anuales, rosa de los vientos) · **Metodología y Pipeline** (pipeline, física, simulador) · **Qué encontramos** · **En el campo** (fotos y notas por ciudad) · **Fuentes y créditos**.

### 🌐 10 idiomas nativos
Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`, RTL) · Ελληνικά (`el`) · Afrikaans (`af`)

El selector de idioma está en la parte superior de la app; la elección también se guarda en la URL (`?lang=xx`). El árabe se muestra de derecha a izquierda y los separadores decimales/de miles siguen a cada idioma. Todos los textos están en un archivo aparte, `translations.py`.

---

## ⚠️ Limitaciones conocidas / Transparencia

- **Factor de capacidad:** versiones anteriores de este README decían ">60 %". Los valores por ciudad en el tablero son 52–63 %; cite el rango.
- **CO₂ evitado:** un README anterior citaba ≈700.000 t/año con 20 % de aprovechamiento (≈1.900 MW). Con el factor del propio simulador (0,42 t/MWh) y FC ≈ 0,6, esa capacidad evitaría del orden de 4 Mt/año; las dos cifras no son coherentes. Use la fórmula del simulador y trate la cifra antigua como no verificada.
- **Naturaleza de los datos:** ERA5 es reanálisis, no medición de torre; el potencial en MW es una estimación del autor, no un estudio de viabilidad.
- **Puerto Williams** no tiene cifra en MW (solo punto de referencia).

---

## 🛠️ Tecnologías

Python 3.11 · Streamlit · Folium + streamlit-folium · Plotly · Pandas/NumPy · Pillow · Open-Meteo/ERA5 · Global Wind Atlas (referencia)

---

## 📁 Estructura del repositorio

```
patagonia-wind-energy/
├── app.py              # Tablero (5 pestañas, selector de idioma, simulador)
├── translations.py     # Todos los textos en 10 idiomas
├── requirements.txt
├── README.md · README.pt-BR.md · README.es.md
└── assets/campo/       # Fotos de campo
```

---

## 🚀 Ejecutar localmente

```bash
git clone https://github.com/amaurialmeida/patagonia-wind-energy.git
cd patagonia-wind-energy
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App en vivo:** [patagonia-wind-energy.streamlit.app](https://patagonia-wind-energy.streamlit.app/)

---

## 📚 Referencias

Open-Meteo Historical Weather API (ECMWF ERA5) · Global Wind Atlas (DTU/Banco Mundial) · MDPI Sustainability, DOI 10.3390/su16146082 · nota técnica eólica de BNP Paribas CIB · Climates to Travel / Weather Spark.

## 🔗 Enlaces académicos / profesionales

| Plataforma | Enlace |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portafolio ambiental

Parte del portafolio de investigación ambiental del autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2024–2026 · Amauri Almeida de Souza Junior · Investigación de campo independiente · Proyecto de portafolio
