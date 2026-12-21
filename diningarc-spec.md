# DiningArc™ (品康桥) — Product & Architecture Specification (`v0.2-delta` · `2026-12-20`)

**Version:** `v0.2-delta`\
**Date:** `2026-12-20` (Saratoga, CA)\
**Scope:** **Last 24-Hour Delta Spec** — captures recent UI, workflow, privacy, and mobile updates only (not the full end-to-end platform spec).\
**Tagline:** *Tastier × Healthier*\
**Architecture:** Symmetric Dual-Role System (**Diner ↔ FSP**) backed by Supabase PostgreSQL + Row Level Security (RLS).

---

## 1. Core Philosophy & Competitive Moat

* **0% Menu Markup:** Direct connection between local diners and neighborhood kitchens (`5 mi` / `10 mi` / `★ Favorites`).
* **Symmetric Data Model:** Diners express taste & health intent once; FSPs receive that exact structured intent on **1 clean Kitchen Ticket** (`1 FSP = 1 Ticket`).
* **Privacy-by-Design (`consent_profiles`):** Health, allergy, and dietary preferences are locked behind explicit opt-in consent (`shared_with_fo = true/false`). Diners own their profile and control what is shared.

---

## 2. Role Model

* **`DasSo` (Solo Diner):** A household of 1 using the same engine as Family mode.
* **`DasFo` (Family Organizer):** Coordinates meals, toggles active diners, owns the single Family default filter engine, and splits the bill (`By Person` / `Equal`).
* **`DasFm` (Family Member):** Saved on the household roster with optional personal QR code and opt-in dietary profile.
* **`DasG` (Guest):** Temporary diner added via Manual Add or QR with optional per-order consent.
* **`FSP` (Food Service Provider):** Kitchen console managing incoming tickets, live load (`Calm` / `Busy +15 min` / `Paused`), menu availability, Staff PIN, and Owner Toolbox.

---

## 3. Family Workflow: Fo Default Engine × Active Fm/Guest Data

* **Single Default Engine:** In **Family (`DasFo`)** mode, **Fo's default filter settings** (`applyTasteFilter` ON/OFF, radius, healthier loop) act as the single order engine. There are **no separate per-member defaults** to maintain.
* **Roster Pull-Down (`+ Family & guests`):**
  1. Compact collapsible header replaces redundant *"Order for..."* titles.
  2. Numbered list (`1.`, `2.`, `3.`) showing each member's name, role badge (`Fm` / `Guest`), and consented preference note.
  3. **Square Checkbox Toggle:**
     * **Green filled square (`✓`)** = Included in today's order, headcount, bill split, and kitchen notes.
     * **Empty square (`□`)** = Skipped today (remains safely saved in the roster).
  4. **Scan QR** button & **Manual Add** row (with per-order consent checkbox) sit at the top and bottom of the drawer.
* **Active Diner Selection:**
  * Tapping any `Fm` or `Guest` row highlights them as **`Active`**.
  * Opening any kitchen menu automatically **swaps the filter input** from Fo's own profile to the **active `Fm`/`Guest`'s consented preference** (`consented !== false`).
  * Menu cards provide a 1-tap **`+ Add for [Name]`** button right at the top.

---

## 4. Toolbox Structure

* **Solo (`My Toolbox`):**
  1. **My Taste & Health Profile** (Selectable chips + Custom Note + `Apply as menu filter` toggle)
  2. **2-Week Plan (AI Draft)** (1-tap `✨ Auto-Fill Draft with AI`, Week 1 / Week 2 toggle, `↻` swap, `Find` shortcut — optional & bypassable anytime)
  3. **My Personal QR Card**
  * *Invite a Local Kitchen →* (Inline QR card modal)
* **Family (`Family Toolbox`):**
  1. **Household Health Vault** (Shared chips + Custom Note + `Apply as menu filter` toggle)
  2. **Scan Family Member QR** (Inline scanner modal)
  3. **Default Split Mode** (`By Person` / `Equal` toggle synced with Family Cart)
  * *Invite a Local Kitchen →* (Inline QR card modal)
  * *(2-Week Plan is intentionally kept out of Family Toolbox to keep it focused.)*

---

## 5. Mobile (iPhone) Viewport Standards

* **Viewport Lock:** `maximum-scale=1.0, user-scalable=no, viewport-fit=cover`.
* **Zero Horizontal Drift:** `html, body { max-width: 100%; overflow-x: hidden; }` + `min-w-0` on `<main>`, `<section>`, and grid cards.
* **Prevent iOS Auto-Zoom:** `font-size: 16px !important;` applied to `input`, `select`, and `textarea` on screens `≤ 768px`.

---

## 6. Next Implementation Queue (Post-GitHub Upload)

1. Persist **`Family` roster + `included` / `consented` state** to Supabase (`diners` & `consent_profiles`).
2. Add **auto-synced per-item dietary note** in `addToCart()` when ordering for an `Active` `Fm`/`Guest`.
3. Enable live **RLS update policies** for FSP kitchen load & ticket status transitions.