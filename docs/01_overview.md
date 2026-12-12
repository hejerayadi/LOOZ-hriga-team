# 1. Overview: the problem, the solution, the architecture

## The problem

- Almond orchards in **central and southern Tunisia** (Sfax, Sidi Bouzid, Kasserine…) suffer from **drought**,
  **heat waves** in summer and **spring frost** when the trees are in bloom (February–March).
- The farmer usually **sees the damage too late**: leaves already burnt, flowers already frozen.
- Advice from an agronomist is **hard to reach**, and many farmers **read with difficulty**.

## Our solution: LOOZ

1. **We install one sensor node per zone** of the orchard. It measures the soil and the air all day.
2. **AI models** read these measures every 15 minutes and detect a problem **before** it is visible:
   frost tonight, lack of water, too much water, extreme heat, frost damage, root problems.
3. **The farmer gets a simple message** in Tunisian Derja (or French): which zone, why, and **one action**.
   No numbers, no technical words, no pesticide doses (those come from a human expert).
4. Around this core, the app gives **photo diagnosis** of sick leaves, a **voice assistant** for farmers who prefer
   to speak, **regional alerts** (frost, heat…) and a **community** where **verified experts** answer.
5. **The LOOZ team** runs everything from an **admin dashboard**: accept new sensor nodes, watch predictions,
   moderate the community, send regional alerts, manage packs.

## The three parts

| Part | Who uses it | Technology | Folder |
| --- | --- | --- | --- |
| **IoT** | Installed in the orchard | Sensor nodes (a physical prototype exists; the demo uses 4 ESP32 nodes simulated in Node-RED) → MQTT (Mosquitto) → **Node-RED** gateway | [`iot/node-red/`](../iot/node-red/) |
| **Mobile app** | Farmers and experts | **Flutter** (web, Android, iOS), Arabic RTL + French | [`mobile_app/`](../mobile_app/) |
| **Admin dashboard** | The LOOZ team | **Next.js** frontend + **FastAPI** backend, in French, local only (127.0.0.1) | [`dashboard/`](../dashboard/) |
| Cloud (shared) | All of the above | **Supabase**: Postgres + Row Level Security, Realtime, Storage, Edge Functions | [`supabase/`](../supabase/) |
| AI worker | Runs on the server | **Python**: the 2 models, SHAP, Groq texts | [`dashboard/backend/ml/`](../dashboard/backend/ml/), models in [`AI_modules_time_series/`](../AI_modules_time_series/) |

## Architecture

```mermaid
flowchart LR
  S["Sensor nodes<br/>(1 per zone)"] -->|"MQTT"| NR["Node-RED gateway<br/>checks + rules"]
  NR -->|"HTTPS + gateway key<br/>1 batch / minute"| EF
  subgraph SB["Supabase (cloud)"]
    EF["Edge Functions<br/>iot-ingest · diagnose · voice-token · demo-auth"]
    DB[("Postgres + RLS<br/>Realtime · Storage")]
    EF --> DB
  end
  W["AI worker (Python)<br/>frost + stress · SHAP"] -->|"own key"| DB
  W -->|"texts"| GQ["Groq"]
  APP["Flutter app<br/>Arabic / French"] <-->|"RLS + Realtime"| DB
  APP --> EF
  EF --> AI["Gemini · Groq · Roboflow<br/>(photo diagnosis)"]
  APP -->|"voice, short-lived token"| GL["Gemini Live"]
  DASH["Admin dashboard<br/>Next.js + FastAPI"] -->|"admin's own login (RLS)"| DB
```

## The journey of one sensor reading (a good story for the video)

1. **03:45 at night, zone D** (the low part of the orchard, where cold air goes down): the node measures air
   temperature 1 °C, dry air, clear sky.
2. **The node sends** its packet over MQTT to the **Node-RED gateway** of the farm.
3. **The gateway checks** the packet (checksum, values in range, no lost or repeated packets, probe not stuck,
   battery, signal), computes water and heat stress indices, and turns everything into **codes** (no sentences).
4. **Once a minute** the gateway sends a batch over HTTPS to the Supabase Edge Function **`iot-ingest`**, with its
   secret gateway key.
5. **The database checks again**: the key, that the node belongs to this gateway's orchard, that an admin
   **accepted its installation**, that the farmer has a **running paid pack**. Then it saves the reading.
6. **The AI worker** sees the new reading, rebuilds the features from the last hours, runs the **frost model**:
   probability above the alarm threshold → **"frost risk tonight"**.
7. **SHAP** says why (falling air temperature, clear sky, dry air…), and **Groq** writes a short sentence in Derja and
   French. The sentence is checked (no numbers, no product names), or replaced by a fixed template.
8. **Supabase Realtime** pushes the result to the farmer's app: zone D turns to the frost colour in the 3D orchard, and
   a banner appears: **"المنطقة د: خطر صقيع الليلة"** ("Zone D: frost risk tonight"). One tap shows the reason and
   **one action**.
9. **The admin dashboard** shows the same prediction in "Prédictions IA", with the SHAP values.

## Why these choices (short answers for the jury)

| Question | Answer |
| --- | --- |
| Why one node per zone, not per tree? | Cheaper (8 TND per node per month for the farmer), and trees of one zone share soil, water and air. |
| Why Node-RED as the gateway? | It runs on a small computer on the farm, keeps readings in memory when the internet drops (up to 5000), and is easy to change. |
| Why codes, not sentences, in the database? | Each screen writes the text in its own language (Arabic, French) from the same codes. |
| Why Supabase? | Database rules (RLS) on every table, live updates (Realtime), file storage and server functions in one place. |
| Why explanations with SHAP? | A farmer trusts an alert more when they see **why**. SHAP gives the true main reasons of each prediction. |
| Why no numbers in the farmer's text? | Many farmers read with difficulty; the app shows the readings separately for those who want them. |
| Why the voice assistant? | Speaking is easier than typing for many farmers. |
</content>
</invoke>
