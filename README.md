
# 🌊 BlueSentinel-Grid

**India Marine Pollution Detection & Community Action Platform**

> Give the Mahanadi River its voice back — AI-powered civic tech for environmental advocacy.

## 📖 Overview

BlueSentinel-Grid is a single-page civic tech application that combines a **public awareness landing page** with a **real-time AI-powered pollution monitoring dashboard**. It was built for the BlueSentinel-Grid Hackathon 2025 and focuses on the **Mahanadi River** , Odisha's mightiest eastern river.

The platform enables:
- 🏭 **Pollution reporting** — geotagged reports forwarded to the Odisha Pollution Control Board
- 📜 **Petition signing** — push Parliament to pass India's National Marine Litter Policy
- 🤖 **AI image detection** — classify marine pollution from uploaded photos using Claude AI
- 📈 **LSTM predictions** — AI-powered 7-day pollution forecasting by river and season
- 🗺️ **Pollution heatmap** — animated SVG map of India's coastal pollution zones
- 🔔 **Real-time alerts** — live alert panel with smart interception simulator
- 🌐 **Multilingual** — English, Odia (ଓଡ଼ିଆ), and Hindi (हिन्दी)

---

## 🗂️ Repository Structure

```
BlueSentinel-Grid/
├── index.html          # Main application (landing page + dashboard, single file)
├── README.md           # This file
├── LICENSE             # Open source license
├── CONTRIBUTING.md     # Contribution guidelines
└── docs/
    ├── ARCHITECTURE.md # Technical architecture notes
    ├── API.md          # Anthropic API integration docs
    └── DEPLOY.md       # Deployment guide (GitHub Pages, Netlify, Vercel)
```

## 🚀 Quick Start

### Option 1 — Open directly in browser
open index.html 

### Option 2 — Local dev server (recommended)
```bash
# Python
python3 -m http.server 8080

# Node.js
npx serve .

# Then visit http://localhost:8080
```

## 🤖 AI Features & API Setup

The dashboard's **Image Detection** and **LSTM Prediction** tabs use the **Anthropic Claude API** directly from the browser.

### How it works
- Image detection sends base64-encoded images to `claude-sonnet-4-20250514` for marine pollution classification
- Prediction sends environmental parameters (rainfall, river flow, season) and gets back a structured JSON forecast
- Both features include **fallback responses** so the UI always shows something meaningful even if the API is unavailable

### API Key
The app uses Anthropic's browser-accessible API endpoint. If deploying on Claude.ai or with the Anthropic proxy, no key configuration is needed. For standalone deployments, add your key:

```javascript
// In index.html, find the callClaude() function and add your key:
headers: {
  'Content-Type': 'application/json',
  'x-api-key': 'YOUR_ANTHROPIC_API_KEY',  // Add this line
  'anthropic-version': '2023-06-01'
}
```

> ⚠️ **Security:** Never commit API keys. Use environment variables or a backend proxy for production.

---

## 📊 Dashboard Tabs

| Tab | Description |
|-----|-------------|
| **[ DASHBOARD ]** | Real-time metrics: plastic %, oil zones, recycling rate, trend charts |
| **[ POLLUTION MAP ]** | Animated SVG heatmap of India's coastal & river pollution index |
| **[ IMAGE DETECT ]** | Upload a photo → Claude AI classifies pollution type + confidence |
| **[ RIVER ANALYSIS ]** | Plastic contribution by river + LSTM 7-day forecast chart |
| **[ ALERTS ]** | Live alert feed + smart interception threshold simulator |
| **[ AI PREDICT ]** | Enter env parameters → Claude predicts pollution index & risk |

---

## 📝 Forms & Backend

All forms use **[Formspree](https://formspree.io)** for backend-free form handling:

| Form | Formspree Endpoint |
|------|--------------------|
| Pollution Report | `formspree.io/f/maqlbgog` |
| Petition | `formspree.io/f/mojplowe` |
| Cleanup Volunteer | `formspree.io/f/xgopzjyk` |
| Community Educator | `formspree.io/f/xkopzlbz` |
| Tech Contributor | `formspree.io/f/xwvwqdbr` |

To use your own Formspree endpoints, replace the IDs in the `FORMSPREE` object in `index.html`.

---

## 🌏 Data Sources

- [National Centre for Coastal Research (NCCR)](https://www.ncscm.res.in/)
- [Chilika Development Authority](https://www.chilika.com/)
- [Frontiers in Marine Science, 2024–2025](https://www.frontiersin.org/journals/marine-science)
- [Odisha Pollution Control Board (OPCB)](https://www.ospcboard.org/)
- PubMed peer-reviewed literature

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Vanilla HTML5, CSS3, JavaScript (ES2022) |
| Charts | [Chart.js 4.4.1](https://chartjs.org) |
| Map | Inline SVG with CSS animations |
| AI | [Anthropic Claude API](https://docs.anthropic.com) (`claude-sonnet-4-20250514`), FastAPI |
| Forms | [Formspree](https://formspree.io) |
| Fonts | Google Fonts (Playfair Display, DM Sans, Space Mono) |
| Hosting | GitHub Pages / Netlify / Vercel (static) |

**No build tools. No frameworks. No dependencies to install.**

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

**Phase 2 roadmap:**
- [ ] SMS reporting for offline fishers (Twilio integration)
- [ ] Mobile app (Flutter)
- [ ] Live sensor API feed from NCCR buoys
- [ ] OPCB data integration
- [ ] Offline-first PWA support



*Built with ❤️ for the Mahanadi River and India's 7,500 km of coastline.*


