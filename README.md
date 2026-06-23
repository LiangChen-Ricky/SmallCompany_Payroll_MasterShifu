# 🚚 SmallCompany Payroll MasterShifu

A self-hosted staff attendance & payroll management system built for small NZ logistics companies. Runs entirely on your own computer — no subscriptions, no cloud, your data stays local.

![Node.js](https://img.shields.io/badge/Node.js-v18+-green) ![License](https://img.shields.io/badge/license-MIT-blue) ![NZ Law](https://img.shields.io/badge/NZ%20Holidays%20Act-2003-orange)

---

## ✨ Features

| Module | Description |
|--------|-------------|
| 👤 **Driver Profiles** | Name, address, IRD number, bank account, employment type, hourly rate |
| 📅 **Attendance Calendar** | Click any day to mark: Worked / Sick Leave / Annual Leave / Unpaid Leave / Public Holiday / Training / Absent |
| 🌴 **Leave Balances** | Auto-calculated per NZ Holidays Act 2003 — Annual Leave (4 weeks after 12 months), Sick Leave (10 days after 6 months) |
| 💰 **Payroll** | Bi-weekly pay runs with regular hours + special payments (holiday work, training pay, delivery bonus) |
| ⏳ **Payment Tracking** | Pending (owing) vs confirmed (paid) history per driver |
| 🖨️ **Payslips** | Auto-generated printable payslips with IRD number, bank account, leave balances, earnings breakdown |
| ⚙️ **Company Settings** | Your company name, address, phone — shown on every payslip |

---

## 🚀 Quick Start

**Requirements:** [Node.js](https://nodejs.org) v18 or later

```bash
# 1. Install dependencies (one time only)
npm install

# 2. Start the app
npm start
```

Then open your browser to **http://localhost:3000**

---

## 🗂️ Tech Stack

- **Backend:** Node.js + Express
- **Database:** SQLite via sql.js (pure JavaScript, no native compilation needed)
- **Frontend:** React 18 (CDN) + Tailwind CSS + Babel Standalone
- **No build step required** — just `npm start` and go

---

## 📋 NZ Law Compliance (Holidays Act 2003)

- **Annual Leave:** 4 weeks (20 working days) after each 12 months of continuous employment
- **Sick Leave:** 10 days per year after 6 months employment, renewed annually, max 20 days carry-over
- **Public Holidays:** Tracked separately with holiday work pay support

> ⚠️ The Employment Leave Bill 2026 is under Parliamentary review — check [employment.govt.nz](https://www.employment.govt.nz) for the latest updates.

---

## 💾 Data

All data is stored locally in `logistics.db` (SQLite) in the project folder. **Back up this file regularly** to keep your records safe.

---

## 📄 License

MIT — free to use and modify for your business.
