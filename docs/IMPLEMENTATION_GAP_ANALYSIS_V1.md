# RealDop — Implementation Gap Analysis
## Booking Flow vs PRD v1.0

**Document status:** Inspection baseline  
**Analysis date:** 2026-12-28  
**PRD reviewed:** `docs/REALDOP_PRD.md` — v1.0  
**Implementation reviewed:** `index.html` on `main`  
**Inspected implementation blob:** `dddb8400dce0b30f83cb0bccddc402ed19ba100c`  
**Scope:** Existing customer-facing rental booking journey and catalogue-to-booking handoff.

> This document records what is present in the inspected source code, what is only partially represented, and what is absent compared with PRD v1.0. It is not a claim that the website has been tested in a live browser. Source inspection cannot confirm visual behavior, browser runtime behavior, or deployment state.

---

## 1. Executive summary

The current prototype contains a useful visual booking shell and a simple demo flow:
- Open a booking modal.
- Choose one of two predefined packages or a small list of individual equipment cards.
- Choose pickup and return dates.
- Enter customer contact details.
- Review a summary.
- Complete a demo confirmation that explicitly states no real reservation or payment occurred.

However, the current booking implementation is materially simpler than PRD v1.0. It does **not** yet implement the agreed rental model.

### Overall assessment

| Capability | Assessment |
|---|---|
| Booking modal and step navigation | Present |
| Package vs individual entry choice | Partial |
| Date picker | Present, but positioned too late in the flow |
| Early date selection before browsing | Missing |
| Product catalogue selection handoff | Partial / broken mapping to actual product selection |
| Shared rental basket | Missing |
| Multiple setups and multiple package lines | Missing |
| Product variants and per-line quantities | Missing |
| Required/optional component logic | Missing |
| Binding compatibility/configuration | Missing |
| Standalone clothing/accessory basket items | Missing |
| Date-specific inventory availability | Missing |
| Package availability from required components | Missing |
| Date-change basket revalidation | Missing |
| Daily rate × days × quantity pricing | Partial; quantity absent and current day-count rule is hardcoded |
| Customer details and review | Present, but summary is incomplete |
| Final authoritative inventory check / reservation | Missing by design; prototype explicitly demo-only |
| Production payment | Missing by design |

**Conclusion:** Keep the current modal as a visual starting point, but do not extend its current `kind/pkg/items` state model into the full rental system. The booking state and selection flow should be redesigned around a shared order/basket model before adding more selection features.

---

## 2. What the current code actually does

### 2.1 Entry points

The site opens the booking modal from the header and hero booking buttons. The public product catalogue also has a Select action.

The product catalogue is a reference library: its displayed price says “to be confirmed”, and the page states that model names are references rather than confirmed rental stock. This is consistent with the PRD's warning not to treat the catalogue as live inventory.

### 2.2 Current modal flow

The modal contains three numbered steps:
1. Gear and dates.
2. Customer details.
3. Booking review.

Step 1 currently displays:
- A toggle between Ready-made packages and Choose individual gear.
- Two package cards: Snowboard Full Ride and Ski Full Ride.
- Four individual equipment cards: Snowboard, Ski set, Boots, Helmet + goggles.
- Pickup and return date tiles with a calendar.
- One free-text “Sizes / notes (optional)” field.
- A total estimate and Continue action.

Step 2 collects full name, phone, and optional email.

Step 3 displays a compact summary and a Confirm demo booking action. The completion screen states that no real reservation or payment was made.

### 2.3 Current state and calculation model

The booking script stores a single `kind`, a single selected `pkg`, one package `daily` rate, and an array of simple `items` containing name and price pairs.

This is not an order/basket model:
- There is one package variable, not a collection of package selections.
- Individual items are simple name/price pairs without stable product IDs, variants, quantities, or setup grouping.
- There is no package component structure.
- There are no compatibility rules.
- There is no inventory or availability data.
- The free-text size field is not connected to individual product variants.

