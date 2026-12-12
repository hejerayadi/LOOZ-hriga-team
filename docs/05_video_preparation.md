# 5. Preparing the video

Use this as a checklist. Tick each line before recording.

## 5.1 A few days before

- [ ] **The Supabase project is awake.** The Free plan pauses a project after about 1 week without activity. Open the
      Supabase dashboard: if it says "Paused", click **Restore** (a few minutes). On 11 December 2026 the project
      address did not answer at all: check this first. If the app says "لا يوجد إنترنت" (no internet) while the internet
      works, this is the usual cause.
- [ ] **The demo data is ready** (Supabase › SQL Editor, files in [`supabase/seed/`](../supabase/seed/)). Each file ends
      with a check line; compare it with the expected one.

| Order | File | When | Expected check line |
| --- | --- | --- | --- |
| 1 | `demo_recording_list.sql` | First, read only: lists every account and its kind (TEST / demo / REAL) | a table |
| 2 | `demo_recording_cleanup.sql` | Once: deletes test leftovers (never real users) | `0 \| 0 \| 0 \| 0 \| 0 \| 0 \| 0 \| 0 \| 5 \| 8 \| 1 \| 1 \| 3 \| <folders>` |
| 3 | `demo_recording_setup.sql` | Once: the story accounts, recent community posts, the Sfax demo alert, node DEMO-D waiting | `عادل البقلوطي \| سلمى الشرفي \| sfax \| false \| ريم العلوي \| true \| 2 \| 6 \| true \| 0 \| DEMO-D waiting \| contacted` |
| — | `reset_demo_recording.sql` | **Before each take** | `0 \| 0 \| 0 \| 0 \| 1 \| true \| 0 \| DEMO-D waiting` |
| — | `reset_signup.sql` | Any time: deletes only the sign-up account +216 22 999 005 | `+216 22 999 005 \| 0 \| 0 \| N` |
| — | `demo_recording_limits.sql` | Any time, read only: photos and voice minutes left today | a table |

- [ ] **The switches are on** (Dashboard › Réglages, or Table Editor › `app_settings`): demo login of the app, demo
      payment, sensor data, AI predictions (`ml_enabled`, `ml_notify_enabled`, `ml_explain_enabled`), photo diagnosis,
      voice assistant.
- [ ] **"Connexion démo" is on**:
      `select demo_admin_login_enabled from public.admin_set_setting('demo_admin_login_enabled', 'true', 'Vidéo démo');`
- [ ] In `iot/node-red/.env`: `LOOZ_BATCH_SECONDS=20` (the dashboard moves every 20 s instead of 60 s).
- [ ] The Edge Functions `demo-auth`, `iot-ingest`, `diagnose`, `voice-token` are deployed (Supabase › Edge Functions).
- [ ] Prepare a **photo of a sick almond leaf** for the diagnosis scene. The demo community already uses two CC0 photos
      (`mobile_app/assets/images/`); credits in [screenshots/photo-diagnosis/CREDITS.md](screenshots/photo-diagnosis/CREDITS.md).
- [ ] For the "من صورة" designer scene: an orchard drawn on a white A4 sheet with a **black marker**: ONE closed outline,
      4–7 straight sides, about 2/3 of the page, 2–3 cm white margin, no zone lines, words only inside. Photo from
      above, whole sheet visible, daylight, no shadow. In Chrome: send the photo to the laptop and pick it with
      "اختر من الصور".

## 5.2 Daily limits (rehearse carefully!)

The free tiers have small daily limits. **Rehearse without using them up on the recording day.**

| Feature | Limit | Note |
| --- | --- | --- |
| Photo diagnosis | 10 photos per farmer, **15 for the whole app** per day (Gemini free tier: 20 a day, 5 a minute) | A new Gemini day starts at 09:00 Tunisia time. Google is sometimes "busy": try again |
| Voice assistant | **5 minutes per farmer**, 60 for the whole app per day; 3 minutes per conversation | The consent message appears only the first time |
| Groq texts (AI explanations) | 1,000 a day | Only made when a prediction changes |

Check what is left with `demo_recording_limits.sql`.

## 5.3 The accounts of the story

All login codes: **any 6 digits** (demo login). Type only the 8 digits, "+216" is already there.

| Number | Name (fake) | Role in the video |
| --- | --- | --- |
| **+216 22 999 005** | سلمى الشرفي | **Scene 1**: live sign-up (Sfax, Free). **Scene 3**: comes back, upgrades to paid, draws the orchard, pays |
| **+216 22 999 001** | سلمى الشرفي | **Scene 2**: the same person as a demo account: sees the Sfax demo alert and the community |
| **+216 22 777 001** | عادل البقلوطي | Paid farmer with the **live Node-RED orchard**: 3D, predictions, frost banner, diagnosis, voice |
| **+216 22 123 456** | سليم الحمروني | Paid farmer with a demo orchard: zone D node **DEMO-D** waiting for "Accepter l'installation" on the dashboard |
| **+216 22 123 458** | ريم العلوي | **Verified expert** who answers in the community |
| Demo card | — | **4242 4242 4242 4242**, any future date, any 3 digits, any name (accepted). 4000 0000 0000 0002 = always refused |

Do **not** use: +216 22 999 002 (must never have an account), +216 22 123 457 and +216 50 000 001…005 (used by the
live tests).

## 5.4 Start everything (one PowerShell window each, in this order)

