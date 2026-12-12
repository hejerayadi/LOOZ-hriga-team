# 2. IoT: from the sensor node to the AI prediction

```mermaid
flowchart LR
  N["Sensor node<br/>1 per zone · solar"] -->|"LoRa 433 MHz"| G["Gateway box<br/>Arduino Nano + Ra-01 + SIM800L"]
  G -.->|"SMS if danger"| P["Farmer's phone"]
  G -->|"MQTT over GPRS"| R["MQTT broker + Node-RED<br/>checks · stress indexes"]
  R -->|"HTTPS, 1 batch / min<br/>+ secret key"| F["Edge Function<br/>iot-ingest"]
  F --> D[("Supabase<br/>node_latest · node_readings<br/>node_alert_events")]
  D --> W["AI worker<br/>frost + stress"]
  W --> M[("ml_latest · ml_history<br/>ml_notifications")]
  M -->|"Realtime"| A["Farmer's app"]
  D --> B["Admin dashboard"]
  M --> B
```

In the demo, Node-RED simulates the 4 nodes and the gateway.

## 2.1 The sensor node

**One node = one zone** of the orchard (several trees that share the same soil and water).

### What it measures

| Channel | Sensor | What it tells us |
| --- | --- | --- |
| Soil moisture (%) | Capacitive soil probe | Is there enough water at the roots? Too much? |
| Soil temperature (°C) | DS18B20 (waterproof, 1/16 °C steps) | Root conditions, frost protection by the soil |
| Air temperature (°C) + humidity (%) | DHT22 | Heat waves, frost nights, dry air |
| Light (10-bit value, 0–1023) | LDR (light-dependent resistor) | Sunshine, clear sky (clear nights are colder) |
| Trunk vibration | Piezo discs on the trunk + vibration module | "Clicks" from the wood rise when the tree is thirsty |
| Battery (%) + radio signal (dBm) | The node itself | Is the node healthy? |

These are the channels the AI models were trained on (same names). Two differences between the prototype and the
training data:

- **Air (DHT22):** the models were trained on **DHT11-style values**: whole numbers, nothing below 0 °C, humidity
  between 20 and 90 %. The DHT22 gives decimals and goes below 0 °C. The simulator in the demo gives DHT11-style values.
- **Light (known point to fix before real use):** the Arduino Nano reads light as a **10-bit** value (0–1023). The
  models, the simulator and the AI worker use a **12-bit** value (0–4095, "full sun" from 4000). Today nothing scales
  the 10-bit value to 12 bits (not the node, not Node-RED, not the worker). With real nodes, the light value would look
  4 times too dark and would never reach "full sun". This must be fixed (for example, multiply by 4 in Node-RED) before
  real nodes are used.

### The physical prototype

We built a first real node and a gateway box. Photos:
[readme/09_prototype_case.jpg](readme/09_prototype_case.jpg) (a small lime case with a black antenna, without a solar
panel) and [readme/10_prototype_orchard.jpg](readme/10_prototype_orchard.jpg) (the LOOZ node with its solar panel
roof, in an almond orchard).

| Item | Value |
| --- | --- |
| Microcontroller | Arduino Nano (one in the node, one in the gateway box) |
| Radio | Ra-01 LoRa 433 MHz (node → gateway box); SIM800L GSM/GPRS (gateway box → cloud + SMS alerts) |
| Power | 5 V solar cell + DFR0559 solar power manager + 3 × 18650 batteries (4,500 mAh) |
| Sensors | Capacitive soil moisture v1.2, DS18B20, DHT22, LDR, piezo discs + vibration module (read through an ACS712) |
| Case | 3D-printed lime case with "LOOZ" on it, the solar panel is the roof |
| Cost | Node parts 213.6 TND, gateway box parts 82.0 TND (SELI order, November 2026) |

### The gateway box (hardware)

The gateway box is an **Arduino Nano** with a **Ra-01 LoRa receiver** and a **SIM800L** (GSM/GPRS). It:

1. **receives** the nodes' data by LoRa (433 MHz);
2. **sends** it by MQTT over GPRS (mobile data) to the MQTT broker + Node-RED;
3. **sends an SMS** straight to the farmer when there is danger. The SMS works even when the farmer's phone has no
   internet.

**Be honest in the video:** the prototype exists and was tested in an orchard, but **the live demo uses the 4 nodes
and the gateway box simulated in Node-RED**. Say it clearly: "the app and the demo use simulated nodes that behave like the real sensors".

