# Data-Visualisation
Interactive dashboard visualizing a 2024 gaming survey. Analyzes player behavior by age, gender, device, and game type. Offers insights into spending, hours played, and game discovery methods. Built for stakeholders to drive engagement, UX design, and marketing decisions.

# Gaming Survey Dashboard

## Overview

The **Gaming Survey Dashboard** transforms raw survey data into actionable insights, helping stakeholders in the gaming industry make **data-driven decisions** to improve user engagement, enhance product offerings, and boost revenue.

The dashboard provides an **interactive, visual analysis** of gamer preferences, behaviors, and spending habits, offering a comprehensive view of the gaming industry.

---

## Dataset

* **Source:** 2024 Gaming Preferences & Behavior Survey
* **Rows:** 500
* **Columns:** 22 (9 are duplicates with NaN values removed)
* **Topics Covered:**

  * Gaming frequency & hours played per week
  * Preferred devices & genres
  * Favorite games
  * Discovery methods for new games
  * Single-player vs. multiplayer preference
  * Monthly gaming spend
  * Motivations for gaming

### **Data Cleaning & Processing**

* Consolidated duplicate location entries (e.g., `Bangalore` vs. `Bangalore.`)
* Grouped **Age** into categories: `Below 20`, `20s`, `30s`
* Merged **device types** into broader categories: `PC`, `Mobile`, `Console`
* Categorized discovery sources (e.g., YouTube, Twitch → `Social Media`)
* Standardized time spent gaming (e.g., `30 minutes`, `1 hour` → `<5 hours`)

---

## Target Users

* **Gaming Community Managers** – Plan engagement activities & targeted content
* **Game Retailers & Marketplaces** – Optimize recommendation systems & promotions
* **Game Designers & UX Teams** – Align gameplay features with player behavior insights

---

## Key Questions Explored

* How does **spending on gaming** vary by age group & gender?
* How does **time spent gaming** vary by age group & gender?
* Do players prefer **single-player or multiplayer** games, and how does this vary by age?
* Why do respondents play video games?
* What is the relationship between **hours played** and **money spent**?
* How do discovery methods vary by location?
* What is the **gender distribution** of gamers?
* Most common **gaming devices** among respondents?
* How does **genre preference** vary by gaming hours and age group?

---

## Visualizations

The dashboard includes:

* **Bar Charts** – Spending & time distribution by age & gender
* **Stacked Bar Charts** – Genre preferences by age & hours played
* **Heatmaps** – Correlation between hours played & money spent
* **Pie Charts** – Gender distribution
* **Bubble Charts** – Gaming frequency by age group

---

## Dashboard Interactivity

* **Age Group Filter** – Focus on specific age categories
* **Gender Filter** – Compare trends between male & female gamers
* **Device Selector** – Analyze device-specific patterns
* **Game Discovery Selector** – Explore how discovery methods vary by location

---

## Tech Stack

* **Data Cleaning & Processing:** Python (Pandas, NumPy)
* **Visualization:** Plotly / Matplotlib / Seaborn
* **Dashboard Framework:** Streamlit / Dash / Power BI *(update based on your actual implementation)*

---

## Getting Started

### **1. Clone the Repository**

```bash
git clone https://github.com/yourusername/gaming-survey-dashboard.git
cd gaming-survey-dashboard
```

### **2. Install Dependencies**

```bash
pip install -r requirements.txt
```

### **3. Run the Dashboard**

```bash
streamlit run app.py
```
