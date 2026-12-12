# 6. The video script

A proposed story of about **7–8 minutes**. Cut or shorten scenes to fit the challenge's time limit; the order follows
the story accounts of [05_video_preparation.md](05_video_preparation.md) and keeps the **frost scene last** (it can't be
undone).

Each scene: **Show** (what is on screen), **Do** (the clicks), **Say** (the voice-over, in English; translate as you
like). Words in quotes are the exact buttons on screen.

---

## Scene 0 · The problem (≈ 0:25)

**Show:** almond orchard footage or [readme/10_prototype_orchard.jpg](readme/10_prototype_orchard.jpg); a burnt leaf
or frozen blossoms if you have them.

**Say:**
> "In central and southern Tunisia, almond farmers face drought, heat waves and spring frost at bloom. Most of the
> time, they see the damage when it is already too late. Advice is far away, and many farmers read with difficulty."

---

## Scene 1 · LOOZ in one picture (≈ 0:25)

**Show:** the architecture diagram of [01_overview.md](01_overview.md) (export it, or animate it in the video editor).

**Say:**
> "LOOZ — 'almond' in Arabic — puts a sensor node in each zone of the orchard. AI models read the sensors and tell the
> farmer, in simple Tunisian Derja or in French, which zone has a problem, why, and the one thing to do now. LOOZ has
> three parts: the sensor network, the farmer's app, and a dashboard for our team."

---

## Scene 2 · The IoT: from the node to the cloud (≈ 0:50)

**Show and do:**
1. The prototype photos ([readme/09_prototype_case.jpg](readme/09_prototype_case.jpg), then
   [readme/10_prototype_orchard.jpg](readme/10_prototype_orchard.jpg)).
