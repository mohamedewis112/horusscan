# 🛰️ HorusScan AI

**Space-Based Multimodal Archaeological Detection & Intelligence Platform**

> See patterns. Understand the land. Protect the past.

[![Status](https://img.shields.io/badge/status-active%20development-166534)](https://github.com/mohamedewis112/horusscan/tree/develop)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostGIS-336791?logo=postgresql&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)

HorusScan is a scientific decision-support system for **AI-assisted remote archaeological prospection**. It detects and ranks geospatial anomalies from Earth-observation evidence.

> It does **not** claim excavation confirmation, exact subsurface geometry, or tomb depth from satellite imagery alone. Outputs are evidence ranks, not archaeological probabilities.

---

## 📂 Where the code is

The `main` branch is a clean entry point. **Active development lives on [`develop`](https://github.com/mohamedewis112/horusscan/tree/develop)** (currently at Milestone 4 · HyperFusion + Model Tournament).

---

## ✨ What it does

### Real Earth-observation branches
- **Sentinel-2 L2A** discovery and real COG raster reads
- **Sentinel-1 RTC** VV/VH multi-date temporal stack: ratio, variance and texture features
- **Copernicus GLO-30 DEM** terrain derivatives
- **EnMAP L2A** hyperspectral anomaly engine (robust normalization + PCA + Isolation Forest)
- **NASA EMIT L2A** discovery through CMR
- **Landsat Collection 2** thermal-persistence anomaly branch

### Horus HyperFusion
Reliability-weighted fusion of every available sensor, with cross-sensor agreement and sensor-coverage gating.

```text
Sentinel-2 + Sentinel-1 SAR + DEM + EnMAP + thermal + foundation-model heatmaps
        ↓
reliability-weighted evidence · cross-sensor agreement · coverage gating
        ↓
Horus HyperFusion → ranked evidence map
```

### Foundation-model tournament
Adapters for **DINOv3 Satellite, Prithvi-EO-2.0, TerraMind, SpectralEarth-FM, TerraFlow, OlmoEarth, SAM 3.1** and physics-based SAR / thermal-inertia models, compared on the same validation cases. A model only counts when it returns **real inference** — never synthetic output.

### Scientific validation
Geographic split on public UNESCO World Heritage coordinates:

| Split | Region |
|---|---|
| Calibration | Lower Egypt / Alexandria |
| Validation | Luxor / Thebes |
| Blind test | Aswan / Nubia (one-shot, locked, aggregate-only) |

Every run is persisted with its sources, scene IDs, Git commit and model metadata for reproducibility (Supabase / PostgreSQL + PostGIS).

---

## 🏗️ Architecture

```text
apps/web                    → Next.js interface
services/ai-api             → FastAPI core (EO discovery, fusion, validation)
services/foundation-worker  → isolated GPU worker for large PyTorch models
services/prithvi-worker     → Prithvi-EO-2.0 worker
services/terramind-worker   → TerraMind worker
```

---

## 👤 Author

**Mohamed Mahmoud Ewis** — [GitHub profile](https://github.com/mohamedewis112)
