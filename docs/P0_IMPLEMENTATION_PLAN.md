# RealDop — P0 Technical Implementation Plan

**Document status:** Approved implementation baseline  
**Version:** 1.3  
**Last updated:** 2026-12-29  
**Repository:** [ErnestBaghramyan/Realdop_concept](https://github.com/ErnestBaghramyan/Realdop_concept)  
**Related documents:** [PRD](./REALDOP_PRD.md) · [Implementation Gap Analysis](./IMPLEMENTATION_GAP_ANALYSIS_V1.md)

> This document translates the approved P0 architecture into an implementation sequence. It is subordinate to the canonical PRD for product rules. Update the PRD and this plan when implementation reveals or requires a product decision. Do not treat this document as an API or production inventory contract.

---

## 1. P0 objective

Replace the current fragmented booking state with a single rental-order model and restructure the booking journey so customers choose a rental path, select dates, and then browse and add items to a persistent shared basket.

**Target journey:**

1. Choose rental method: Ready-made package or Build Your Own.
2. Select rental date or date range.
3. Browse packages and/or products.
4. Add packages, custom setups, and standalone products to one shared order.
5. Review the order and enter customer details.
6. Submit the existing demo confirmation flow.

The entry method controls the initial browsing path only. It must not prevent a customer from subsequently adding another type of selection to the same order.

## 2. Approved architecture baseline

### 2.1 Single rental-order state

The current `kind / pkg / items` variables are not sufficient as the source of truth. Replace them with one structured order object. The following is a conceptual shape, not a finalized backend schema:

```js
rentalOrder = {
  id: "local-order-id",
  entryMethod: "package", // "package" | "build"
  dates: {
    start: null,
    end: null
  },
  packages: [],
  setups: [],
  standaloneLines: [],
  customer: {
    name: "",
    phone: "",
    email: ""
  }
};
```

Implementation requirements:

- Use stable client-side IDs for order selections, setups, and product lines.
- Keep package selections grouped so package identity and package pricing are not silently converted into individual line pricing.
- A setup has a sequential display label: `Setup 1`, `Setup 2`, etc. Do not require renter/person names in P0.
- Product lines retain exact catalogue product identity, selected variant where applicable, quantity, and relevant price data.
- Support multiple package selections, multiple custom setups, and standalone rental products in the same order.
- Track the active setup explicitly when a customer adds a component to a setup.
- Keep availability state on the relevant order selection/component; do not treat a catalogue product's general state as a date-specific reservation.
- Preserve the order when changing categories, switching browsing paths, opening/closing booking UI, or editing dates.
- Do not introduce backend/API assumptions in this static prototype.

### 2.2 Core order operations

Implement state operations as discrete functions rather than mutating unrelated UI variables:

- Create order.
- Set rental entry method.
- Set or change rental dates.
- Add package and change package quantity.
- Create setup with the next sequential label.
- Add product to a selected setup.
- Add standalone product.
- Change product variant or quantity.
- Edit or remove a package, setup line, or standalone line.
- Revalidate all affected selections after a date change.
- Derive order completeness and displayed totals from the order state.

The UI must not be the source of truth. Rendering, review summaries, and totals should derive from the shared order model.


### 2.3 P0.1 state foundation contract

This section records the current source dependencies and the migration boundary for P0.1. It is an implementation contract for the static prototype, not a production API schema.

#### Current source findings

The current `index.html` contains a partially introduced `rentalOrder` object, but it is not yet authoritative:

- `rentalOrder.entryMethod` is updated by `setMode()`, while the separate `kind` variable still controls package/build branching, pricing, summaries, and validation.
- `selectPackage()` writes `pkg` and `daily` only. It does not create or update a record in `rentalOrder.packages`.
- `rentalOrder.setups` is the only selection collection currently populated by the setup builder.
- `rentalOrder.standaloneLines` is initialized but unused. The legacy `items` array is also not the active selection model.
- `rentalOrder.dates` is synchronized from the hidden `#start` and `#end` inputs by `syncOrderDates()`, but pricing and day-count logic read those DOM inputs directly.
- Customer name, phone, and email are held in the form inputs. The `rentalOrder.customer` object is initialized but is not synchronized.
- `catalogSelection` is a separate global, not part of the order. Exact catalogue-to-order integration remains P0.3 and must not be improvised during P0.1.
- `step` represents the visible details/review substep. It is presentation/navigation state, not rental-order data, and may remain separate.
- `openBooking()` currently creates a new order and clears dates every time it is called. This is incompatible with persistent order state and must be changed so opening/reopening the booking interface does not silently discard an existing in-progress order.
- Package/build visibility and selected styling are currently driven by legacy variables and DOM classes. These become render outputs derived from the order state.

#### Canonical P0.1 state shape

Keep the existing conceptual order shape and make its fields authoritative:

```js
rentalOrder = {
  id: "local-order-id",
  entryMethod: "package" | "build",
  dates: { start: null, end: null },
  packages: [],
  setups: [],
  standaloneLines: [],
  customer: { name: "", phone: "", email: "" }
};
```

P0.1 selection records:

- Package selection: stable selection ID, stable package ID, display name, quantity, and the current prototype's package price value. Keep package identity and package-level pricing together. The existing two package cards may use stable local IDs; do not invent a larger package catalogue.
- Setup: preserve the existing setup ID, sequential label, type, component values, and status. Do not change its current UI composition or validation rules in this work package.
- Standalone line: preserve the collection in the model and define the operation boundary, but do not implement catalogue product classification or catalogue handoff here; that belongs to P0.3.
- Dates and customer fields: store normalized values in `rentalOrder`; DOM controls are input/render adapters, not independent sources of truth.

The UI's existing `individual` mode maps to canonical `entryMethod: "build"`. Keep user-facing wording and existing DOM IDs/classes stable unless a minimal change is required. Do not retain a second mutable `kind` state after migration.

#### Action-to-state ownership

| User action / event | Authoritative read | State update required | UI consequence |
|---|---|---|---|
| Start a genuinely new booking | None | Create one new `rentalOrder` with empty collections, dates, and customer fields | Reset form/calendar presentation for the new order |
| Open or reopen booking for the current order | Existing `rentalOrder` | No reset | Render current order and restore current dates/customer values |
| Choose Ready-made / Build Your Own | `rentalOrder.entryMethod` | Set `entryMethod` to `package` or `build` | Render the corresponding initial browse path |
| Select a package card | Package selection collection | Add or update the selected package record; do not write to `pkg`/`daily` globals | Reflect selected package and derived estimate |
| Change package quantity (when control is introduced) | Matching package record | Update its quantity | Re-render selected quantity and derived estimate |
| Add/remove/update a setup | `rentalOrder.setups` | Mutate only the matching setup record; renumber labels after removal | Re-render setup builder and derived readiness |
| Change a setup size or optional component | Matching setup record | Update that component value | Re-render setup status and estimate |
| Edit or confirm dates | Calendar draft plus applied order dates | Draft edits stay temporary; Confirm writes both dates to `rentalOrder.dates`; Cancel leaves applied dates unchanged | Render date tiles/calendar from order dates |
| Enter customer details | `rentalOrder.customer` | Update the matching field on input and restore fields from state when reopened | Details and review screens read the order customer object |
| Calculate rental days / estimate | `rentalOrder.dates` and current selection records | No mutation | Derive values; do not read hidden inputs or legacy pricing variables |
| Build review summary | Entire `rentalOrder` | No mutation | Render from order data; no dependency on `kind`, `pkg`, `daily`, `items`, or `catalogSelection` |
| Navigate between method/date/browse/details/review | Order state plus UI stage | No order reset; stage changes only | Preserve all order data |
| Close booking modal | `rentalOrder` | No mutation | Hide modal only; retain in-progress order |
| Explicitly start over (if/when exposed) | Current order | Replace with a newly created order | Clear UI as a consequence of the new order |

#### P0.1 implementation boundaries

In scope:

1. Add explicit order creation and state-operation functions.
2. Make entry method, package selection, setups, dates, and customer details read/write through `rentalOrder`.
3. Remove duplicate mutable order state (`kind`, `pkg`, `daily`, and unused `items`) once all their active consumers are migrated.
4. Keep `step` and calendar draft/pointer state as UI-only state.
5. Make `price()`, `days()`, selected-package styling, and current review/estimate inputs derive from order state to the extent supported by the current prototype.
6. Change booking open/close behavior so modal visibility does not create or destroy an order. New-order creation must be an explicit operation.
7. Preserve current UI, translations, calendar behavior, setup builder, and navigation.

Out of scope for P0.1:

- Shared basket UI and edit/remove controls across all selection types (P0.2).
- Exact catalogue product IDs, product configuration, variants, and catalogue handoff (P0.3).
- New package composition rules, compatibility logic, availability, or inventory.
- New pricing policy or rental-day counting policy. Preserve current prototype values and provisional inclusive day counting.
- A backend, persistence across page reloads, or production reservation behavior.

#### P0.1 acceptance checks

- There is one authoritative `rentalOrder`; no parallel mutable package/build/order data remains.
- Selecting either existing package updates `rentalOrder.packages` and the displayed estimate.
- Adding, editing, and removing setups changes only the corresponding order records; multiple setups remain intact.
- Confirmed dates are stored in `rentalOrder.dates`; estimate/day-count logic reads those values.
- Customer fields update `rentalOrder.customer` and are restored from it when the modal is reopened.
- Closing and reopening the modal preserves the in-progress order; starting a new order is explicit.
- Review/estimate output is derived from the order model, not legacy globals.
- Existing method/date/browse/details/review navigation, calendar interaction, translations, catalogue browsing, and setup-builder behavior are not regressed.
- JavaScript syntax validation passes. Manual browser testing remains required and must be reported separately; syntax validation is not runtime verification.

## 3. P0.1 — Booking journey and date selection

### 3.1 Journey stages

Implement explicit booking stages:

- `method`: choose Ready-made package or Build Your Own.
- `dates`: select rental date or range.
- `browse`: browse the selected path and add items.
- `review`: inspect the complete order and enter/confirm customer details.

Customers must not browse or add rental selections until a valid date selection exists. The basket remains accessible during browsing and review.

### 3.2 Unified calendar requirement

Replace the separate pickup-date and return-date controls with one compact calendar component. The uploaded reference is a behavioral/layout inspiration only; do not copy its exact visual design. Use RealDop's established design system.

Required behavior:

- Open on the current month and year, based on the customer's current local date.
- Provide month and year selection, plus previous/next month navigation.
- Display a conventional month grid with dates outside the active month visually de-emphasized.
- Allow the customer to select a continuous date range by click-and-drag across calendar dates.
- Also allow a single-date selection for a one-day rental. In the order model, a single selected date is represented as the same start and end date.
- Clearly highlight the selected date/range and distinguish the start and end dates.
- Provide explicit Confirm and Cancel actions. Cancel must discard unconfirmed calendar edits and retain the previously applied order dates.
- Confirm applies the selection to the rental order and advances the journey when appropriate.
- Support pointer, mouse, and touch interaction; do not make drag selection the only way to select dates. A click-based start/end fallback must be available for touch and accessibility.
- Prevent invalid dates in the past. Do not invent a new rental-day counting policy; preserve the existing inclusive day-count behavior provisionally until the product policy is explicitly decided.
- A later date change must warn that availability may change, preserve every basket selection, apply the new dates only on confirmation, and then revalidate selections.
- The calendar must not claim real stock availability. In the current static prototype, show only local/demo availability states if implemented and label them honestly.

**Important design constraint:** The reference image establishes a compact single-calendar interaction, not the final RealDop styling. The calendar should use the site's existing colors, typography, spacing, and control patterns.

### 3.3 Date selection acceptance criteria

- The calendar opens on the current month/year.
- Month/year can be changed directly and via previous/next navigation.
- A continuous range can be selected by dragging.
- A single date can be confirmed as a one-day rental.
- Touch users can select a range without drag support.
- Cancel leaves the applied dates unchanged.
- Confirm applies dates and displays the chosen rental period consistently.
- Changing dates preserves packages, setups, standalone lines, quantities, and customer details.
- Date changes trigger revalidation state updates without silently deleting or replacing selections.

## 4. P0.2 — Shared basket and selection management

The basket is shared across package and custom-building paths. It must support these selection types simultaneously:

1. Ready-made package selections.
2. Custom equipment setups.
3. Standalone rental products, including clothing and accessories.

### 4.1 Package selections

- A package is one grouped selection with a package ID and quantity.
- Multiple copies of the same package are allowed.
- Availability must be assessed against requested quantity and all required package components.
- Show partial availability explicitly (for example, 2 of 3 available) and identify a limiting component where possible.
- Optional package add-ons do not block base-package availability.
- Do not silently convert a package into separately priced individual products.

### 4.2 Custom setups

Each setup is an independent group with a stable ID, sequential display label, type (snowboard or ski), component lines, structured attributes, and derived validation status.

**Snowboard setup**
- Required: one snowboard and one pair of snowboard boots.
- Optional: helmet, goggles, clothing, and explicitly compatible accessories.

**Ski setup**
- Required: one pair of skis and one pair of ski boots.
- Optional: poles (unless product/package configuration makes them required), helmet, goggles, clothing, and explicitly compatible accessories.

**Composition rules**
- Snowboard boots and ski boots are distinct product types. Never show one generic Boots item as satisfying either setup.
- A snowboard setup and a ski setup in the same order each require their own boots.
- Multiple setups of the same or different types are supported; each has its own components and status.
- Optional accessories belong to the selected setup or may be added as standalone lines. They do not satisfy required components in another setup.
- Standalone products remain valid without a setup when their product configuration permits it.

**Product attributes**
- Snowboard: board size/length when the product has size variants.
- Skis: ski size/length when the product has size variants.
- Snowboard boots: boot size required.
- Ski boots: boot size required.
- Helmet: size required when variants exist; otherwise require a fitting-needed acknowledgement.
- Poles: length/size required when configured as a mandatory variant.
- Clothing: size required when variants exist.
- Goggles and notes are optional unless a specific product configuration declares a required variant.
- Height/weight are not universal required fields. Collect only when a documented product fitting rule requires them.
- A generic notes field cannot replace a structured required attribute.

A product configuration must define its compatible setup types, component role (required/optional/standalone), variants, required attributes, standalone eligibility, and price/quantity constraints.

### 4.3 Standalone products

- Products such as helmets, goggles, clothing, and accessories can be added as standalone rental lines where the catalogue supports them.
- Catalogue selection must preserve the exact product identity. No generic fallback mapping.
- Clothing/accessory selection must create a real basket line rather than only showing a toast.
- Product line quantity and variant must be retained.

### 4.4 Basket acceptance criteria

- A customer can add more than one package and more than one copy of a package.
- A customer can create multiple custom setups.
- A customer can add standalone products alongside packages and setups.
- A customer can edit quantity/variant and remove individual selections.
- Incomplete setups remain visible and identify missing required components.
- Basket contents survive category navigation and booking UI open/close.
- Date changes preserve basket contents and expose revalidation results.
- Review summary and totals reflect all selection types without double-counting package components.

## 5. P0.3 — Catalogue-to-basket integration

Replace the current generic `chooseCatalogProduct(category, name)` handoff with an exact-product selection flow.

Requirements:

- Pass a stable catalogue product identifier and exact product name into the selection flow.
- Preserve the selected product through the add-to-basket action.
- Ask or infer from the customer's explicit action whether the product belongs in a custom setup or is a standalone item; do not silently classify ambiguous products.
- Capture variant/size and quantity when relevant.
- Use the product configuration data to determine whether a product is a setup component or standalone-eligible.
- Clothing and accessory products must be addable as standalone lines when configured as such.
- Do not fabricate product variants, stock counts, compatibility, or rental prices when the catalogue data does not provide them.

## 6. State derivation and validation

The interface should derive the following from rentalOrder:

- Whether dates are valid and confirmed.
- Whether the order has any selections.
- Whether each package/setup/standalone line is complete.
- Which required setup components or attributes are missing.
- Which selections need availability revalidation after a date change.
- Whether the order can proceed to review/confirmation.
- The displayed order summary and estimated total.

Setup statuses:
- Incomplete: a required component is missing.
- Needs details: a required size/variant/attribute is missing.
- Ready: all required components and attributes are complete.

Validation rules:
1. Snowboard setup requires snowboard + snowboard boots.
2. Ski setup requires skis + ski boots.
3. Required variants/attributes block final review until supplied.
4. Optional components and notes never block progression.
5. Incomplete setups may remain while browsing but must display missing items and a direct completion action.
6. Each setup validates independently; any blocking issue prevents order review/confirmation.
7. Standalone products follow their own product-level required-attribute rules.
8. Never silently add, remove, or substitute a component to make a setup appear complete.
9. Final review groups components under their setup and displays selected variants, quantities, and unresolved issues.

For the static prototype, validation is client-side and based only on demo data. Do not simulate a real inventory hold or confirmed reservation.

## 7. Implementation sequence

Implement in small, reviewable commits, in this order:

| Step | Scope | Deliverable |
|---|---|---|
| 1 | State foundation | Shared rental-order model and state operations |
| 2 | Journey structure | Method → dates → browse → review stages |
| 3 | Calendar | Unified single-calendar date/range selection |
| 4 | Basket foundation | Shared basket rendering and selection operations |
| 5 | Packages | Grouped package selections and quantity |
| 6 | Setups | Multiple sequentially labelled custom setups and completeness |
| 7 | Standalone products | Standalone lines for supported products |
| 8 | Catalogue integration | Exact product identity, variant, and quantity handoff |
| 9 | Review and validation | Derived summary, completeness checks, and demo confirmation gating |
| 10 | Regression | Run the acceptance and regression checklist |

Do not combine the entire booking rewrite into one unreviewable change. Keep each step testable and commit coherent increments.

## 8. Acceptance and regression checklist

### Booking journey
- Cannot browse before selecting a rental method and confirming valid dates.
- Method choice correctly determines the initial browsing path.
- Customer can add other selection types later without losing the order.

### Calendar
- Current month/year default.
- Month/year selectors and navigation work.
- Drag range, single date, and touch-compatible range selection work.
- Confirm and Cancel behave correctly.
- Date changes preserve all basket contents and trigger revalidation.

### Basket and catalogue
- Multiple packages, multiple setups, and standalone products coexist.
- Package quantity and product quantity are retained.
- Exact catalogue product identity reaches the basket.
- Clothing/accessories can be added as configured standalone products.
- Incomplete setups are visible and block final confirmation.
- Removing/editing one line does not corrupt other selections.

### Regression
- Language switching and translations.
- Catalogue category/subcategory filters.
- Product browsing and images.
- Existing navigation and buttons.
- Booking UI open/close and reopening.
- Desktop and mobile layouts.
- No JavaScript syntax errors.
- Manual browser testing of the full customer journey after each meaningful implementation milestone.

Source inspection or JavaScript syntax checks alone do not count as browser regression testing. Do not claim runtime or deployment success without performing and verifying those tests.

## 9. Explicit P0 exclusions

P0 does not implement:

- Real inventory management or live stock synchronization.
- Server-side availability checks or reservation holds.
- Payment processing.
- Production booking persistence or customer accounts.
- Advanced equipment compatibility engine beyond already specified deterministic product configuration.
- Final rental-day counting, deposits, fees, or pricing policy where still unresolved.
- Automated alternative-product recommendations.
- Route, delivery, or operational management.

The current prototype must continue to state honestly that demo confirmation is not a real reservation or payment.

## 10. Dependencies and implementation guardrails

- The canonical PRD remains the source of truth for product behavior.
- The implementation gap analysis is a source-inspection baseline, not a runtime test report.
- The date-picker reference supplied on 2026-12-28 must be used as a behavioral reference before calendar implementation; its exact styling is not binding.
- Before implementation, fetch the latest `index.html` and current GitHub blob SHA. Do not overwrite newer changes using stale content.
- Preserve the existing catalogue, language switching, navigation, and visual identity while replacing booking behavior.
- Do not introduce a backend stack or production API contract as part of this static prototype work.
- Update the PRD when a new product rule is decided; update this plan when sequencing or technical scope changes.

---

## 11. Custom setup builder UI implementation

The current setup state model and validation rules remain unchanged. The UI implementation should replace the plain text form presentation with the following structure:

1. **Empty state:** a visually composed introduction panel with short guidance and two prominent, distinct setup actions (snowboard and ski), each with a simple line icon.
2. **Setup card:** one card per setup, containing its sequential label, type, Ready/Needs details status, and a compact secondary remove control.
3. **Required equipment:** two clearly labelled field panels per setup: board/skis size or length, and the corresponding boot size. Both are required and visually marked as such.
4. **Optional equipment:** icon tiles with both icon and text label, implemented as accessible toggle buttons/checkboxes with clear selected states. Helmet and goggles are available for both setup types; ski poles are available only for ski setups.
5. **Responsive behavior:** required fields stack on narrow screens; optional tiles wrap; buttons and controls retain comfortable touch targets.

Implementation guardrails:
- Do not change the underlying setup object, validation conditions, pricing calculation, or booking stage transitions as part of this visual pass.
- Preserve field values and selections on every rerender.
- Keep optional equipment genuinely optional; it must not affect setup readiness.
- Keep the existing multiple-setup add/remove and sequential renumbering behavior.
- Use inline SVG line icons or existing local assets; do not add an external icon dependency.
- Test empty state, adding each setup type, mixed/multiple setups, toggling every optional component, removing a middle setup, required-field validation, and mobile layout.

## Change log

| Version | Date | Changes |
|---|---|---|
| 1.0 | 2026-12-28 | Initial approved P0 architecture, shared rental-order model, booking journey, unified calendar behavior, basket requirements, catalogue integration, implementation sequence, acceptance tests, and exclusions. |
| 1.1 | 2026-12-29 | Defined snowboard/ski setup composition, distinct boot types, optional components, product attributes, setup status, and blocking validation rules. |
| 1.2 | 2026-12-29 | Added visual setup-builder implementation requirements while explicitly preserving setup state, composition, validation, pricing, and navigation behavior. |