2. The Node-RED editor (http://127.0.0.1:1881): the flow, zoom on the layers.
3. The Node-RED dashboard (http://127.0.0.1:1881/dashboard): the 4 nodes and the line
   **"Envoi à Supabase : ✓ … acceptée(s)"**.
4. The admin dashboard › **Agriculteurs** › عادل البقلوطي: the 4 nodes "En ligne", the 3-day charts.

**Say:**
> "Here is our first node: solar powered, with soil moisture, soil and air temperature, humidity, light, and a piezo
> sensor on the trunk that hears the tree when it is thirsty. For this demo, four nodes are simulated in Node-RED with
> the same sensor behaviour. The farm gateway checks every packet — checksum, lost packets, stuck probes, battery,
> signal — computes stress indices, and sends a batch to Supabase every minute with its own secret key. The database
> checks again: the node must belong to this farm, be accepted by our team, and the farmer must have an active pack."

---

## Scene 3 · A new farmer signs up (≈ 0:40) — +216 22 999 005

**Do:** start screen in Arabic › "إنشاء حساب" › 22 999 005 › any 6 digits › "فلاح" › "معلوماتك": سلمى الشرفي, Sfax ›
pack **Free** › welcome › Home.

**Say:**
> "Salma is an almond farmer in Sfax. She signs up with her phone number. The app is in Arabic by default, right to
> left, with big buttons and simple words. She starts with the free pack."

---

## Scene 4 · Free pack: alerts and community (≈ 0:50) — +216 22 999 001

**Do:**
1. Log in as 22 999 001 (the same سلمى, a demo account).
2. Home shows the alert **"موجة سخانة في صفاقس"** (heat wave in Sfax) › open it › "ماذا أفعل؟" steps › **"أنا أيضًا"**.
3. *(Split screen)* Dashboard › **Alertes**: the same alert with its Arabic + French preview; the count
   "1 « Moi aussi »".
4. App › **المجتمع**: a question with a leaf photo, answered by **ريم العلوي ◆ خبير موثّق**.
5. *(Optional)* "إبلاغ" on a post › a reason › "✓ أبلغت" › Dashboard › Communauté › **Signalements** › Masquer.

**Say:**
> "Even on the free pack, Salma receives regional alerts for her governorate, written by our team in Arabic and French,
> with clear steps. When she taps 'me too', our dashboard sees that the problem is real in the field. In the community,
> farmers ask questions with a photo, and verified agronomists answer."

---

## Scene 5 · Upgrade: draw your orchard (≈ 1:00) — +216 22 999 005

**Do:**
1. Log in as 22 999 005 › tab **"بستاني ★"** (locked) › "★ ابدأ بريميوم" › **"ارسم بستانك"**.
2. Draw the outline: **"بإصبعك، على شبكة"**, or **"من صورة"** with the paper sketch (strong moment: the app finds the
   outline on the photo).
3. The zones: "أعطي عدد المناطق والأشجار" › 3–4 zones › details.
4. The review: area, zones, sensors, the price **from the database** › "★ ادفع وابنِ بستاني".
5. Card **4242 4242 4242 4242**, a future date, 3 digits, a name › "تم الدفع!" › "جاري بناء بستانك…" › the 3D orchard
   with nodes **"في انتظار التركيب"** (waiting for installation).

**Say:**
> "To protect her trees, Salma moves to the paid pack: 8 dinars per zone for 30 days, one sensor node per zone. She
> draws her orchard with her finger — or simply takes a photo of a sketch on paper. The app cuts it into zones, and the
> price comes from our database. After payment — a demo payment here — her orchard appears in 3D, and an installation
> visit is created for our team."

*(Mention "demo payment" once on screen; the app shows "وضع تجريبي".)*

---

## Scene 6 · Our team installs a node (≈ 0:25) — dashboard

**Do:** Dashboard ("Connexion démo") › **Agriculteurs** › **سليم الحمروني** › zone D, node **DEMO-D** ›
**"Accepter l'installation"** (the code is filled in) › confirm.

*(The new sign-up of scene 5 is not a demo account, so "Connexion démo" can't see it: we show the same step on the demo
farmer سليم.)*

**Say:**
> "When our technician installs a node, the team accepts it on the dashboard with the code printed on the box. From
> this moment, its readings are accepted. Every admin action needs a reason and is written in a log that nobody can
> change."

---

## Scene 7 · The AI at work (≈ 1:10) — +216 22 777 001

**Do:**
1. Log in as 22 777 001 (عادل البقلوطي) › **"بستاني ★"**: the 3D orchard, each zone coloured with its label.
2. Tap **zone B** (lack of water, the leaking irrigation line) › the panel: state, "على الأرجح", the Derja text,
   **"ماذا أفعل؟"** (one action), **"لماذا؟"** (reason bars), latest readings.
3. *(If it shows)* zone D with **"مشكل في الحسّاس"** (sensor problem): its soil probe glitches from time to time, so
   this label comes and goes — film it when it appears. "We never guess with a broken sensor."
4. Switch to **FR** once and show the same panel in French.
5. *(Split screen)* Dashboard › **Prédictions IA** › open zone B: the same text in French and Derja + the SHAP values.

**Say:**
> "Adel's orchard is live. Every 15 minutes, two machine-learning models run for each zone: a frost model, and a
> LightGBM model that detects water deficit, waterlogging, heat, frost damage and root problems. Zone B is short of
> water: the irrigation line leaks. LOOZ tells him why — the soil is drying fast — and one thing to do. The reasons come
> from SHAP, and the sentence in Derja is written by an AI and checked: no numbers, no pesticide doses. When a sensor
> is broken, LOOZ says so instead of guessing."

---

## Scene 8 · Photo diagnosis (≈ 0:35) — still 22 777 001

**Do:** camera button › the tips › "اختر من الصور" (or the camera) › the leaf photo › "جاري النظر…" › the result with the
sick spots framed in red › "ماذا أفعل؟" › **"اسأل خبيرًا"** › the ready question with the photo.

**Say:**
> "Adel sees spots on a leaf. He takes a photo. Gemini vision finds the disease and marks the sick spots. LOOZ is
> careful: it says 'likely', never 'sure', and one tap sends the photo to a verified expert in the community."

*(Limit: 15 photos a day for the whole app. If Google is busy, cut and try again.)*

---

## Scene 9 · The voice assistant "لوز" (≈ 0:35) — still 22 777 001

**Do:** the assistant bar › **"تكلّم"** › (first time: "موافق") › ask in Derja: **"شنوّة حال السانية؟"** ("how is my
orchard?") › "ينظر في بستانك…" › "لوز" answers with its voice; the texts appear.

**Say:**
> "Many farmers prefer to speak. Adel asks in Derja how his orchard is doing. 'Looz' reads his own zones and sensors,
> and answers with its voice. It never gives a pesticide name or a dose: for that, it sends him to an expert."

*(Limit: 5 minutes a day for this farmer. Rehearse with another account or another day.)*

---

## Scene 10 · The frost night (≈ 0:45) — the finale

**Do:**
1. Node-RED dashboard › switch **"Scénario : nuit de gel (floraison)"** on.
2. Keep recording 2–3 minutes (cut in editing) on the app of 22 777 001.
3. The banner appears: **"المنطقة د: خطر صقيع الليلة"** — "اضغط لترى المنطقة" › tap › zone D in the frost colour ›
   the panel: the reasons (cooling fast, clear sky, dry air) and the action.
4. *(Optional)* Alerts tab › **بستاني**: the frost card; the bell count.

**Say:**
> "Now the hardest moment of the year: a clear night in February, the trees are in bloom. Zone D is the lowest part of
> the orchard, where cold air goes down. Hours before the frost, LOOZ warns Adel: frost risk tonight in zone D. He
> still has time to act."

---

## Scene 11 · Closing (≈ 0:25)

**Show:** the LOOZ logo, the team name, a split screen app + dashboard.

**Say:**
> "LOOZ: sensors, AI, and simple words — in Arabic and French — so every almond farmer can act before it is too late.
> Data is protected with database rules on every table, separate keys for each device, and a log of every admin
> action. Next steps: real sensor nodes in the orchard, real SMS login and real payment. Team HRIGA, IEEE ESPRIT
> Student Branch."

---

## Short version (≈ 3 minutes)

If the time limit is short, keep: Scene 0 (problem) → Scene 1 (picture) → Scene 2 shortened (prototype + Node-RED
dashboard, 20 s) → Scene 7 (AI in 3D) → Scene 8 (diagnosis) → Scene 10 (frost) → Scene 11 (closing).

## Things to say honestly (if the jury asks, or in a caption)

- The demo uses **simulated** sensor nodes; the physical prototype exists and was tested in an orchard.
- The login (any code), the payment and "Connexion démo" are **demo modes**, to be turned off before a real launch.
- The photo diagnosis and the voice assistant are **Beta**, on Google's free tier for now.
- The frost model was trained for one decision time (2 h after sunset); LOOZ runs it every 15 minutes.
</content>
</invoke>
