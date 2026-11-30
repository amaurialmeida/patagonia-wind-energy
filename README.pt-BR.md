# 🌬️ Potencial Eólico da Patagônia — Chile e Argentina

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://patagonia-wind-energy.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | Português | [Español](README.es.md) — o app em si fala 10 idiomas (veja abaixo).

**Pesquisa de campo independente — análise do potencial de energia eólica**
Punta Arenas · Puerto Natales · Río Gallegos · Puerto Williams · nov/2024–out/2025
**Autor:** Amauri Almeida de Souza Junior

---

## ❓ Pergunta de pesquisa

> "Qual é o potencial real de geração eólica nas cidades mais ventosas da Patagônia e como a experiência de campo reforça os dados científicos sobre a força e a constância dos Westerlies?"

**Resposta:** as quatro cidades concentram um potencial instalável estimado de cerca de **9.500 MW** (Punta Arenas 4.200 · Río Gallegos 3.500 · Puerto Natales 1.800; Puerto Williams é ponto de referência de vento extremo e não tem valor em MW). Ventos médios de 22–30 km/h e rajadas de até 130 km/h, com fatores de capacidade de **52–63 %** por cidade no painel (a média mundial citada é ~35 %).

---

## 📊 Resumo dos dados

| Cidade | País | Vento médio | Rajada máx. | Potencial | Fator de capacidade |
|---|---|---|---|---|---|
| Punta Arenas | 🇨🇱 Chile | 30.2 km/h | 130 km/h | 4,200 MW | 63 % |
| Río Gallegos | 🇦🇷 Argentina | 27.1 km/h | 100 km/h | 3,500 MW | 61 % |
| Puerto Natales | 🇨🇱 Chile | 26.8 km/h | 104 km/h | 1,800 MW | 55 % |
| Puerto Williams | 🇨🇱 Chile | 22.0 km/h | 95 km/h | — (ponto de referência) | 52 % |

| Indicador | Valor |
|---|---|
| Potencial instalável combinado (3 cidades) | ≈ 9.500 MW (estimativa do autor, não é estudo de viabilidade) |
| Fator de capacidade no painel | 52–63 % por cidade (vs. ~35 % média mundial) |
| Período de campo | nov/2024 – out/2025 (11 meses) |
| Dados de vento | Open-Meteo Historical API (reanálise ERA5 do ECMWF), horários, 2020–2024 |
| Simulador | 1–500 turbinas × 2–8 MW; domicílios a 4,2 MWh/ano; CO₂ evitado a 0,42 t/MWh |

---

## 🔵 Principais achados

- **Punta Arenas é a cidade mais ventosa** do estudo: 30,2 km/h de média, rajadas de 130 km/h e o maior potencial individual (4.200 MW).
- **Fatores de capacidade de 52–63 %**, bem acima da média mundial citada (~35 %): cada MW instalado produziria muito mais que em uma região convencional.
- **Sazonalidade:** ventos mais fortes na primavera-verão austral (out–jan) e mais fracos no outono (abr–jun), diferença de ≈15–20 % entre extremos.
- **Recurso transfronteiriço:** o mesmo regime de Westerlies atravessa Chile e Argentina, o que favorece planejamento e transmissão coordenados.
- **Exemplo do simulador:** 100 turbinas de 4 MW em Punta Arenas (FC 63 %) ⇒ ≈ 2.208 GWh/ano.
- **Puerto Williams** é o ponto de referência de vento extremo: observação de campo (out/2025), incluindo o terremoto M7+ de 2 de maio de 2025.

---

## ⚙️ A física do vento

```
Densidade de potência →  P/A = ½ · ρ · v³   (dobrar a velocidade rende 8× mais energia)
Densidade do ar       →  ~1,20 kg/m³ ao nível do mar
Westerlies            →  40°S–60°S, quase sem obstáculos sobre o oceano
GWh/ano               →  MW × N × FC × 8.760 h / 1000
```

---

## 🔬 Metodologia

1. **Observação de campo** (nov/2024–out/2025) nas quatro cidades.
2. **Dados de vento:** velocidades horárias do Open-Meteo (reanálise ERA5) para Punta Arenas, Puerto Natales e Río Gallegos, 2020–2024.
3. **Confronto com a literatura:** Global Wind Atlas (DTU/Banco Mundial), MDPI Sustainability 2024 (DOI 10.3390/su16146082), nota técnica da BNP Paribas CIB sobre fatores de capacidade.
4. **Potencial e fator de capacidade** por cidade (estimativas do autor).
5. **Simulador de turbinas** interativo.

---

## 🖥️ Visão geral do painel

Cinco abas: **Mapa e Análise** (mapa Folium com círculos proporcionais à velocidade média, séries mensais/anuais, rosa dos ventos) · **Metodologia e Pipeline** (pipeline, física, simulador) · **O que encontramos** · **Em campo** (fotos e notas por cidade) · **Fontes e créditos**.

### 🌐 10 idiomas nativos
Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`, RTL) · Ελληνικά (`el`) · Afrikaans (`af`)

O seletor de idioma fica no topo do app; a escolha também é mantida na URL (`?lang=xx`). O árabe é exibido da direita para a esquerda e os separadores decimais/milhares seguem cada idioma. Todos os textos ficam em um arquivo separado, `translations.py`.

---

## ⚠️ Limitações conhecidas / Transparência

- **Fator de capacidade:** versões anteriores deste README diziam ">60 %". Os valores por cidade no painel são 52–63 %; cite o intervalo.
- **CO₂ evitado:** um README anterior citava ≈700.000 t/ano para 20 % de aproveitamento (≈1.900 MW). Com o fator do próprio simulador (0,42 t/MWh) e FC ≈ 0,6, essa capacidade evitaria algo da ordem de 4 Mt/ano; os dois números não são coerentes. Use a fórmula do simulador e trate o número antigo como não verificado.
- **Natureza dos dados:** ERA5 é reanálise, não medição de torre; o potencial em MW é estimativa do autor, não estudo de viabilidade.
- **Puerto Williams** não tem valor em MW (apenas ponto de referência).

---

## 🛠️ Tecnologias

Python 3.11 · Streamlit · Folium + streamlit-folium · Plotly · Pandas/NumPy · Pillow · Open-Meteo/ERA5 · Global Wind Atlas (referência)

---

## 📁 Estrutura do repositório

```
patagonia-wind-energy/
├── app.py              # Painel (5 abas, seletor de idioma, simulador)
├── translations.py     # Todos os textos em 10 idiomas
├── requirements.txt
├── README.md · README.pt-BR.md · README.es.md
└── assets/campo/       # Fotos de campo
```

---

## 🚀 Executar localmente

```bash
git clone https://github.com/amaurialmeida/patagonia-wind-energy.git
cd patagonia-wind-energy
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App ao vivo:** [patagonia-wind-energy.streamlit.app](https://patagonia-wind-energy.streamlit.app/)

---

## 📚 Referências

Open-Meteo Historical Weather API (ECMWF ERA5) · Global Wind Atlas (DTU/Banco Mundial) · MDPI Sustainability, DOI 10.3390/su16146082 · nota técnica eólica da BNP Paribas CIB · Climates to Travel / Weather Spark.

## 🔗 Links acadêmicos / profissionais

| Plataforma | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portfólio ambiental

Parte do portfólio de pesquisa ambiental do autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2024–2026 · Amauri Almeida de Souza Junior · Pesquisa de campo independente · Projeto de portfólio