The current day calculation counts both the pickup and return dates as rental days, with a minimum of one day. This is an implementation fact, **not an approved business rule**. PRD v1.0 explicitly leaves the rental-day counting policy open.

### 2.4 Catalogue-to-booking handoff

The catalogue's Select button calls `chooseCatalogProduct(category, name)`.

Current behavior in source:
- The selected catalogue name is written to a single `catalogSelection` variable.
- Clothing categories show a toast saying rental options and pricing will be confirmed; they are not added to the booking state.
- Other categories open the modal in individual mode.
- Only a small hardcoded mapping translates specific catalogue product names into the generic booking-card names (for example, selected model names map to Snowboard, Ski set, or Helmet + goggles).
- Other product names fall through as generic item labels with a default price fallback, rather than creating a fully configured catalogue product line.
- The catalogue product's exact variant, quantity, stock, and compatibility are not captured.
- The handoff does not create a durable multi-line basket.

This is a high-priority gap because the customer can click Select on the catalogue, but the selected real catalogue product is not reliably represented as an order line.

---

## 3. Detailed requirements traceability

Status definitions:
- **Implemented:** source contains the behavior at the level required by the current prototype requirement.
- **Partial:** some UI or simplified behavior exists, but important PRD rules are absent.
- **Missing:** no supporting implementation was found in the inspected source.
- **Out of prototype scope:** intentionally not expected from a static front-end demo, but required before production.

| PRD requirement | Status | Evidence / gap |
|---|---|---|
| FR-01 Rental method selection | Partial | Package/individual toggle exists inside the modal. It does not lead to date selection immediately; selection cards appear first. |
| FR-02 Date selection | Partial | Calendar and date validation exist. Dates are selected after package/item choices, not before browsing. |
| FR-03 Date-specific catalogue availability | Missing | Catalogue has reference products and “price to be confirmed”; no availability service, inventory, date/variant/quantity query, or availability state. |
| FR-04 Package selection | Partial | Two predefined package cards and one selected-package variable exist. No package composition, quantity, required-component availability, or multiple package lines. |
| FR-05 Individual product selection | Partial | Four generic booking cards can be toggled. Catalogue Select handoff is incomplete and doesn't create a real product-specific line. No variant selection or robust edit/remove. |
| FR-06 Multiple setups | Missing | No setup entity or grouping. State represents one package or a flat list of generic items. |
| FR-07 Optional clothing/accessories | Missing | Catalogue clothing only triggers a toast. No clothing/accessory rental line can be added to a shared basket. |
| FR-08 Binding rules | Missing | No binding configuration, required/included/upgrade rules, or compatibility validation. |
| FR-09 Quantity and variants | Missing | One free-text size/notes input only. No structured variant selector or per-line quantity. |
| FR-10 Shared basket | Missing | `pkg` and `items` are separate mode-specific state. Switching modes resets package defaults; there is no shared basket across paths. |
| FR-11 Date changes | Partial | Dates can be changed and total is recalculated. No selected-line revalidation or unavailable-item handling. |
| FR-12 Pricing | Partial | Daily rate × calculated days is implemented for a single package or sum of selected generic items. No quantity multiplier, package component rules, line totals, or approved day-count policy. |
| FR-13 Final availability and reservation | Out of prototype scope / Missing | Review text and completion screen explicitly say demo only; no final stock check, hold, reservation, or payment integration. |
| FR-14 Alternatives | Missing | No alternative suggestions or compatibility-aware replacement flow. |

---

## 4. Gap analysis by customer journey stage

### Stage A — Choose rental method

**Current:** The customer opens the modal and sees the rental method toggle and selection cards.

**PRD target:** Choose Ready-made package or Build Your Own first, then select dates before browsing.

**Gap:** The current modal combines method choice and product/package selection in the same step. It does not enforce the intended journey order.

**Required change:** Introduce a clear first state for rental method selection. On selection, proceed to the date-selection state.

