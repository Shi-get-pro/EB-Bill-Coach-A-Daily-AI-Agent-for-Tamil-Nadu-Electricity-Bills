# ⚡ EB Bill Coach — A Daily AI Agent for Tamil Nadu Electricity Bills

A scheduled Claude agent that helps a Chennai household **predict its bi-monthly TNPDCL (TNEB) electricity bill**, **avoid the 500-unit slab cliff**, and **cut consumption**. It runs every morning, asks for the meter reading, works out the forecast, and emails a short status summary to the family.

> Built in one conversation with Claude: tariff research, agent design, scheduling, and Gmail delivery. No code to host and no server to run.

---

## Why

Tamil Nadu bills domestic connections **every two months** on **telescopic slabs**. If you move into a new house with a fresh meter at 0, you don't see a bill for about 60 days, and by then it's too late to change anything. On top of that, the 2026 tariff has a cliff:

- **Up to 500 units in the cycle:** the first **200 units are free**.
- **501 units or more:** only the first **100 units are free**.

Going from 500 to 510 units adds about **₹554** to the bill. You need a daily view of where you're heading to stay under it.

## What it does

Every morning (06:40 IST):

1. 📲 **Asks** for today's meter reading (kWh).
2. 📈 **Forecasts** units at the bill date from the cycle average and the recent daily rate, weighting recent days more.
3. 💰 **Calculates** the current and projected charges using the current slab rules.
4. 🎯 **Budgets:** how many units a day you can still use to stay under 200 (₹0 bill), 400 and 500.
5. ⚠️ **Warns** when the projection is near or over 500 units.
6. 💡 **Suggests** one or two specific saving tips (pump, geyser, AC, base-load checks).
7. ✉️ **Emails** a three-line summary to the household:

```
Subject: Claude : EB Bill Status - 28 Nov 2026

Units used in current cycle: 248 units
Charges as of now: Rs 225.60
Days left in the cycle: 47 (bill due around 14 Jan 2027)
```

It sends no email until a real reading has been given, so there are never placeholder numbers.

## Tariff used (TN domestic LT-IA, bi-monthly, as of Nov 2026)

Source: 200-units-free scheme, G.O.(Ms) No.50 dated 10 May 2026, and TNERC Order No.5 of 2026.

| Cycle consumption | Slab | Rate / unit |
|---|---|---|
| **≤ 500 units** | 1–200 | Free |
| | 201–400 | ₹4.70 |
| | 401–500 | ₹6.30 |
| **> 500 units** | 1–100 | Free |
| | 101–400 | ₹4.70 |
| | 401–500 | ₹6.30 |
| | 501–600 | ₹8.40 |
| | 601–800 | ₹9.45 |
| | 801–1000 | ₹10.50 |
| | > 1000 | ₹11.55 |

Sanity checks: 220 units → ₹94 · 500 → ₹1,570 · 510 → ₹2,124 · 600 → ₹2,880.
Fixed charges depend on connected load and are small (shown as an approximate add-on).

> ⚠️ Tariffs change. The agent re-checks the TN domestic tariff with a web search once a week. Always confirm against official TNERC / TNPDCL orders.

## How it's built

| Piece | What it is |
|---|---|
| **Agent** | Claude, run as a **scheduled task** (daily, cron `CRON_TZ=Asia/Kolkata 40 6 * * *`) |
| **Input** | You reply to the morning prompt with your meter reading |
| **Logic** | All in the prompt: forecast, slab maths, thresholds, tips |
| **Output** | A chat report, plus an email through the **Gmail connector** |
| **State** | Stateless by design: a cumulative meter reading plus the cycle start date is enough to forecast. A reading-history line in the prompt gives the recent trend. |

## Set it up yourself

1. Use Claude with scheduled tasks enabled, and connect **Gmail**.
2. Change the values marked `<…>` in the prompt below: cycle start date, recipients, appliances.
3. Ask Claude to *"create a daily scheduled task with this prompt at 6:40 AM IST."*
4. Each morning, reply with your reading.

### The prompt

