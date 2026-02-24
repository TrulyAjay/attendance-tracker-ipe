# ⚙️ IPE Attendance Tracker

A beautiful, mobile-friendly attendance tracker for **B.Tech 1st Year (Industrial & Production Engineering)** students at the Department of IPE, School of Studies of Engineering & Technology, Guru Ghasidas Vishwavidyalaya, Bilaspur, Chhattisgarh.

**Semester:** II (January 2026 – June 2026) | **w.e.f. 11-02-2026**

---

## ✨ Features

- 📋 **Today View** — Mark attendance for today's classes in one tap
- 📅 **Calendar View** — Visual month calendar with color-coded attendance dots
- 📚 **Subjects View** — Per-subject attendance % with semester forecasting
- 📊 **Stats View** — Overall statistics, best/worst subject, progress bars
- 🗓 **Schedule View** — Full weekly timetable with batch filtering
- 📤 **Reports** — Generate & print PDF attendance reports
- 📅 **Mark Past Days** — Backfill attendance for any past date
- 🌙 **Dark / Light Mode** — Toggle anytime
- ⚙️ **Batch Selection** — Switch between Batch 1 (B-1) and Batch 2 (B-2)
- 💾 **Export / Import JSON** — Backup and restore your data
- 🗑 **Clear Data** — Reset everything if needed
- 📱 **Fully Responsive** — Works great on mobile and desktop

---

## 🗂️ Subjects Covered

| Subject | Teacher | Type |
|---|---|---|
| Engineering Mathematics B | HS – Hapka Surendra | Theory |
| Engineering Physics | ST – Dr. Shalinta Tigga | Theory |
| Introduction to Information Technology | AD – Dr. Amit Dewangan | Theory |
| English for Communication | BS – Bharti Seth | Theory |
| Engineering Mechanics | SCG – Dr. S.C. Gajbhiye | Theory |
| Human Values & Ethics | AKS – Dr. Atul Kumar Sahu | Theory |
| Engineering Graphics | LR – Leeladhar Rajput | Lab |
| Engineering Physics Lab | ST – Dr. Shalinta Tigga | Lab |
| Engineering Mechanics Lab | LR – Leeladhar Rajput | Lab |
| National Service Scheme | AS – Anurag Singh | Activity |
| Mentor-Mentee | As per concerned faculty | Activity |

---

## 🗓️ Weekly Timetable (IPE Branch)

| Day | Slots |
|---|---|
| **MON** | Engg. Maths (10–11) · EFC (11–12) · EG Theory (14–15) · EG Lab (16–17) |
| **TUE** | Batch1: Engg. PHY Lab / Batch2: EM Lab (10–12) · IIT (12–13) · Engg. PHY (14–15) · Mentor-Mentee (16–18) |
| **WED** | Engg. Maths (10–11) · HVE (11–12) · Engg. PHY (12–13) · EM (14–15) · EFC (15–16) |
| **THU** | Engg. Maths (10–11) · EM (11–13) · Engg. PHY (14–15) · IIT (15–16) · NSS (16–17) · Mentor-Mentee (17–18) |
| **FRI** | Engg. PHY (10–11) · IIT (11–12) · EFC (12–13) · Batch2: Engg. PHY Lab / Batch1: EM Lab (14–16) · Engg. Maths (16–17) · Mentor-Mentee (17–18) |

---

## 🚀 Deploying on Vercel

This project uses the same React app structure as a standard Create React App. Just drop the `App.js` into your existing project alongside your other files and deploy as usual.

### Step-by-step:

1. **Replace `App.js`** in your project's `src/` folder with the provided `App.js`.

2. **Make sure you have the required files** in `src/`:
   - `App.js` ← this file
   - `index.js`
   - `index.css` (can be empty)

3. **Install dependencies** (if not already done):
   ```bash
   npm install
   ```

4. **Test locally:**
   ```bash
   npm start
   ```
   Open [http://localhost:3000](http://localhost:3000) to preview.

5. **Deploy to Vercel:**

   **Option A — Vercel CLI:**
   ```bash
   npm install -g vercel
   vercel
   ```
   Follow the prompts and your app will be live in seconds.

   **Option B — GitHub + Vercel Dashboard:**
   - Push your project to a GitHub repo
   - Go to [vercel.com](https://vercel.com) → **New Project**
   - Import your GitHub repo
   - Vercel auto-detects Create React App — just click **Deploy**

6. **Done!** Your tracker will be live at a `*.vercel.app` URL.

---

## 💡 Usage Tips

| Action | How |
|---|---|
| Mark Present | Tap **P** next to any class |
| Mark Absent | Tap **A** next to any class |
| Mark Holiday/Cancelled | Tap **H** (excluded from % calculation) |
| Fill past days | Tap **📅 Past Days** on the Today tab |
| Switch batch | Tap **⚙** → choose Batch 1 or Batch 2 |
| Export backup | Tap **⚙** → **⬇ Export JSON** |
| Print report | Go to **Reports** tab → Generate & Print PDF |

---

## 📦 Tech Stack

- **React** (Create React App)
- **Inline styles** — zero CSS dependencies
- **localStorage** — all data stored in your browser (no server needed)
- Google Fonts: Poppins + DM Mono

---

## 🔒 Privacy

All data is stored **locally in your browser** using `localStorage`. Nothing is sent to any server.

---

*Made with ❤️ by Priyanshu*