### Stage B — Select pickup and return dates

**Current:** Date tiles/calendar are in the same first step, below the package and individual item cards.

**PRD target:** Dates must be selected before package/product browsing. Dates remain visible and editable later.

**Gap:** Dates are not a prerequisite for browsing or selecting equipment. The catalogue Select action can open the modal without any selected date range.

**Required change:** Make valid pickup and return dates a gate before entering either package browsing or product browsing. Preserve dates in shared rental state.

### Stage C — Browse and select packages/products

**Current:** Two package choices and four generic individual cards exist in the modal. The public catalogue has a larger reference library, but its Select action does not map every catalogue product into a correct booking line.

**PRD target:** Browse date-aware products and packages; select exact product, variant, and quantity.

**Gaps:**
- No real product identity in booking lines.
- No structured size/length variants.
- No quantity per line.
- No ability to add multiple instances of the same product variant as distinct lines where needed.
- No product-specific configuration.
- No availability status.
- No shared basket state.

**Required change:** Create a normalized selection model using stable product and variant IDs. A selection should represent the exact product/variant, quantity, rental dates, and any configuration.

### Stage D — Build a complete setup

**Current:** The individual cards can be toggled independently. The UI does not distinguish required and optional components.

**PRD target:** Setup grouping and validation for ski and snowboard equipment, with product-specific binding rules and optional extras.

**Gaps:**
- No setup groups.
- No required-component validation.
- No included/separate/upgrade binding behavior.
- No ski pole inclusion rules.
- No compatibility data.
- No incomplete-setup state.

**Required change:** Add setup groups and data-driven component rules. Do not hardcode one universal equipment combination into the UI.

### Stage E — Shared basket

**Current:** The state model is one package selection or a list of generic items. The two paths do not feed a common order object.

**PRD target:** One shared basket for packages, custom setups, and standalone optional products. Multiple setups are allowed.

**Gap:** This is the central architectural gap. Current state cannot represent the approved order model.

**Required change:** Replace the separate package/items selection model with a single rental order/basket containing multiple grouped selections and rental lines.

### Stage F — Availability and date changes

**Current:** The calendar validates that dates are not in the past and return is not earlier than pickup. No availability data is consulted.

**PRD target:** Availability is date-, variant-, and quantity-specific; date changes revalidate all basket lines and package components.

**Gap:** No inventory model, API, date-based availability state, or revalidation process.

**Required change:** For a front-end prototype, use clearly labelled mock availability data and a deterministic availability interface. For production, connect that interface to an authoritative backend. Never show demo stock as live confirmed inventory.

### Stage G — Pricing

**Current:** Package rate or sum of generic item rates is multiplied by the calculated day count. The current day count includes both start and end dates.

**PRD target:** Daily rate × rental days × quantity, with package inclusions and upgrades handled correctly.

**Gaps:**
- Quantity is not supported.
- No line-level pricing.
- No grouped package pricing rules.
- No included component exclusion from separate charges.
- No upgrade adjustment.
- Day-count policy is not yet approved.

**Required change:** Build pricing as a calculation over basket lines and package rules. Keep the day-count policy configurable until a product decision is made.

### Stage H — Customer details, review, and confirmation

**Current:** Name and phone are required; email is optional. Review summary is generated from the current simple state. Confirmation is explicitly a demo completion.

**PRD target:** Review the entire order, all setups and lines, variants, quantities, availability, and full price; then perform final availability check and reservation.

**Gaps:**
- Summary only shows a compact text description rather than all configured order lines.
- Does not show each variant/quantity/line total.
- Does not show setup completeness.
- Does not show availability status.
- No authoritative final check or reservation.
- No payment/booking backend.

**Required change:** Rebuild review from the shared basket object. Keep the current demo confirmation clearly labelled as a simulation until backend booking is implemented.

---

## 5. Recommended target architecture for the front-end prototype

