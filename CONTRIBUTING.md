# Contributing to BlueSentinel-Grid

Thank you for your interest in contributing! This is an open-source civic tech project built to protect the Mahanadi River and India's coastline.

## How to Contribute

### 🐛 Reporting Bugs
1. Open an [Issue](https://github.com/bluesentinel/BlueSentinel-Grid/issues)
2. Describe the bug with steps to reproduce
3. Include browser/OS details

### 💡 Suggesting Features
1. Open an Issue with the `enhancement` label
2. Describe the feature and why it helps the mission

### 🔧 Submitting Code

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Make your changes in `index.html`
4. Test in multiple browsers (Chrome, Firefox, Safari, mobile)
5. Submit a Pull Request with a clear description

### Code Style
- Keep everything in `index.html` (no build tools)
- Use CSS variables defined in `:root`
- Follow existing naming conventions (`--teal`, `--ocean`, etc.)
- All dashboard renders go through `render*()` functions
- Destroy charts before re-rendering (use `destroyAllDashCharts()`)

### Priority Areas (Phase 2)
- SMS reporting integration (Twilio / MSG91)
- PWA / offline support
- Real NCCR sensor data integration
- Mobile responsiveness improvements
- Odia / Hindi translations for dashboard

## Code of Conduct

Be respectful. This project serves vulnerable communities — fishers, farmers, and coastal residents — keep that mission central.
