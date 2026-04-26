# 🧾 Finance Receipt Analyzer — Claude Skill

A Claude skill that reads receipt images, extracts spending data, and generates a professional Excel finance tracker — automatically categorized, totaled, and ready to use.

---

## ✨ What It Does

Upload your receipt photos and Claude will:

- 📸 **Read each receipt** — merchant name, date, items, subtotal, tax, tip, total
- 🏷️ **Categorize every purchase** — Groceries, Dining, Transport, Shopping, Health, and more
- 📊 **Build an Excel file** with 4 sheets:
  - **Transactions** — every receipt as a row
  - **Summary by Category** — totals and % share per category
  - **Income & Balance** — net balance and savings rate
  - **Monthly Breakdown** — spending grouped by month
- 💬 **Chat summary** — top spending categories, flags for unclear receipts, total spent

---

## 📋 Requirements

- A [Claude.ai](https://claude.ai) account (Free, Pro, Max, Team, or Enterprise)
- **Code Execution** enabled in Settings → Capabilities

---

## 🚀 Installation

### Option A — Upload the `.skill` file (Easiest)

1. Download `finance-receipt-analyzer.skill` from [Releases](../../releases)
2. Go to **claude.ai → Settings → Skills**
3. Click **Upload skill** and select the file
4. Toggle it **ON**

### Option B — Clone this repo

```bash
git clone https://github.com/YOUR_USERNAME/finance-receipt-analyzer.git
```

Then upload the folder contents as a skill in Claude.ai Settings → Skills.

---

## 🗂️ File Structure

```
finance-receipt-analyzer/
├── SKILL.md                          # Main skill instructions
├── README.md                         # This file
└── references/
    ├── extraction_prompt.md          # Vision prompt for reading receipts
    └── excel_structure.md            # Excel sheet layout and formatting rules
```

---

## 💬 How to Use

Once the skill is installed, just start a new chat and upload your receipts:

> *"Here are my receipts from this month — can you analyze them and make an Excel tracker?"*

Or add your income for a full balance summary:

> *"My monthly income is $5,000. Here are my receipts."*

Claude picks up the skill automatically — no special commands needed.

---

## 🏷️ Spending Categories

| Category | Examples |
|---|---|
| Groceries | Supermarkets, food stores |
| Dining | Restaurants, cafes, fast food, delivery |
| Transport | Gas, transit, Uber, parking |
| Shopping | Clothing, electronics, Amazon |
| Health | Pharmacy, clinic, gym |
| Utilities | Hydro, internet, phone bill |
| Entertainment | Movies, events, streaming |
| Travel | Hotels, flights, Airbnb |
| Office/Work | Supplies, software, tools |
| Other | Anything else |

---

## 🛡️ Edge Cases Handled

| Scenario | What happens |
|---|---|
| Blurry or partial receipt | Best-effort extraction + flagged in Notes column |
| Missing date | Marked as "Unknown", flagged for review |
| Duplicate receipts | Detected and labeled `(possible duplicate)` |
| Foreign currency | Preserved as-is, noted in the Currency column |
| Multiple receipts in one image | Each extracted as a separate row |
| PDF receipts | Text extracted; falls back to vision if needed |
| No income provided | Income field left blank with a placeholder prompt |

---

## 🤝 Contributing

Pull requests are welcome! If you want to add a new spending category, improve the Excel formatting, or support a new receipt format — open an issue first so we can discuss.

---

## 📄 License

MIT License — free to use, modify, and share.