The next implementation should establish the correct state model before expanding UI behavior.

### 5.1 One rental order state

Conceptual shape (illustrative, not a final API contract):

```js
rentalOrder = {
  rentalMethod: "package" | "build",
  pickupDate: "YYYY-MM-DD",
  returnDate: "YYYY-MM-DD",
  setups: [
    {
      setupId: "stable-id",
      type: "ski" | "snowboard",
      source: "package" | "custom",
      packageId: null,
      lines: [
        {
          productId: "stable-product-id",
          variantId: "stable-variant-id",
          quantity: 1,
          role: "required" | "optional",
          configuration: {}
        }
      ]
    }
  ],
  standaloneLines: [],
  customer: {
    name: "",
    phone: "",
    email: ""
  }
};
```

This is a conceptual shape to guide implementation, not a requirement to use these exact property names. A package should retain its identity and package pricing while its component selections are represented clearly enough to validate inventory and avoid double counting.

### 5.2 Catalogue data separate from basket state

Product catalogue data should define product identity, category, variants, daily rates, binding configuration, compatibility, setup role, and package eligibility.

The basket should store the customer's selected product/variant and quantity, not mutate the underlying catalogue records.

### 5.3 Availability interface

The UI should call one availability abstraction with:
- Pickup and return dates.
- Product/variant identifiers.
- Requested quantities.
- Package component requirements, where applicable.

For the prototype, the response can come from mock data. For production, it must come from a server-side inventory service. The UI should support Available, Limited stock, Unavailable, Checking, and Error states from the beginning.

### 5.4 Pricing interface

Calculate the estimate from the basket:
- Rental days.
- Product/variant daily rates.
- Quantity.
- Package pricing and included components.
- Explicit upgrade/add-on adjustments.

Keep unresolved day-count and fee decisions configurable rather than embedding assumptions in multiple UI functions.

---

## 6. Recommended implementation order

The order below minimizes rework. Do not start by polishing the current Select button or adding more hardcoded product cards; first correct the flow and state foundation.

| Priority | Work package | Scope | Depends on |
|---|---|---|---|
| P0 | Booking journey restructure | Method selection → dates → browse selection; date state preserved | None |
| P0 | Shared rental order/basket model | Multiple setups, package groups, standalone lines, variants, quantities | None |
| P0 | Catalogue-to-basket integration | Select exact product; add/edit/remove; no generic fallback product mapping | Basket model |
| P1 | Setup and component rules | Required/optional items, bindings, poles, compatibility, incomplete setup state | Basket + catalogue data |
| P1 | Pricing engine | Daily rate × days × quantity; package inclusions and upgrades | Basket + product data |
| P1 | Mock availability engine | Date/variant/quantity-aware prototype states and date-change revalidation | Basket + product data |
| P1 | Basket and booking review UI | Full order summary, edit/remove, desktop/mobile basket access | Basket + pricing |
| P2 | Production availability and reservation | Server-side stock check, atomic hold/reservation, expiry/release | Backend and inventory design |
| P2 | Production booking/payment | Persist order, confirmation workflow, payment integration | Booking backend and business policies |

P0 means the prototype's structural foundation. P1 means functional product behavior on mock data. P2 means backend-dependent production capabilities.

---

## 7. Acceptance test scenarios for the next implementation

These are the minimum scenarios to test after the relevant features are implemented.

