# 3. The mobile app (Flutter)

The app for **farmers** and **experts** (agronomists, advisers). Built with **Flutter**: it runs in Chrome (used for
the demo), on Android (an APK was built) and on iOS. Code: [`mobile_app/lib/`](../mobile_app/lib/).

- **Two languages on every screen**: Arabic (right to left, **the default**) and French. Switch "عربي | FR" on the
  start screen, remembered on the phone.
- **Design**: the 23 screens of our Figma design, copied exactly (dark and leaf greens, cream, the Cairo font).
- **Simple words**: short sentences, big buttons, icons, Tunisian Derja for AI texts.

## 3.1 The 5 tabs

| Tab (AR / FR) | What is inside |
| --- | --- |
| **الرئيسية / Accueil** (Home) | The most important alert of the day (or the green "كل شيء بخير" card), weather, shortcuts: ask, map, journal |
| **المجتمع / Communauté** | Questions with photos, answers, the "◆ خبير موثّق" (verified expert) badge, tip of the day |
| **بستاني ★ / Verger ★** (My orchard) | **Paid pack**: the farmer's orchard in **3D**, each zone coloured by its live AI state. Free: a locked screen |
| **التنبيهات / Alertes** | Regional alerts of the farmer's governorate + "بستاني" (the AI problems of their own zones). The number on the bell |
| **حسابي / Profil** | Name, phone, my pack, its zones and end date, log out |

Above the tabs, an **assistant bar** opens the voice assistant and the camera.

## 3.2 Start of the app (sign up / sign in)

1. **Start screen**: almond-blossom photo, "عربي | FR", "إنشاء حساب" (sign up), "تسجيل الدخول" (sign in).
2. **Phone + code**: +216 and 8 digits, then a 6-digit code. (Demo login: any number, any code, see 3.9.)
3. **"من أنت؟" (Who are you?)**: "فلاح" (farmer) or "مهندس فلاحي أو مرشد" (agronomist / adviser).
4. **"معلوماتك" (Your information)**: first name, last name, governorate (24). Farmers, optional: number of almond
   trees, area, irrigated or rain-fed. Experts: their organisation.
5. **The pack** (farmers): Free → welcome → Home. Paid → **"ارسم بستانك"** (draw your orchard) → pay → the orchard is
   built → welcome → the 3D orchard.
6. Experts: no pack. The verified badge appears after an admin checks them on the dashboard.

Stopped in the middle? The next login opens the missing step. The drawing is saved after each step.

## 3.3 The two packs

| | **Free** | **Paid** |
| --- | --- | --- |
| Price | 0 | **8 TND per zone (= 1 sensor node) for 30 days**, installed by LOOZ |
| Community, regional alerts | ✓ | ✓ |
| 3D orchard, AI predictions, in-app notifications, photo diagnosis, voice assistant | — | ✓ |

- The price always comes **from the database** (`orchard_quote()`), never computed by the app.
- Minimum: **1 node per 2 hectares** (drawing 1 zone on 10 ha still bills 5 nodes).
- Pack running + more zones drawn → only the extra zones, for the days left.

## 3.4 The orchard designer "ارسم بستانك"

The farmer draws their own orchard; the database builds it.

1. **The outline**, three ways:
   - **"بإصبعك، على شبكة"**: draw with the finger on a grid (pen mode, or tap the corners). The app straightens the
     sides and closes the shape. Undo / redo / erase. Width and length in metres; the area in hectares.
   - **"من صورة"**: the farmer draws the orchard **on paper**, takes a photo, and the app finds the outline. Pure image
     processing on the phone, **no AI, the photo is never sent**. Tips: black marker, white sheet, photo from above.
   - "على صورة القمر الصناعي" (satellite map): **"قريبًا"** (coming soon).
2. **The zones** (one sensor each, up to 20): automatic strips by number of trees, or draw cutting lines by hand. Then
   for each zone: trees, type (young trees, old trees, sandy soil, irrigated, rain-fed…), name, colour.
3. **The review**: area, zones, trees, sensors and the price from the database → **"★ ادفع وابنِ بستاني"** → demo
   payment → "جاري بناء بستانك…" → the orchard appears in 3D.

What the database builds: the outline, the zones, **one sensor node per zone** ("في انتظار التركيب" = waiting for
installation), the trees in rows, and **an installation visit** for the LOOZ team (seen on the dashboard).

Zones in Arabic use Arabic letters in abjad order: **المنطقة أ، ب، ج، د…** (never "المنطقة B").

## 3.5 My orchard in 3D + AI predictions (paid)

- The real orchard in 3D: outline, zones, trees, the sensor node of each zone (installed or waiting, online/offline,
  battery).
- **Each zone is coloured by its live AI state**, with a label: بخير (fine) · نقص الماء (lack of water) · ماء زائد (too
  much water) · حرارة شديدة (extreme heat) · ضرر البرد (frost damage) · مشكل في الجذور (root problem) · خطر صقيع الليلة
  (frost risk tonight) · مشكل في الحسّاس (sensor problem) · قراءات غير كافية (not enough readings) · الحسّاس غير متصل
  (node offline) · في انتظار التركيب (waiting for installation).
