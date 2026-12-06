# Disaster Management — Donation and Volunteering Prototype

A web-interface prototype for disaster relief, with donation, volunteering, service and information pages. The supplied HTML includes Firebase authentication and form integration sketches.

## Local exploration

Run `python -m http.server 8000 --bind 127.0.0.1` and open `http://127.0.0.1:8000/index.html`. Static pages can be explored locally. No live donation, payment or volunteer registration is provided by this review copy.

## Configuration and limitations

- Replaced embedded Firebase project configuration in 8 locations with explicit placeholders and replaced project contact email addresses with dummy addresses. A Google Maps key appearing in seven pages was also replaced. Do not reuse the original keys; review their restrictions and rotate them if exposed.
- Authentication and database workflows require a separately authorized Firebase project, appropriate security rules, corrected imports and end-to-end testing. Never use real donor data in this prototype.
- Font binaries are excluded; some vendor icons may not render until licensed dependencies are restored. External libraries and template/asset rights require review. Existing attribution is retained where present.
- No production readiness, deployed backend or completed end-to-end test is claimed.

## Architecture

HTML pages organize donation, volunteering, service and information interfaces. JavaScript and CSS implement presentation and form interactions. Firebase and map configuration placeholders separate the review copy from the original services.

## Validation

Run `python tools/check_project.py` (Node.js optional for selected JavaScript syntax checks). The checker reports unresolved relative assets. It does not contact Firebase, send donations or exercise a real map integration.
