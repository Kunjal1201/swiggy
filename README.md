# Block Lunch 🍱

**One cart. One cutoff. One drop.**
A working prototype for the *Swiggy Food for Thought Challenge 2.0 (Round 1)* that turns scattered hostel lunch orders into one planned, low-cost delivery per hostel block.

🔗 **Live demo:** https://kunjal1201.github.io/swiggy/
💻 **Source:** https://github.com/Kunjal1201/swiggy

> ⚠️ This is a concept prototype. All restaurants, prices, events and discounts are simulated, and Swiggy MCP calls are stubbed (see [Roadmap](#roadmap)).

---

## The problem

Hostel students order food in small, last-minute, scattered orders. They split bills over WhatsApp, chase friends for UPI payments, and often miss the free-delivery minimum. Riders make many separate trips to the same campus gate and lose time waiting for students to come out. Swiggy ends up with a higher cost per order, and students pay more.

**Primary research:** Google Form survey of **92 students** across multiple campuses (NMIMS, SAKEC, Vidyalankar, DJSCE and more).

| Finding | Result |
|---|---|
| Often/always miss the free-delivery minimum and pay extra fees | **53%** |
| Often/always wait because the rider is stuck at the gate | **47%** |
| Often/always chase friends for UPI payments | **46%** |
| Order with friends/hostel mates at least half the time | **65%** |
| Would order before a fixed deadline if delivery is cheaper or free | **67%** |
| Would eat out more often with student discounts | **86%** |

Among the 33 hostel/PG respondents the pain is sharper: **73%** gate delays, **67%** UPI chasing, **88%** group ordering.

## Three ideas, one app

Students voted on three ideas. Block Lunch combines the best of all of them:

| Idea | Votes | What it became in the prototype |
|---|---|---|
| **A. Shared Cart** | 28 (30.4%) | Create or join a cart with a code; everyone sees their own share and the full bill |
| **B. Student Dineout Deals** | 27 (29.3%) | Dineout group booking with tiered group discounts and an off-peak bonus |
| **C. Scheduled Block Lunch Drop** | 37 (40.2%) | Fixed cutoff, one rider, one drop at the block gate, pooled delivery fee |

## Features

**Block Cart (shared cart)**
- Create a cart with a block name, order cutoff time (e.g. 11:00 AM) and drop time (e.g. 1:00 PM); share the generated code.
- Friends join with the code and add items until the cutoff. A live countdown shows the time left.
- **3 to 8 students** per cart. Below 3 ordering students, orders fall back to normal individual delivery with a per-student fee.
- Per-student bill split: each person sees their own total and the group total.
- **Calories and protein** shown per dish and per student.
- **AI suggestion:** recommends a restaurant from the group's lowest budget and veg preferences.
- **Live order tracking** through 5 steps: payment confirmed, restaurant preparing, rider picked up the batch, out for delivery to the block gate, delivered at the block gate.

**Dineout (off-peak group booking)**
- Pick a restaurant, time slot and group size to book a table.
- Group discount tiers: 1-2 people 0%, 3-4 people 5%, 5-6 people 10%, 7-8 people 15%, 9-12 people 20%.
- Extra **+10% off-peak bonus** on off-peak slots. Total discount is capped at 40%.

**Also in the app:** Food, Instamart-style grocery tab, and a Scenes tab for campus events, to feel like the real Swiggy experience.

## How the batching saves money

```
Delivery cost per order = trip cost ÷ students in the block
```

In the prototype a student ordering alone pays a demo delivery fee of ₹45. When 3 or more students order together the fee is pooled and shown as ₹0. These are **demo numbers**. Real savings will be measured in the pilot.

## Try it

**Online:** open the [live demo](https://kunjal1201.github.io/swiggy/).

**Locally:** the whole app is a single `index.html` with no build step.

```bash
git clone https://github.com/Kunjal1201/swiggy.git
cd swiggy
python3 -m http.server 8000     # or just open index.html in a browser
```

**Simulate several students:** the app keeps carts in `localStorage` and each browser tab has its own identity (`sessionStorage`), so every tab acts like a different phone.

1. Tab 1: open **Block Cart**, create a cart and copy the code.
2. Tabs 2 and 3 (and more): open the app, choose **Join**, enter the code and add items.
3. With 3 or more students ordering, watch the delivery fee pool and the per-student bill split.
4. Place the batch order and follow it in **Track**.

## Tech

- Vanilla HTML, CSS and JavaScript in one file (`index.html`), no dependencies
- State in browser `localStorage` (carts) and `sessionStorage` (per-tab identity)
- Hosted on GitHub Pages

## Roadmap

The prototype marks where a real backend plugs in:

- [ ] Replace the `localStorage` cart store with a shared backend (for example Supabase) so real phones can join the same cart
- [ ] Replace the stubbed Swiggy MCP calls with real calls through a backend (host OAuth session)
- [ ] UPI split-payment integration
- [ ] Restaurant batch-prep view (one consolidated order per block)
- [ ] Rider app: one pickup, one drop at the block gate

## Pilot plan

| Phase | Scope |
|---|---|
| **1. Pilot (4 weeks)** | 2-3 hostel blocks on one campus, 1-2 partner restaurants, one fixed lunch slot |
| **2. Expand** | 10 campuses, more restaurants, AI recommendations and Dineout off-peak deals |
| **3. Scale** | City-wide across hostel and PG clusters |

**Success metrics:** delivery cost per order (single vs batched), orders per student per week, participation rate per block, rider wait time at the gate.

**Risks and fixes:** minimum not met → revert to normal delivery; food gets cold → align prep with the drop time; low participation → launch discounts.

## Team

**Team Async Awaiters** · Darpan Kotak, Kunjal Patil, Divyanshu Paste, Amey Nagotkar · Shah & Anchor Kutchhi Engineering College

*Built for the Swiggy Food for Thought Challenge 2.0. Not affiliated with or endorsed by Swiggy.*
