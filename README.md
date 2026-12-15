# Old Champions vs. New AI: Rossmann Store Sales Forecasting

**Can 2026 AI forecasting models that have never seen our data beat the 2015 Kaggle winners?**

Rossmann managers plan staffing and inventory six weeks ahead, so a bad forecast costs money either way. If it's too high, stores are overstaffed and overstocked. If it's too low, shelves run empty and lines get long. We forecast six weeks of real 2015 sales in two ways: with new zero-shot foundation models from Amazon, Google and Salesforce, and with the gradient-boosting approach that won Kaggle in 2015. Both used the same data and the same rules, and both were checked against what actually happened.

> **Result:** The 2015 approach still wins (**0.106 RMSPE**), but the best AI model came within about 2 points (**0.125**) with **zero training** on Rossmann data.
>  **Read the full write-up on Medium:** [Old Champions vs. New AI](https://medium.com/@arjun.rajesh2022/old-champions-vs-new-ai-rossmann-blog-8dc3062f8ad3)

![Scoreboard](scoreboard.png)

---

## Data

[Kaggle Rossmann Store Sales](https://www.kaggle.com/c/rossmann-store-sales): daily sales for **1,115 German drugstores**, Jan 2013 – Jul 2015 (**1M+ store-day rows**). Each row is one store on one day: sales, open/closed, promos, holidays, store type and the nearest competitor.

**What drives sales:**
- On open days, sales averaged **39% higher** with a promotion.
- Most stores are closed on Sundays; only 33 of 1,115 open.
- December daily sales jump to about €8,600, compared with €6,500–7,200 the rest of the year.

**Cleaning decisions:**
- Built a full daily calendar for every store (1,115 × 942 = 1,050,330 rows).
- Closed days kept at 0 sales. Missing records, including 180 stores with a six-month gap in 2014, left blank instead of filled in.
- Same-day customer count excluded from model inputs, because it isn't known until the day ends.

## A fair test

![Validation windows](fair-test.png)

Every model forecast the same next 42 days from the same cutoffs. We tuned on **three validation windows** and kept **one final holdout** untouched for the final comparison. Scoring used Kaggle's **RMSPE** (lower is better; 0.11 means a typical day is off by about 11%). A shared evaluation module ensured every team member used identical splits and scoring.

## Models

| Approach | Models | Trained on Rossmann? |
|---|---|---|
| Simple baselines | Seasonal naive, weekday + promo median | — |
| **2015 champion** | LightGBM with hand-built features (rebuild of the winning XGBoost approach) | Yes |
| **2026 foundation models** | Chronos-2 (Amazon), TimesFM-3 (Google), Moirai 2.0 (Salesforce) | **No (zero-shot)** |

The foundation models got extra help one step at a time, so we could see what each step added:
1. **Sales only:** straight out of the box
2. **+ Promo calendar:** promos, holidays and closed days as known future inputs
3. **+ Post-processing:** correcting each model's usual mistakes
4. **+ Hybrids:** blending with LightGBM, and residual stacking

## Key finding: promo info is the big fix

![Promo info](promo-fix.png)

Out of the box, the AI models only see past sales, so they can't know a promotion is coming. When we gave them the promo and holiday calendar, their error dropped by about a fifth: **−17% for Chronos-2** and **−24% for TimesFM-3**. They were capable forecasters that were missing retail's biggest sales driver.

**What didn't help:**
- Post-processing gave mixed results: it fixed Moirai (0.217 → 0.162) but made TimesFM-3 worse (0.125 → 0.133).
- Hybrids didn't beat LightGBM on its own (blend: 0.109).
- Removing closed days from Chronos-2's history increased its error.

## My role

- **Modeling:** split the modeling work with a teammate, co-writing the forecasting code.
- **Presentation:** presented the 2026 foundation models (Chronos-2, TimesFM-3, Moirai 2.0): how they work, why we chose them, and how they performed zero-shot.

## Recommendations & limitations

**Recommendations:** use LightGBM for production forecasts, pilot in a few stores before scaling, and use the forecasts to plan inventory, staffing and promotions.

**Limitations:** the data covers 2013–2015, so current customer behavior may differ. Some stores have missing history. The models haven't been tested in a live business setting.

## Files

| File | Description |
|---|---|
| `rossmann_full_pipeline.ipynb` | Full pipeline: cleaning, shared evaluation, baselines, LightGBM, foundation models, hybrids, results |
| `Rossmann_Presentation.pdf` | Final presentation (15 slides) |
| `*.png` | Figures used in this README |

**Tools:** Python · pandas · LightGBM · Chronos-2 · TimesFM · Moirai · statsforecast · Google Colab

## Team

Term project for Machine Learning, MS in Business Analytics, UT Austin (Fall 2026).
Dhilan Vivek · Dipti Patil · **Arjun Rajesh** · Yashas Varma · Shirley Chen

---

**Arjun Rajesh** · [Portfolio](https://rajesharjun.github.io) · [LinkedIn](https://www.linkedin.com/in/arjunrajesh21/)