```powershell
# 1. Mosquitto (MQTT broker). Skip if mosquitto.exe already runs (Task Manager).
& "D:\Exec\Mosquitto\mosquitto.exe" -v

# 2. Node-RED (the farm gateway + simulated nodes)
cd "D:\IEEE\aotn chalenge\AOTN-TSYP-chalenge\iot\node-red"
node-red -u .
#    editor: http://127.0.0.1:1881   its dashboard: http://127.0.0.1:1881/dashboard

# 3. Admin backend (FastAPI)
cd "D:\IEEE\aotn chalenge\AOTN-TSYP-chalenge\dashboard\backend"
.venv\Scripts\Activate.ps1
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000

# 4. Admin frontend (Next.js) -> http://127.0.0.1:3000, "Connexion démo"
cd "D:\IEEE\aotn chalenge\AOTN-TSYP-chalenge\dashboard\frontend"
npm run dev

# 5. AI worker (predictions + explanations)
cd "D:\IEEE\aotn chalenge\AOTN-TSYP-chalenge\dashboard\backend"
.venv\Scripts\Activate.ps1
python -m ml.worker

# 6. The app in Chrome
cd "D:\IEEE\aotn chalenge\AOTN-TSYP-chalenge\mobile_app"
flutter run -d chrome --dart-define-from-file=.env
```

What you should see:

| Window | Good sign |
| --- | --- |
| Mosquitto | `Opening ipv4 listen socket on port 1883.` |
| Node-RED | `Server now running at http://127.0.0.1:1881/`; its dashboard shows "Envoi à Supabase : ✓ … acceptée(s)" |
| Backend | `Uvicorn running on http://127.0.0.1:8000` |
| Frontend | `Local: http://127.0.0.1:3000` |
| AI worker | `ML worker started (models …)`, then `round: N jobs, N predictions, saved …` |
| App | Chrome opens the start screen ("عربي \| FR", "إنشاء حساب", "تسجيل الدخول") |

**Let it run 10–15 minutes before recording**, so the AI worker has enough history and the 3D zones have colours.

## 5.5 Before each take

1. Run `reset_demo_recording.sql` and check its line.
2. In the app: log out; set the language you want on the start screen.
3. Close the windows you don't want to show (PowerShell windows with paths, `.env` files, the Supabase SQL Editor).

**Not reset by SQL**: Node-RED's clock, the AI predictions, the Google / Groq daily limits, the voice consent, the
app's language and login, the admin action log, photo files in Storage.

## 5.6 The frost scene: record it LAST

Switching **"Scénario : nuit de gel (floraison)"** moves Node-RED's clock **forward to February, and it never goes
back**. The banner "المنطقة د: خطر صقيع الليلة" appears **2–3 minutes** after the switch (record continuously and cut
the waiting in editing). Zone D's soil probe glitches from time to time; during a glitch the zone gets no prediction
(about 2 simulated hours = 40 real seconds), so the banner can come a little later. To start again on 15 June after the video: stop Node-RED, delete the folder
`iot/node-red/context`, start Node-RED again.

## 5.7 Recording tips

- **Phone look in Chrome**: press F12 › "Toggle device toolbar" (Ctrl+Shift+M) › choose a phone size (e.g. 412 × 915),
  then reload. Or record the Android APK on a real phone (built on 11 Dec 2026; check it works on the phone first).
- **Screen recorder**: OBS Studio, or Windows Game Bar (Win+Alt+R).
- **Arabic first**: Arabic is the default and shows the right-to-left design; switch to French once to show both.
- **Two windows side by side** (app on the left, dashboard on the right) for the scenes where one changes the other:
  accept a node, publish an alert, "أنا أيضًا", hide a reported post.
- **Privacy**: show only demo accounts. "Connexion démo" already hides real users. Never show `.env` files, keys, the
  Supabase SQL results of `demo_recording_list.sql`, or real phone numbers.

## 5.8 If something goes wrong

| Problem | Fix |
| --- | --- |
| App says "لا يوجد إنترنت" | Supabase project paused → Restore it (5.1). Or the internet is down |
| Dashboard pages take ~40 s | `SUPABASE_IPV4_ONLY=true` in `dashboard/backend/.env` (it is there), restart the backend |
| Node-RED editor empty / no LOOZ flow | Node-RED started without `-u .`: stop it, start it again from `iot\node-red` |
| Nodes "unknown type" in Node-RED | `npm install` in `iot\node-red`, restart |
| No colours in the 3D / no banner | Is the AI worker running? Is Node-RED sending ("✓ … acceptée(s)")? Wait a few minutes |
| Readings refused "installation non acceptée" | The node was removed: Dashboard › the farmer › the node › Accepter l'installation |
| Photo diagnosis "الفحص مشغول" (busy) | Google is busy or the daily limit is reached: try later, or after 09:00 the next day |
| Voice "انتهى وقتك" (time over) | 5 minutes a day per farmer: use another day or rehearse less |
| "Connexion démo" button missing | Its switch is off (5.1), or `DEMO_ADMIN_PASSWORD` is missing in `dashboard/backend/.env` (restart the backend after adding it) |

## 5.9 After the video

- [ ] Turn **"Connexion démo"** off:
      `select demo_admin_login_enabled from public.admin_set_setting('demo_admin_login_enabled', 'false', 'Fin de la vidéo');`
- [ ] Set `LOOZ_BATCH_SECONDS=60` again in `iot/node-red/.env`.
- [ ] Before any **real** launch (not now): turn off the demo login and the demo payment (Dashboard › Réglages), and move
      Gemini to the paid tier ([PROJECT_STATUS.md](../PROJECT_STATUS.md), top of the file).
</content>
</invoke>