## 2.2 The simulated orchard (for the demo)

Node-RED simulates the orchard **"VERGER-NORD"** with 4 nodes, one per zone. Every **5 seconds = 15 simulated
minutes** (so one simulated day passes in 8 minutes).

| Node | Zone | Variety, age | Soil | What happens |
| --- | --- | --- | --- | --- |
| NODE-01 | A | Nonpareil, 8 years | Sandy loam | Normal: everything is fine |
| NODE-02 | B | Nonpareil, 10 years | Sandy loam | **The irrigation line leaks**: the soil dries, the level climbs to "Critique" |
| NODE-03 | C | Tuono, 12 years | Loamy sand, high spot | **Hot zone** |
| NODE-04 | D | Ferraduel, 4 years | Sand, **low spot** | **Faulty soil probe from time to time** (impossible or stuck values → "Problème de capteur" for about 2 simulated hours, then normal again) |

The demo farmer **+216 22 777 001 "عادل البقلوطي"** (Sfax) has exactly this orchard in Supabase: zones A–D, nodes
NODE-01…04, 18 trees.

### Two scenarios

| Scenario | Date simulated | What you see |
| --- | --- | --- |
| **Summer** (default) | From 15 June, 05:00 | Water and heat stress during the day |
| **Frost night** | 18 → 19 February (bloom) | Clear, dry night; **zone D** (low spot, cold air goes down) reads 0 °C around 04:00. The app shows **"المنطقة د: خطر صقيع الليلة"** about 1 hour after sunset |

Switch: **"Scénario : nuit de gel (floraison)"** on Node-RED's dashboard (or `LOOZ_SCENARIO=frost` in
`iot/node-red/.env`). The clock **jumps forward** to the scenario and sends the 36 hours before at once (the models need
history). The clock **never goes back**. To start again from 15 June: stop Node-RED, delete `iot/node-red/context`,
start again.

## 2.3 Node-RED (processing)

Node-RED is **not** the gateway box (2.1). It runs with the MQTT broker: it receives the readings, checks them,
computes the stress indexes and sends them to Supabase. In the demo it also plays the 4 nodes and the gateway box.
(In the code and the database, Node-RED is still called the "gateway": `gateway.js`, the `gateways` table, the
`lgw_…` key. These names are kept.)

The flow "Almond Smart Farm" in [`iot/node-red/flows.json`](../iot/node-red/flows.json). Its code is in
[`iot/node-red/src/`](../iot/node-red/src/).

| Layer | File | What it does |
| --- | --- | --- |
| L1 Nodes | `simulator.js` | The 4 simulated nodes, the scenarios, the clock |
| L2/L3 Checks | `gateway.js` | Checks each packet: **checksum**, values in range, **lost or repeated packets** (sequence number), **stuck probe** (same value 8 times), **low battery** (< 15 %), **weak signal** (< −105 dBm), disconnected soil probe |
| L4 Rules | `rules.js` | Remembers 3 days per node, learns the node's "normal" soil moisture, computes a **water stress index** and a **heat stress index** (0–100) and an anomaly score, gives a level: OK · INFO · WATCH · WARNING · CRITICAL · CAPTEUR (sensor problem). A sensor fault holds the "CAPTEUR" state for 2 simulated hours |
| L5 Dashboard | (flow) | Its own French dashboard: http://127.0.0.1:1881/dashboard |
| L6 Supabase | `codes.js` | Turns each reading into **codes** (no sentences), keeps them in memory (up to **5000** if the internet is down), sends **one batch per minute** (20 s for a live demo) |
| MQTT | (flow) | Also publishes on the local Mosquitto: `farm/VERGER-NORD/validated`, `farm/VERGER-NORD/<node>/health`, `farm/VERGER-NORD/alerts` |

**What to show on screen:** the Node-RED editor (the flow), and the Node-RED dashboard line
**"Envoi à Supabase : ✓ 10:21:05 · 48 acceptée(s)"**.

## 2.4 The link to Supabase (migration 012)

- Node-RED sends `POST` to the Edge Function **`iot-ingest`** with its **secret key** `lgw_…` in a header.
- The function hashes the key (SHA-256) and calls the database function `iot_ingest()`, which **checks everything**:
  - the key matches an active gateway (Supabase stores **only the hash**);
  - each node belongs to **this gateway's own orchard**;
  - an admin **accepted the node's installation**;
  - the farmer has a **running paid pack**;
  - the values make sense.