1. **Entry order:** Customer cannot browse packages/products until both rental dates are selected.
2. **Date persistence:** Customer changes catalogue category or switches package/custom browsing without losing dates or basket contents.
3. **Catalogue identity:** Selecting a catalogue product adds that exact product, not a generic substitute.
4. **Variant required:** A product requiring a size/length cannot be added until a valid variant is chosen.
5. **Quantity:** Customer can request multiple units and sees the correct line total and availability response.
6. **Multiple setups:** Customer can add two ski setups and one snowboard setup without overwriting any existing selection.
7. **Standalone accessory:** Customer can add a helmet or clothing item without creating a ski/snowboard setup.
8. **Required components:** Removing a required boot/board/ski component marks the setup incomplete.
9. **Binding included:** Included bindings are not charged or counted twice.
10. **Binding required:** A product requiring separate bindings cannot be treated as a complete setup until a compatible binding is selected.
11. **Package availability:** A package with one unavailable required component is not shown as fully available.
12. **Optional component:** An unavailable optional add-on does not make the base package unavailable.
13. **Date change:** Changing dates rechecks all basket lines and visibly flags affected selections.
14. **Pricing:** Line total uses daily rate × rental days × quantity; package inclusions are not double-charged.
15. **Review completeness:** Review shows all setups, standalone items, variants, quantities, availability states, and totals.
16. **Demo honesty:** Prototype confirmation clearly states that no real inventory was reserved and no payment was taken.

---

## 8. Risks and implementation cautions

1. **Do not build the full rental system on the current `items` array.** It cannot represent the approved model without becoming fragile.
2. **Do not treat catalogue reference images/models as rental inventory.** The current page itself says model availability and pricing are not confirmed.
3. **Do not claim real availability from front-end mock data.** The production source of truth must be server-side.
4. **Do not silently substitute products.** Catalogue selection must preserve the exact selected product and ask before replacing it.
5. **Do not hardcode the current inclusive date count as policy.** It is only what the current prototype calculates.
6. **Do not remove working site behavior while restructuring booking.** Re-test category filters, language switching, catalogue browsing, modal open/close, and responsive layout.
7. **Do not introduce payment or reservation claims into the prototype.** Keep demo confirmation messaging explicit until backend capabilities exist.

---

## 9. Original immediate next step (resolved)

Before implementing the P0 work packages, agree the implementation-level decisions that PRD v1.0 intentionally leaves open. In particular:
- Whether the first prototype basket needs renter/person labels for each setup, or whether setup groups alone are sufficient.
- Whether package selection can include multiple copies of the same package in one order.
- Whether a custom setup can remain incomplete in the basket while the customer continues browsing.
- Whether changing dates should preserve unavailable lines as flagged items, or require the customer to remove/replace them before continuing.

These questions were resolved on 2026-12-28. See Section 11 for the confirmed decisions.

---


## 11. Resolved implementation decisions

The four open questions in the original gap analysis are now resolved and are confirmed requirements for the next implementation.

1. **Setup labels:** Use sequential labels **Setup 1**, **Setup 2**, etc. No renter/person name field is required for the initial implementation.
2. **Multiple copies of a package:** Allow multiple copies of the same ready-made package in one order. Availability must be calculated against the requested quantity and every required component. Show partial availability explicitly (for example, 2 of 3 packages available) and identify the limiting component where possible. Never show the full requested quantity as available when it is not.
3. **Incomplete custom setups:** Allow incomplete setups to remain in the basket while the customer continues browsing. Clearly show missing required components and incomplete status. Block progression to final booking confirmation while required setup components remain unresolved.
4. **Date-change behavior:** Preserve all basket items when dates change. Revalidate them against the new dates and retain any now-unavailable items with a visible warning and actions to adjust quantity, replace, or remove. Add a clear advance notice in the date picker/date-change interface that availability may change when dates are changed.

### Required date-picker design reference

Before implementing or redesigning the booking date-picker experience, ask the user to share the date-picker reference they found. Treat it as a required design input; do not finalize the date-picker design before reviewing it.


## 10. Change log

| Version | Date | Change |
|---|---|---|
| 1.1 | 2026-12-28 | Resolved the four implementation decisions and recorded package quantity availability, incomplete setup handling, date-change warnings, and the date-picker design-reference reminder. |\n| 1.0 | 2026-12-28 | Initial source inspection of booking flow against PRD v1.0. Recorded current behavior, requirement status, architectural gaps, implementation order, and acceptance scenarios. |
