# Architecture Notes

## Single-File Design

BlueSentinel-Grid is deliberately a single `index.html` file. This choice was made to:

- Enable zero-setup deployment (just open the file or push to Pages)
- Work for community volunteers with no DevOps experience
- Function in environments with limited internet (CDN assets only)
- Reduce maintenance burden

## View System

Two top-level views are toggled via JavaScript:

```
#landing-view  (display:block by default)
#dashboard-view (display:none → display:flex on activation)
```

`showDashboard()` / `showLanding()` handle the switch.

## Dashboard Tab System

Each dashboard tab is rendered entirely from JavaScript via `render*()` functions that inject HTML into `#dashContent`. Charts are tracked in `dashCharts{}` and destroyed before each re-render to prevent canvas reuse errors.

```
switchTab(tabId, btn)
  → destroyAllDashCharts()
  → content.innerHTML = ''
  → renderDashboard() | renderMap() | renderDetect() | renderRivers() | renderAlerts() | renderPredict()
```

## AI Integration (Anthropic API)

Two AI-powered features:

### Image Detection (`detectImageVanilla`)
- Reads file as base64
- Sends to `claude-sonnet-4-20250514` with image + text prompt
- Expects structured JSON back: `{type, confidence, subtype, severity, description, action, river_risk}`
- Falls back to `DETECT_FALLBACK` on error

### LSTM Prediction (`predictWasteVanilla`)  
- Sends environmental parameters as a text prompt
- Expects JSON: `{pollution_index, plastic_kg_day, oil_liters_day, risk_level, 7day_forecast[], top_factors[], recommended_action, confidence}`
- Falls back to `PREDICT_FALLBACK` on error

## Form Backend

All forms POST to Formspree endpoints. Formspree handles:
- Email delivery to project team
- OPCB forwarding (for report form)
- Spam filtering via `_gotcha` honeypot field

## Language System

`TRANSLATIONS{}` object holds key strings for EN/OR/HI. `setLang(lang)` applies translations by directly updating DOM elements.

## Chart Library

Chart.js 4.4.1 loaded from Cloudflare CDN. All chart instances stored in `dashCharts{}` for lifecycle management.
