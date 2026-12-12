# 4. The admin dashboard

The website of the **LOOZ team**, in **French**. Code: [`dashboard/`](../dashboard/).

| Part | Technology | Address |
| --- | --- | --- |
| Frontend | **Next.js** + Tailwind, the app's colours, the Cairo font, the LOOZ logo | http://127.0.0.1:3000 |
| Backend | **FastAPI** (Python), checks that the user is an admin | http://127.0.0.1:8000 (API docs: `/docs`) |

Both listen on **127.0.0.1 only**: nobody on the network can open them.

## 4.1 The safety rule (a strong point for the jury)

- Admins can **read** everything (database rules).
- Every **change** (accept a node, verify an expert, hide a post, publish an alert, change the price, a setting…) goes
  through **one checked database function**, called **with the admin's own login** (never the all-powerful
  `service_role` key).
- The function checks the rules (a **reason is required**, limits of the demo admin…) and writes a line in the **admin
  action log**: who, what, when, on what, why, before → after. **Nobody can change or delete this log.**
- Roles and the paid packs cannot be changed through the API, even by an admin.

## 4.2 The pages

The menu is grouped in 5 parts.

| Group | Page | What it does |
| --- | --- | --- |
| **Pilotage** | **Vue d'ensemble** | Key numbers (farmers, nodes by state, experts, orchards, alerts, community, demo payments, visits), "À faire" (to do), **the last 30 days** (6 KPIs with trends: sign-ups, payments, problems found by the AI, photo diagnoses, voice minutes, questions), "Prédictions IA en ce moment" |
| **Agriculteurs et vergers** | **Agriculteurs** | Every farmer. A farmer's page: orchard plan, gateway (new key, on/off), **every node live** ("Accepter l'installation" / "Retirer"), installation visit, **charts of the last 3 days** (5 measures), alert log, sensor problems, and **"Activité dans l'application"** (timeline, predictions, diagnoses, voice, community, payments, admin actions) |
| | **Vergers** | Every orchard and its plan (zones, trees, nodes), the bill of one period. Read only |
| | **Capteurs** | Every node (waiting ones first), installation visits, gateways, log |
| | **Prédictions IA** | The worker's last round, states as bars, every node: state, confidence, reasons. A click shows **what the farmer sees in French AND Derja**, the technical **SHAP values**, the history strip; the in-app notifications (seen / ended) |
| **Services de l'application** | **Alertes** | **Create a regional alert**: type, severity, governorates (one, several or all 24), title / text / advice in **Arabic AND French**, start / end, and a **live preview of the app's screen** in both languages. "Terminer" to end it. Each alert shows "N « Moi aussi » · ouverte par N · fait par N". Also the sensor alert log of every orchard |
| | **Diagnostics photo** | Every photo analysis, diseases found, model used |
| | **Assistant vocal** | Minutes, conversations, questions, tool calls per day and per farmer (no words are stored) |
| | **Communauté** | Every post (hidden ones too), a post's page with photo and answers; **Masquer / Afficher de nouveau / Supprimer** with a reason; **Signalements** (reports from the app) |
| **Comptes et ventes** | **Utilisateurs** | Every account (search, filters), **"Vérifier"** an expert (gives the "◆ خبير موثّق" badge in the app at once), **"Bloquer / Débloquer"** |
| | **Abonnements** | Every pack with its bill, payments (demo ones marked), **the price of a node** and "hectares par boîtier" (reason + confirmation) |
| **Administration** | **Réglages** | The switches: demo login of the app, demo payment, sensor data on/off, "Connexion démo", history days. Each with a warning and a confirmation |
| | **Journal des actions** | Every admin action, filter by kind |

## 4.3 "Connexion démo" (the demo admin, for the jury and the video)

- One click on the login page, **only from this laptop** and **only while its switch is on**.
- It sees **only demo accounts and demo data** (the database itself enforces it, migration 014). A violet tag
  "Compte de démonstration" is at the top. Real admins' names show as "Administrateur".
- It can act **only on demo things**, and **never** on settings, price, gateway keys or blocking accounts.
- Its regional alerts are marked "démo" and reach **demo accounts only**.
- Needs `DEMO_ADMIN_PASSWORD` in `dashboard/backend/.env` and `supabase/seed/demo_admin.sql`.
- **Turn it off after the jury.** SQL Editor:
  `select demo_admin_login_enabled from public.admin_set_setting('demo_admin_login_enabled', 'false', 'Fin de la démo');`

## 4.4 What links the dashboard to the other parts

| Dashboard action | What happens elsewhere |
| --- | --- |
| Agriculteurs › a node › **Accepter l'installation** | Node-RED's readings for that node are **accepted** from now on; the 3D in the app shows it installed |
| **Retirer** a node | Its readings are refused ("installation non acceptée") |
| Alertes › **Nouvelle alerte** › Publier | Within a minute the farmers of those governorates see it in "التنبيهات" and on Home |
| A farmer taps **"أنا أيضًا"** in the app | The count "« Moi aussi »" goes up on the dashboard |
| Utilisateurs › **Vérifier** | The "◆ خبير موثّق" badge appears next to the expert's answers in the app |
| Communauté › Signalements › **Masquer** | The post disappears from the app at once |
| Abonnements › **Changer le prix** | New payments and renewals in the app use the new price |
| Capteurs › Passerelles › **Nouvelle clé** | The key is shown **once**; the old key stops at once (paste the new one in Node-RED's `.env`) |

## 4.5 Where to find more

- [`dashboard/README.md`](../dashboard/README.md): start, tests.
- [PROJECT_STATUS.md §10, §14, §19](../PROJECT_STATUS.md): admin how-tos, every page.
- Screenshots: [screenshots/admin-dashboard-redesign/](screenshots/admin-dashboard-redesign/) (latest look),
  [phase-a](screenshots/admin-dashboard-phase-a/) (farmers, nodes), [phase-b](screenshots/admin-dashboard-phase-b/)
  (users, community), [phase-c](screenshots/admin-dashboard-phase-c/) (alerts),
  [phase-d](screenshots/admin-dashboard-phase-d/) (orchards, subscriptions, settings).
</content>
</invoke>
