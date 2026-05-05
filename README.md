# Scrolled to Distraction
### Reels & Shorts Consumption vs. Attention Span — 12,000-User Dataset

Exploratory histogram analysis of how short-form video consumption relates to attention span, focus, and task completion across TikTok, Instagram Reels, and YouTube Shorts.

---

## Demo

> [Explanation Video](https://drive.google.com/file/d/FILE_ID/view?usp=sharing)

---

## Preview

![Histogram Dashboard](histogram_reels_dataset.png)

---

## Charts

| Plot | What it Visualizes |
|---|---|
| **Top Left** (wide) | Attention span score by platform — TikTok, Instagram Reels, YouTube Shorts overlaid |
| **Top Right** | Distribution of daily reels watch time (hours per day) |
| **Bottom Left** | Attention span score grouped by stress level — Low / Medium / High |
| **Bottom Center** | Focus level distribution across all users (scale 1–10) |
| **Bottom Right** | Task completion rate distribution (%) |

---

## Dataset at a Glance

| Stat | Value |
|---|---|
| Total users | 12,000 |
| Age range | 15–44 yrs |
| Platforms | TikTok · Instagram Reels · YouTube Shorts |
| Platform split | ~4,000 per platform |
| Stress levels | Low · Medium · High (evenly distributed) |
| Mean attention span score | 5.5 / 10 |
| Mean focus level | 5.5 / 10 |
| Mean task completion rate | 70.1% |
| Mean daily watch time | ~3h |

---

## Setup

```bash
git clone https://github.com/your-username/scrolled-to-distraction.git
cd scrolled-to-distraction
pip install pandas matplotlib numpy
python histogram_reels_dataset.py
```

> Requires `reels_attention_span_dataset_12000.csv` in the same directory.

---

## Stack

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-data-lightblue?logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-visualization-orange)
![NumPy](https://img.shields.io/badge/NumPy-numerical-blue?logo=numpy)
