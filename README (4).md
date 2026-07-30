# 🏥 Ward Rounds — Patient Record System

A lightweight, browser-based digital patient record system built for hospital ward rounds. Designed to replace physical patient files that are prone to damage or loss — doctors and nursing staff can log daily round entries, vitals, medications, and handover notes digitally.

> Built with plain HTML, CSS, and JavaScript — no backend, no installation, no dependencies. Works entirely in the browser.

---

## 📸 Features

- **Patient Management** — Add, edit, and delete patient records with full details
- **Ward Round Entries** — Log daily doctor visits with date, time, vitals, observations, and medications
- **Staff Handover Notes** — Dedicated follow-up section highlighted for the next shift's staff
- **Vitals Tracking** — BP, Temperature, Pulse, SpO₂ per round entry
- **Allergy Alerts** — Known allergies shown as a red warning chip on the patient header
- **Timeline View** — All round entries listed newest first per patient
- **Search** — Filter patients by name, ward, or diagnosis
- **Print Support** — Clean print layout for physical backup
- **Persistent Storage** — Data saved in browser's localStorage, survives page refresh
- **Zero Setup** — Single HTML file, open in any browser and start using

---

## 🚀 Live Demo

🔗 **[View Live Demo]( https://amruthag2026.github.io/ward-rounds/)**

> *(Replace this link with your Netlify/GitHub Pages URL after deployment)*

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Storage | Browser localStorage |
| Fonts | Google Fonts (Lora, Inter, JetBrains Mono) |
| Deployment | Netlify / GitHub Pages |

---

## 📁 Project Structure

```
ward-rounds/
│
├── index.html       # Complete application (single file)
└── README.md        # Project documentation
```

---

## ⚙️ How to Run Locally

No installation needed.

```bash
# Option 1 — Just open the file
Double-click index.html in your file explorer

# Option 2 — Using VS Code Live Server
Right-click index.html → Open with Live Server

# Option 3 — Using Python
python -m http.server 8000
# Then visit http://localhost:8000
```

---

## 📋 How to Use

### Adding a Patient
1. Click **+ New Patient** in the top right
2. Fill in name, age, ward/bed number, diagnosis, allergies, and contact
3. Click **Save Patient** — they appear in the left sidebar

### Logging a Ward Round
1. Select a patient from the sidebar
2. Click **+ Add Round Entry**
3. Fill in date, time, doctor name, vitals, observations, medications
4. Add **Follow-up instructions** for the next staff rotation
5. Click **Save Entry** — it appears in the timeline

### Handover to Next Staff
- The **Follow-up / Handover** field is highlighted in amber on every round card
- Next shift staff can instantly see what needs attention

### Printing Records
- Open a patient's record
- Click the **🖨 Print** button — sidebar and controls are hidden in print view

---

## 🔒 Data & Privacy Note

All patient data is stored **locally in your browser** using `localStorage`. No data is sent to any server. For production hospital use, this should be connected to a secure backend database with authentication and encryption.

---

## 🗺️ Roadmap (Future Enhancements)

- [ ] User login & role-based access (Doctor / Nurse / Admin)
- [ ] Backend database (Flask + PostgreSQL) for persistent, multi-device storage
- [ ] Export patient records as PDF
- [ ] Medication history & drug interaction alerts
- [ ] Discharge summary generation
- [ ] Mobile app version

---

## 👩‍💻 Author

**Amrutha G**
- 🌐 Portfolio: [your-portfolio-url.netlify.app](https://your-portfolio-url.netlify.app)
- 💼 LinkedIn: [linkedin.com/in/amrutha-g-355064351](https://www.linkedin.com/in/amrutha-g-355064351)
- 🐙 GitHub: [github.com/Amruthag2026](https://github.com/Amruthag2026)

---

## 📄 License

MIT License — free to use, modify, and distribute.
