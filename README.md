# STAT365 Attention, Digital Behavior & Academic Outcomes (Survey Analysis in R)

## Navigation
- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Research Objectives](#research-objectives)
- [Methodology](#methodology)
- [Analyses and Methods](#analyses-and-methods)
- [Key Findings](#key-findings)
- [Qualitative Insights](#qualitative-insights)
- [Limitations](#limitations)
- [Future Work](#future-work)
- [Team](#team)

---

## Project Overview
This project investigates associations between university students’ attention-related experiences, digital study behaviors, AI tool usage, and academic outcomes. The study is exploratory and survey-based, combining quantitative analyses with qualitative insights from open-ended responses.

The project was prepared as a term project for METU STAT365 (Sampling and Survey Techniques).

---

## Dataset
Data were collected via an anonymous online survey. The initial dataset included 197 responses. After data cleaning and quality screening, the final analytic dataset included **N = 188** respondents and **18 variables**.

The dataset includes:
- Demographics and academic background
- Digital behavior measures (screen time, social media usage, multitasking, notifications)
- Attention-related Likert items (focus, distraction, fatigue, etc.)
- AI tool usage (use, frequency, purpose)
- Open-ended responses on attention-reducing factors and concentration strategies

Structural missing values were preserved for conditional questions where appropriate.

---

## Research Objectives

### Main Objective
To explore how attention-related factors and digital study behaviors are associated with academic performance among university students.

### Minor Objectives
- Examine associations between digital study habits and attention strain
- Explore the relationship between multitasking frequency and regain-focus ability after distraction
- Investigate whether sustained focus is associated with fewer attention-related academic mistakes
- Identify common attention-reducing factors and concentration strategies using qualitative responses

---

## Methodology
The study uses a cross-sectional survey design. Data collection was primarily convenience-based, with a large share collected in-person on campus using QR-code participation, supported by distribution through extended student networks.

All data preparation and analyses were conducted in **R**. Since most variables are ordinal and normality assumptions were not met, non-parametric methods were used throughout.

---

## Analyses and Methods

### Descriptive Analysis
- Frequency-based summaries for categorical and ordinal variables
- Visualizations (bar charts, boxplots, heatmaps) to identify distributional and monotonic patterns

### Inferential Methods
- **Kruskal–Wallis tests** for group comparisons across ordered behavior categories
- **Spearman rank-order correlations** for monotonic relationships between ordinal variables
- **Chi-square / Fisher exact tests** for contingency-table based associations when applicable
- Ordinal trend analysis (rank-based) to test monotonic increases/decreases across ordered groups

Significance level: **α = 0.05**

---

## Key Findings
- **Multitasking frequency** is significantly associated with higher attention strain.
- **Daily screen time alone** does not show a significant association with attention strain.
- **AI tool usage frequency** shows a significant positive monotonic relationship with attention strain.
- **Multitasking frequency** is positively associated with perceived ability to regain focus after distraction (small to moderate effect).
- **Sustained focus (30+ minutes)** is negatively associated with attention-related academic mistakes (small to moderate effect).

All interpretations are exploratory and correlational (no causal claims).

---

## Qualitative Insights
Open-ended responses indicate that:
- The dominant attention-reducing factors are **digital distractions** (phone, notifications, social media).
- Common concentration strategies target these distractions (silencing notifications, putting the phone away, reducing social media use).
- Time-structuring techniques (timers, Pomodoro) and personal routines (breaks, music) are frequently mentioned coping strategies.

Qualitative findings align with and contextualize the quantitative patterns.

---

## Limitations
- Cross-sectional and self-reported data (subject to response bias)
- Convenience-based sampling (limited generalizability)
- Exploratory design focuses on associations rather than causal inference

---

## Future Work
- Longitudinal follow-up designs to track changes over time
- Experimental or quasi-experimental interventions (e.g., notification restriction)
- Incorporating objective measures (academic records, behavioral tasks, learning analytics)
- Testing moderating factors (discipline, study strategies, cognitive control)

---

## Team
- Timuçin Eke
- Yusuf Özcan
- Dilara Yıldırım
- Kemal Can Yoloğlu