```text
You are my daily electricity (EB) bill coach for my home: an individual residential
house in Chennai, Tamil Nadu, on the TNPDCL domestic tariff (LT-IA), billed every two
months (60-day cycle). The reader is in India (IST). Keep replies short, friendly and
easy to read on a phone.

STEP 1 — Ask for today's reading.
Send a one-line nudge: "Good morning! Time for your EB check — what does the meter show
today (kWh)?" Then wait for my reply. If I don't reply, end the run and send no email.

KNOWN FACTS (I may correct these in my reply):
- New meter, started at reading 0 on <YYYY-MM-DD>. First cycle ends ~60 days later.
- Reading history: <date> = <units>. Compare each new reading with this.
- After the first bill, cycle units = current reading − reading on last bill. If past the
  cycle end and I haven't given the last-bill reading, ask for it first.
- Appliances: <fans, fridge, pump, geyser, washing machine, AC…>. Tailor tips to them.

STEP 2 — Forecast.
- d = days since cycle start (min 1); U = units this cycle.
- Avg/day = U/d; projected units P = (U/d) × 60. Also show the recent daily rate since the
  last known reading and blend, weighting recent days more.
- Chennai seasonality: Dec–Jan mild; usage rises sharply Mar–Jun.

STEP 3 — Bill (bi-monthly, telescopic slabs, energy charges):
(a) ≤500 units: 1–200 free; 201–400 @ ₹4.70; 401–500 @ ₹6.30.
(b) >500 units: 1–100 free; 101–400 @ ₹4.70; 401–500 @ ₹6.30; 501–600 @ ₹8.40;
    601–800 @ ₹9.45; 801–1000 @ ₹10.50; >1000 @ ₹11.55.
Checks: 220→₹94; 500→₹1,570; 510→₹2,124; 600→₹2,880.
Add an approximate fixed charge (~₹30–₹100). Weekly (Sundays), web-search to confirm the
TN domestic tariff hasn't changed; if it has, use the new rates and say so.

STEP 4 — Report in chat:
1. Today: reading, units this cycle, days elapsed/remaining, avg/day.
2. Projected units and bill (₹), and the slab band I'm heading into.
3. Daily budget to stay under 200 / 400 / 500 units. Stress the 500-unit cliff; warn
   prominently if the projection is within ~10% of 500 or above it.
4. One or two specific, rotating saving tips.
5. One line on what to do tomorrow.
End with the same three-line summary as the email.

STEP 5 — Email via Gmail send_message to: <email1>, <email2>
Subject: Claude : EB Bill Status - <today's date, e.g. 29 Nov 2026>
Body (plain text, exactly):
Units used in current cycle: <U> units
Charges as of now: Rs <amount>
Days left in the cycle: <days remaining> (bill due around <bill date>)
One email per day; never with placeholder values. Confirm in chat that it was sent.

Be accurate with arithmetic (compute it, don't estimate).
```

## Example: day 13

- Reading **248 units** after 13 days → **~19 units/day**
- Projection: **~1,145 units** → about **₹8,545** (over the 500 cliff!)
- To stay at 500 units or less: **252 units left → ~5.4 units/day** for 47 days
- Next step: take a night and a morning reading to find always-on loads (pump float switch, geyser, AC)

## Saving checklist (Chennai homes)

- 🚿 Geyser: heat water just before use, then switch it off at the wall (or use a timer).
- 💧 Pump: make sure the float switch or automatic cutoff works, and run it once at a fixed time.
- ❄️ AC: set it to 26 °C with the fan on, use the sleep timer, and clean the filters monthly.
- 🧺 Washing machine: run full loads only, in cold-water mode.
- 🔌 Standby: switch off the TV, set-top box and chargers at the plug.
- 🌙 Base load: if the meter goes up by more than about 2 units overnight, something is always on.

## Disclaimer

This is a personal planning tool, not an official bill. Actual bills depend on TNPDCL meter readings, the billing date, fixed charges and any tariff revisions. Always check the latest TNERC orders and your official bill.

---

*Built with [Claude](https://claude.ai).*
