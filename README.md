# 📊 AI-Built Personal Finance Dashboard in 10 Minutes

**From a raw Excel dataset to an interactive, published financial dashboard — built with AI (Gemini Canvas) and deployed on Google Sites.**

![Cover](cover.png)

> 🎥 **Video walkthrough (Uzbek):** [Watch on YouTube](YOUTUBE_LINK_HERE)

---

## 📌 Project Overview

This project shows how AI can speed up a typical data analyst workflow. Starting with an Excel file of personal finance transactions for 2027, I used **Gemini Canvas** to generate a fully interactive dashboard, refined it through prompts (adding data labels, filters and a dark mode), and published it as a live web page with **Google Sites**.

The whole process — from dataset to published dashboard — takes about **10 minutes**.

**Dashboard name:** *Shaxsiy Moliya va 2027-yil Maqsadlari* (Personal Finance & 2027 Goals)

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| **Microsoft Excel** | Source dataset (transactions, monthly summary, goals) |
| **Gemini Canvas** | AI-generated interactive dashboard (HTML/JS) |
| **Google Sites** | Publishing the dashboard as a live web page |
| **OBS Studio** | Screen recording of the full process |

---

## 📁 Dataset

**File:** `Finance_2027_Goal_Tracker_Dataset.xlsx`

| Sheet | Description |
|---|---|
| `Transactions` | Every income and expense record for 2027 |
| `Monthly Summary` | Aggregated monthly totals |
| `Goals` | Financial goals with target and achieved amounts |

**Main columns in `Transactions`:**
Transaction ID · Date · Month · Transaction Type (Income / Expense) · Category · Description · Income Source · Budget Amount · Actual Amount · Savings Contribution · Payment Method

---

## 📈 Dashboard Features

### KPI Cards
| KPI | Value | Change |
|---|---|---|
| Total Income | $110,550 | ▲ 12.4% |
| Total Expenses | $49,690 | ▼ 4.2% |
| Total Savings | $60,860 | ▲ 18.7% |
| Savings Rate | 55.1% | ▲ 5.1% |
| 2027 Goal Completion | 78.1% | ▲ 9.4% |

### Charts
- **Monthly Income vs Expenses:** clustered column chart with data labels
- **Expense Breakdown:** donut chart across 8 categories (housing, groceries, transport, shopping, healthcare, entertainment, utilities, other)
- **Monthly Savings Trend:** line chart of net savings growth through 2027
- **Budget vs Actual Expenses:** planned vs real spending by category
- **Financial Goal Progress:** progress bars for each goal (emergency fund, travel, home, debt payoff, investment, personal development)
- **2027 Goal Achievement Analysis:** target vs achieved comparison

### Interactivity
- Filters by **Month**, **Category** and **Income Source**
- **Reset** button to clear all filters
- **Light / Dark** theme toggle

---

## 🚀 Workflow

1. **Prepare the data:** clean, structured transaction data in Excel
2. **Prompt the AI:** upload the dataset to Gemini and describe the dashboard (KPIs, charts, filters)
3. **Refine with prompts:** e.g. *"add data labels to all charts"*, add a dark mode
4. **Publish:** embed the generated dashboard into Google Sites and publish it

---

## 📂 Repository Structure

```
├── Finance_2027_Goal_Tracker_Dataset.xlsx   # Source dataset
├── dashboard.html                           # Exported dashboard code
├── cover.png                                # Project cover image
├── screenshots/                             # Dashboard screenshots
└── README.md
```

---

## 💡 Key Takeaways

- AI can turn a raw dataset into a working dashboard in minutes, but **clean, well-structured data** is still the analyst's job.
- Clear, specific prompts give much better results than general requests.
- AI-generated dashboards are great for fast prototyping; for production reporting, tools like Power BI give more control over data models and refresh.

---

## 👤 Author

**Hamroali Safarov** — Junior Data Engineer

- 💻 GitHub: [github.com/hamroali](https://github.com/hamroali)
- 📢 Telegram channel: [t.me/aliy_datadeveloper](https://t.me/aliy_datadeveloper)
- 📩 Telegram: [@Aliy_datadewloper](https://t.me/Aliy_datadewloper)

⭐ If you found this project useful, give it a star!