- **Live**: Supabase Realtime, no reload needed.
- **Tap a zone → the zone panel**: the state, "على الأرجح" (likely) or "غير متأكد" (not sure), last update, the Groq
  text in Derja, **"ماذا أفعل؟" with ONE action**, **"لماذا؟"** = the main reasons as bars (farmer words), tonight's
  frost line, the latest readings.
- **In-app banner** when a new problem appears (once, never repeated): "المنطقة د: خطر صقيع الليلة — اضغط لترى المنطقة".
- **Alerts tab › بستاني**: one card per problem; a tap opens the zone in 3D.

## 3.6 Alerts

- **Regional alerts** written by the LOOZ team on the dashboard (frost, heat, disease, wind…), for one, several or all
  governorates, in Arabic and French.
- Order: not done first, then the most serious (خطر danger, انتباه warning, معلومة info), then the newest. "جديد" on
  new ones. The number on the bell.
- An alert's screen: what is happening, **"ماذا أفعل؟"** (numbered steps), valid until when, **"أنا أيضًا"** ("me
  too", the team sees the count), **"تمّ"** (done: "أحسنت!" with falling petals).
- Refreshed every 60 s while the app is open, and when the list is pulled down.

## 3.7 Community

- Ask a question with a photo; answer; delete your own.
- Answers from **verified experts** carry the **"◆ خبير موثّق"** badge (set by an admin).
- **"إبلاغ / Signaler"** (report) on others' posts and answers: 4 reasons (spam, offensive, wrong or dangerous advice,
  other) → "✓ أبلغت". The LOOZ team decides on the dashboard. Once per person per text, 10 a day.

## 3.8 Photo diagnosis (paid, Beta)

1. Camera button (or Ask › "صورة"): tips (one almond leaf, close, in the light), how many photos are left today.
   The photo is made smaller and its GPS removed before sending.
2. "جاري النظر…" (looking…), a few seconds.
3. The result: **ثقوب في الأوراق** (shot hole) / **تجعّد الأوراق** (leaf curl) / **بقع على الأوراق** (leaf spot) with
   **"على الأرجح"** or **"غير متأكد"** (never "sure"), **the sick spots framed in red** on the photo, and 3 first steps.
   Nothing found: **"لم نجد هذه الأمراض الثلاثة."** + "this does not mean the tree is healthy".
4. Always: "this is not a final diagnosis" + the big button **"اسأل خبيرًا"** (ask an expert) → a community question
   with the photo and a ready text.

How: app → Edge Function `diagnose` → **Gemini** vision (`gemini-3.6-flash`); backups: a second Gemini key, then
Groq, then Roboflow. The verdict is **conservative**: "likely" only with high confidence AND a marked spot AND an almond
leaf. On our test photos Gemini found **4/4 diseases with 0/5 false alarms** (small test).

## 3.9 Voice assistant "لوز" (paid, Beta)

1. First time: a clear consent message ("your voice is sent to Google so لوز can understand you; لوز does not record
   your voice"), "موافق" / "لا، شكرًا".
2. Tap **"تكلّم"** and speak in Derja or French: "يسمع…" (listening) → "يفكّر…" + "ينظر في بستانك…" (looking at your
   orchard) → "يحكي…" (speaking, with its voice). Both texts appear on screen. Tap to interrupt.
3. It reads **the farmer's own zones and latest readings** (with the farmer's own login), never an invented number.
4. Rules: simple Derja, short; **never a pesticide, product, dose or recipe** → "هذا لازم يقولهولك خبير" (an expert must
   tell you that). 3 minutes per conversation, 5 minutes a day per farmer.

How: app → Edge Function `voice-token` → Google gives a **short-lived, single-use, locked token** → the app talks
**directly** to Gemini Live (`gemini-3.8-live`). LOOZ never stores the voice or the words, only the duration.

## 3.10 What is real and what is demo

| Real (Supabase) | Demo or fake |
| --- | --- |
| Accounts, sessions, profiles, roles | **Login**: any number + any 6-digit code, no SMS (`demo_login_enabled`) |
| Packs, bills from the database, orchard designer, 3D orchard | **Payment**: no money moves; the card is never saved or sent. Card **4000 0000 0000 0002** is always refused, any other well-formed card is accepted. A "وضع تجريبي" label is shown |
| Regional alerts, "أنا أيضًا", "تمّ", reports | Home weather, map, journal and tips use fake data (`lib/data/fake_data.dart`) |
| AI predictions, notifications (from simulated nodes) | Sensor nodes are **simulated** in Node-RED |
| Community, photos, expert badge | 🔊 "read aloud" buttons and phone push notifications: "قريبًا" (coming soon) |
| Photo diagnosis (Gemini), voice assistant (Gemini Live) | |

## 3.11 Where to find more

- [`mobile_app/SCREENS_CHECKLIST.md`](../mobile_app/SCREENS_CHECKLIST.md): every screen, its file, its checks.
- [PROJECT_STATUS.md §2–5, §15–18, §21](../PROJECT_STATUS.md).
- Screenshots: [screenshots/app-alerts/](screenshots/app-alerts/), [screenshots/ml-predictions-app/](screenshots/ml-predictions-app/),
  [screenshots/photo-diagnosis/](screenshots/photo-diagnosis/), [screenshots/sketch-designer/](screenshots/sketch-designer/),
  and the best ones in [readme/](readme/).
</content>
</invoke>