- Refused readings are counted with the reason (for example "installation non acceptée"); the dashboard shows it.
- An **emergency switch** `app_settings.iot_ingest_enabled = false` refuses every gateway (Node-RED keeps the readings
  and sends them later).

| Table | What it keeps |
| --- | --- |
| `gateways` | Each Node-RED that may send data (one per farm), its key hash, on/off |
| `node_latest` | The last reading of each node (live) |
| `node_readings` | History: 1 point per hour per node, last 30 days |
| `node_alert_events` | Each time a node's level changes |
| `node_fault_days` | Sensor problems per day |

**Node states** shown on the dashboard: En attente d'installation · Installé, aucune donnée · En ligne · Hors ligne
(nothing for 5 min in demo, 35 min for real nodes) · Problème de capteur.

**Volume** (Supabase Free plan): 1 call a minute = 43,200 calls a month (limit 500,000); about 1 MB of history for the
demo, it never grows more.

## 2.5 From readings to AI predictions (migration 019)

The **AI worker** (`python -m ml.worker`, in [`dashboard/backend/ml/`](../dashboard/backend/ml/)) runs every 10 s:

1. asks Supabase which nodes have a new reading (with **its own key**, never the admin key);
2. reads the orchard's history and rebuilds the model features ([ml_features.md](ml_features.md));
3. runs the two models from [`AI_modules_time_series/`](../AI_modules_time_series/);
4. computes **SHAP** reasons;
5. asks **Groq** for a short text in Derja + French, **only when the prediction changes**;
6. saves the result. Supabase Realtime pushes it to the app.

| Model | Type | Output | Test results |
| --- | --- | --- | --- |
| **Frost tonight** | StandardScaler + logistic regression | frost risk / no frost; alarm threshold 0.664 | Recall 0.85, precision 0.47, PR-AUC 0.69 (test season) |
| **Tree stress** | LightGBM (tuned) | none · water deficit · waterlogging · heat · frost damage · root zone | Macro-F1 0.72 (test) |

**Explanations.** SHAP gives the features that pushed the prediction; they are grouped into **farmer words**
("the soil is drying fast", "clear sky", "cooling fast"…) and shown as bars. Groq (`qwen/qwen3.8-27b`) writes the text.
Every text is checked: valid in both languages, short, **no number**, no Latin letters in the Arabic, **no pesticide,
product or dose**. A text that fails = the app shows a fixed text built from the codes.

**Safety rules.**

- A node with a sensor problem gets **no prediction** ("مشكل في الحسّاس"), never a guess.
- The stress model needs at least 20 valid hours in the last 24, else "قراءات غير كافية" (not enough readings).
- The same problem never notifies twice (one open notification per node and model).

**Honest limits (say them if asked).**

- The frost model was trained for **one decision time: 2 hours after sunset**. LOOZ runs it every 15 minutes; outside
  the evening the answer is an indication. It was trained on November–April data.
- The scripts that generated the training datasets are not in this repository (only the notebooks and the saved
  models are); the features were rebuilt from the notebooks. Before real farmers, the
  models must be checked on real days and nights.

## 2.6 Security of the IoT link

- Node-RED's key (`lgw_…`) exists only in `iot/node-red/.env` (git-ignored). Supabase stores only its hash. A new key stops the
  old one at once (Dashboard › Capteurs › Passerelles › Nouvelle clé).
- The AI worker has its own key, also stored as a hash. No `service_role` key in Node-RED or in the worker.
- Node-RED's editor and dashboard listen on **127.0.0.1 only**.
- A node that is not accepted by an admin, or a farmer without a paid pack: every reading is refused.

## 2.7 Where to find more

- [`iot/node-red/README.md`](../iot/node-red/README.md): start, settings, tests (`node test/flow_test.js`, 17 checks).
- [PROJECT_STATUS.md §12 and §18](../PROJECT_STATUS.md): every detail.
- Screenshots: [screenshots/admin-dashboard-phase-a/](screenshots/admin-dashboard-phase-a/) (nodes live on the
  dashboard), [screenshots/ml-predictions-app/](screenshots/ml-predictions-app/) (predictions in the app).
</content>
</invoke>
