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

- [ ] Verify clinic data (test menus, prices, turnaround) clinic-by-clinic — **current data is indicative draft only**
- [ ] WhatsApp/contact buttons per clinic
- [ ] Real review backend (currently localStorage)
- [ ] More regions beyond Bali

## Tech

Single self-contained `index.html` — no build step, no framework. Leaflet + OpenStreetMap/CARTO tiles. Clinic coordinates geocoded from OpenStreetMap.

## Disclaimer

This site is educational and does not replace medical advice. Always confirm test availability and prices directly with clinics.
