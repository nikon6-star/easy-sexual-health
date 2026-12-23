# easy sexual health

**Getting tested should be easy, not awkward.**

A friendly, judgment-free resource that helps people find nearby clinics for STI/STD testing and understand what the tests actually mean. Currently mapping **Bali, Indonesia**.

🔗 **Live site:** https://nikon6-star.github.io/easy-sexual-health/

## Features

- 🗺️ **Map view** — interactive Leaflet map of clinics with proximity at a glance
- 📊 **Compare view** — test availability (HIV, chlamydia, gonorrhea, syphilis, herpes, hep B/C), test methods (PCR/NAAT, rapid, antibody, antigen), panel price and time-to-results, side by side
- 🔍 **Filters** — by infection, by test method, sorted by price / speed / rating
- ⭐ **Reviews** — anonymous star + text reviews (browser-local for now)
- 📚 **Education** — plain-language guides to common infections, test types explained, and a window-period chart

## Status / roadmap

- [x] Clinic data researched from clinics' own published pages (Dec 2026) — each listing links its source and is marked verified / partly confirmed / call to confirm
- [ ] Confirm by phone the items clinics don't publish (Kasih Ibu, UbudCare, Prodia prices, Hydro Medical prices)
- [ ] WhatsApp/contact buttons per clinic
- [ ] Real review backend (currently localStorage)
- [ ] More regions beyond Bali

## Tech

Single self-contained `index.html` — no build step, no framework. Leaflet + Esri Light Gray Canvas tiles. Clinic coordinates geocoded from OpenStreetMap.

## Disclaimer

This site is educational and does not replace medical advice. Always confirm test availability and prices directly with clinics.
