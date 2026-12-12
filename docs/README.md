# LOOZ documentation

This folder explains the whole LOOZ project, part by part, and helps prepare the demo video.

## Read in this order

| # | File | What it explains |
| --- | --- | --- |
| 1 | [01_overview.md](01_overview.md) | The problem, our solution, the architecture, and the journey of one sensor reading |
| 2 | [02_iot.md](02_iot.md) | The sensor node, the Node-RED gateway, the link to Supabase, and the AI predictions made from the readings |
| 3 | [03_mobile_app.md](03_mobile_app.md) | The farmer's app: every feature, the 5 tabs, the two packs, what is real and what is demo |
| 4 | [04_admin_dashboard.md](04_admin_dashboard.md) | The admin dashboard (in French): every page, and how admin actions are kept safe |
| 5 | [05_video_preparation.md](05_video_preparation.md) | Before recording: checklist, start order, demo accounts, reset scripts, daily limits |
| 6 | [06_video_script.md](06_video_script.md) | The video scene by scene: what to show, what to click, what to say |

Older, more technical notes (still valid):

- [ml_features.md](ml_features.md): how the 148 model features are computed from the sensors.
- [milestone3_own_model.md](milestone3_own_model.md): the photo-diagnosis model comparison and the plan for our own model.
- [../PROJECT_STATUS.md](../PROJECT_STATUS.md): the full developer log (setup, tests, every setting).
- Screenshots: [screenshots/](screenshots/) (by feature) and [readme/](readme/) (the best ones, used in the main README).

## LOOZ in 30 seconds

**LOOZ (لوز = "almond")** helps Tunisian almond farmers protect their trees from **drought, heat waves and spring
frost**. A sensor node in each zone of the orchard measures the soil and the air. AI models read the measures and tell
the farmer, in **simple Tunisian Derja or French**, which zone has a problem, why, and the **one thing to do now**.
The app also has photo diagnosis of sick leaves, a voice assistant, regional alerts and a community with verified
experts. An admin dashboard lets the LOOZ team run everything.

IEEE AOTN Challenge · TSYP 14 · Team HRIGA · IEEE ESPRIT Student Branch.

## Key facts to remember for the video

| Topic | Fact |
| --- | --- |
| Three parts | **IoT** (sensor nodes + Node-RED gateway) · **mobile app** (Flutter, Arabic + French) · **admin dashboard** (Next.js + FastAPI, French) |
| Cloud | **Supabase**: Postgres database with Row Level Security on every table, Realtime, Storage, 4 Edge Functions |
| Sensors per node | Soil moisture, soil temperature, air temperature, air humidity, light, trunk vibration (piezo) |
| One node | Covers **one zone** of the orchard (several trees) |
| AI models | **Frost tonight** (logistic regression) and **tree stress** (LightGBM, 6 states), every 15 minutes, per zone |
| Explanations | **SHAP** gives the main reasons; **Groq** writes a short text in Derja + French, checked (no numbers, no pesticide doses) |
| Photo diagnosis | **Gemini** vision finds 3 leaf diseases and marks the sick spots; backups: second key, Groq, Roboflow |
| Voice assistant | **"لوز"**, Gemini Live, speaks Derja or French, reads the farmer's own zones and readings |
| Packs | **Free** (community, regional alerts) · **Paid**: 8 TND per sensor node for 30 days (3D orchard, predictions, diagnosis, voice) |
| Languages | Arabic (right to left, the default) and French, on every screen |
| Security | Secrets only in git-ignored `.env` files and Supabase secrets; gateway and AI worker each have their own key (only a hash is stored); every admin action is logged |
| Honest limits | The demo uses **simulated** sensor nodes in Node-RED; the physical prototype exists but does not feed the demo. Login, payment and the admin "Connexion démo" are **demo modes** |
</content>
</invoke>
