# 📊 AI Lead Scoring from Google Sheet

> **n8n automation** — Reads buyer list, uses AI to score each lead 1-100 based on country, industry, company size, engagement — prioritizes your best leads automatically.

---

## What This Does

```
Google Sheet buyers → AI scores each lead → Sorts by score → Highlights HOT leads
```

---

## Lead Score Factors

| Factor | Weight | Example |
|--------|--------|---------|
| Country GDP / Import volume | 25% | USA > India > Nepal |
| Industry match | 25% | Textile if you export fabric |
| Company size | 20% | Large importer = higher score |
| Email quality | 15% | Personal email > generic |
| LinkedIn presence | 15% | Active profile = engaged |

---

## Score Ranges

| Score | Label | Action |
|-------|-------|--------|
| 80-100 | 🔥 HOT | Contact immediately |
| 60-79 | ✅ WARM | Follow up this week |
| 40-59 | 🟡 COLD | Monthly newsletter |
| 0-39 | ❌ SKIP | Remove from list |

---

## Google Sheet Columns

```
A: Lead_Score         (auto-filled 0-100)
B: Lead_Label         (HOT / WARM / COLD / SKIP)
C: Score_Status       (Pending / Scored)
D: Row_Number
E: Company_Name
F: Country
G: Industry
H: Email_Address
I: Owner_Name
J: Company_Size       (Small/Medium/Large)
K: LinkedIn_Company
L: Score_Reason       (AI explanation)
M: Scored_At
```

---

## Setup

### Replace in Workflow

| Placeholder | Replace With |
|------------|-------------|
| `YOUR_SHEET_ID` | Google Sheet ID |
| `YOUR_GROQ_KEY` | Groq free API key |
| `YOUR_PRODUCT` | Your export product |
| `YOUR_TARGET_COUNTRIES` | Top 5 target countries |
