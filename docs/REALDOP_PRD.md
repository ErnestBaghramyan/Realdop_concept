# RealDop — Product Requirements Document (PRD)

**Document status:** Working product baseline  
**Version:** 1.2  
**Last updated:** 2026-12-29  
**Repository:** [ErnestBaghramyan/Realdop_concept](https://github.com/ErnestBaghramyan/Realdop_concept)  
**Live prototype:** https://ernestbaghramyan.github.io/Realdop_concept/

> This is the canonical product and UX specification for the RealDop rental website. Update this document whenever a product decision, customer journey, business rule, or implementation requirement changes. Before changing website code, check this PRD first.

---

## 1. Product overview

RealDop is a ski and snowboard equipment rental concept. The website should let customers discover rental equipment, choose either a ready-made package or build their own setup, select rental dates, see date-specific availability, configure products and quantities, review pricing, and submit a booking.

The customer experience should be straightforward while the underlying rental model correctly handles equipment relationships, product variants, inventory, dates, packages, and multiple setups in one order.

### 1.1 Product goals

1. Make it easy to find and rent ski, snowboard, clothing, and accessory equipment.
2. Support both ready-made packages and fully customizable rentals.
3. Show accurate availability for the selected rental dates while customers browse and build their order.
4. Allow one customer/order to contain multiple setups and standalone rental items.
5. Make product sizes, variants, quantities, compatibility, and pricing clear.
6. Provide a consistent journey from selection through booking review and confirmation.
7. Keep the prototype's existing visual design and working interactions stable while rental functionality is developed.

### 1.2 Current prototype status and limitations

The current website is a standalone HTML/JavaScript prototype. It contains a product catalogue, category navigation, package and individual-equipment entry points, date/calendar UI, customer details, booking review, and a demo confirmation flow.

**Important:** the current prototype is not a production rental backend. Its demo data and front-end interactions do not establish live inventory, real reservations, payment processing, or guaranteed booking confirmation. Do not represent simulated availability as real inventory availability.

---

## 2. Confirmed product decisions

These decisions are agreed and form the current baseline.

| Topic | Confirmed decision |
|---|---|
| Rental entry methods | Ready-made package or Build Your Own |
| Date selection | After choosing the rental method, before browsing packages or products |
| Date changes | Allowed later; changing dates triggers basket revalidation |
| Availability | Date-specific availability is visible during browsing and selection |
| Multiple setups | Unlimited setups within one rental order |
| Product quantity | Each selected item has its own quantity and size/variant |
| Initial pricing model | Daily rate × rental days |
| Bindings | May be included, selected separately, or offered as an upgrade depending on the product |
| Clothing | Optional add-ons; not restricted to packages |
| Accessories | Optional add-ons; may also be rented as standalone items |
| Basket | One shared rental basket for package and individual selections |
| Final availability | Recheck before booking confirmation/reservation |

---

## 3. Customer journey

### 3.1 High-level flow

1. Customer opens RealDop.
2. Customer chooses a rental method:
   - **Ready-made package**
   - **Build Your Own**
3. Customer selects a rental date or continuous date range in one calendar.
4. The system validates the date range and makes the selected period available to the package catalogue or product catalogue.
5. Customer browses packages or products with availability for the selected dates.
6. Customer selects package(s) and/or individual equipment, including variants, sizes, and quantities.
7. The shared rental basket updates after each change.
8. The system validates required components, compatibility, quantities, and availability.
9. Customer reviews the rental and calculated price.
10. The system performs a final availability check.
11. The booking is reserved/confirmed through the production booking process.

### 3.2 Date selection is early

Rental dates are selected immediately after the customer chooses the rental method and before they browse packages or products. This is intentional: availability labels should be date-specific throughout selection, rather than provisional until the end.

Use one compact calendar rather than separate pickup-date and return-date controls. The calendar opens on the current local month and year, supports month/year selection and previous/next navigation, and allows a continuous date range to be selected by dragging across dates. A single selected date represents a one-day rental (start and end are the same date). Dragging must not be the only interaction: provide a click-based range-selection fallback suitable for touch and accessibility. The selected period must be clearly highlighted and applied only after confirmation; cancelling discards unconfirmed edits. The reference image supplied on 2026-12-28 is behavioral inspiration only; use RealDop's established design system rather than copying its exact UI.

Customers may change dates later. A date change must trigger revalidation of every affected package, product variant, quantity, and basket line. If something is no longer available, clearly identify the affected item and offer a path to change or remove it.

### 3.3 Rental method: Ready-made package

1. Customer chooses Ready-made package.
2. Customer selects a rental date or date range.
3. Customer browses packages with availability for that date range.
4. Package availability is determined by all required components and the requested package quantity.
5. Customer selects a package and configures any permitted variants or optional upgrades.
6. The package is added to the shared basket as a grouped package selection.
7. Customer can add other packages, standalone products, or optional items to the same order.

A package must not be labelled fully available if any required component cannot be fulfilled for the selected dates and quantity. Optional components do not make the base package unavailable. Where possible, show which component causes the issue and offer compatible alternatives or package customization.

### 3.4 Rental method: Build Your Own

1. Customer chooses Build Your Own.
2. Customer selects pickup and return dates.
3. Customer browses the product catalogue.
4. Product cards show date-specific availability.
5. Customer selects a product and, where applicable, chooses its size/variant and quantity.
6. The system validates availability and compatibility before adding the item.
7. The item is added to the shared basket.
8. Customer continues browsing and can add required components, optional equipment, and additional setups.

The customer may build more than one setup in the same order, including different equipment types.

---

## 4. Rental basket and setup model

### 4.1 One shared basket

The basket is the central state of the rental journey. Ready-made packages and individual products must use the same basket and booking order. A customer must not have to build the same rental twice or lose selections when moving between the package and individual catalogue experiences.

The basket must persist through:
- Category and subcategory navigation.
- Scrolling and product browsing.
- Opening and closing booking or selection interfaces.
- Switching between package and individual product selection.
- Adding, removing, replacing, or editing products.
- Changing rental dates, while revalidating affected selections.

### 4.2 Multiple setups per order

One order may contain an unlimited number of setups, subject to actual inventory and business constraints. Examples include:
- Two ski setups and one snowboard setup.
- One ski setup plus standalone jackets and helmets.
- Multiple family members' equipment in one order.

The data model must not assume one setup per customer or one product per category per order.

### 4.3 Required and optional components

A setup groups related equipment and communicates which components are required, conditional, or optional. A customer must also be able to rent standalone items where the product is offered independently.

#### Snowboard setup

| Component | Rule |
|---|---|
| Snowboard | Required for a complete snowboard setup |
| Snowboard boots | Required for a complete snowboard setup |
| Bindings | Included, separately selected, or upgrade depending on the board/product configuration |
| Helmet | Optional |
| Goggles | Optional |
| Jacket and pants | Optional |
| Gloves and other accessories | Optional |

#### Ski setup

| Component | Rule |
|---|---|
| Skis | Required for a complete ski setup |
| Ski boots | Required for a complete ski setup |
| Bindings | Included, separately selected, or upgrade depending on the ski/product configuration |
| Poles | Optional or included depending on the package/product configuration; exact catalogue rules must be defined per item |
| Helmet | Optional |
| Goggles | Optional |
| Jacket and pants | Optional |
| Gloves and other accessories | Optional |

#### Clothing and accessories

Clothing and accessories are optional add-ons and may be selected independently of a ski or snowboard setup when offered as standalone rental products. Examples include jackets, pants, midlayers, helmets, goggles, and gloves.

#### Distinct boot types and setup isolation

- Snowboard boots and ski boots are separate product types and must never be represented by one generic Boots selection.
- Each snowboard setup requires its own snowboard boots; each ski setup requires its own ski boots.
- Selecting both a snowboard and skis in one order means creating two separate setups, each with its own required boot component.
- Multiple setups of the same or different types are supported. Each setup validates independently.
- Optional accessories are associated with the selected setup or added as standalone products; they do not satisfy required components in another setup.
- Standalone rental remains available for eligible products without creating a setup.

#### Product attributes and validation

Product-specific attributes must be structured and driven by catalogue configuration, not collected through one universal free-text field.

| Product type | Attribute rule |
|---|---|
| Snowboard | Board length/size required when the selected product has size variants |
| Skis | Ski length/size required when the selected product has size variants |
| Snowboard boots | Boot size required |
| Ski boots | Boot size required |
| Helmet | Size required when variants exist; otherwise customer may acknowledge that fitting is needed |
| Ski poles | Length/size required when the selected product requires a variant |
| Clothing | Size required when variants exist |
| Goggles | Optional unless the selected product configuration requires a variant |
| Customer notes | Optional; cannot replace a required structured attribute |

Height, weight, and other fitting measurements are not universally required. Collect them only when a documented product fitting rule requires them.

The product catalogue must define compatible setup types, required/optional component role, variants, required attributes, standalone eligibility, and price/quantity constraints.

#### Setup validation states

- **Incomplete:** a required component is missing.
- **Needs details:** a required size, variant, or attribute is missing.
- **Ready:** all required components and attributes are complete.

Incomplete setups may remain in the basket while browsing, but must be visibly marked and identify missing components. Any incomplete setup or missing required attribute blocks progression to final review/confirmation. Optional items and optional notes never block progression. Each setup validates independently; one incomplete setup blocks the order without changing the status of other setups. The interface must never silently add, remove, or substitute components to force completion.

### 4.4 Binding configuration

Binding behavior is product-specific. Each relevant ski or snowboard product must declare one of these configurations:

1. **Included:** compatible bindings are included in the product/package; do not charge or count them again as a separate rental line unless the customer explicitly chooses an upgrade.
2. **Separate selection required:** customer must select a compatible binding product before the setup can be considered complete.
3. **Optional upgrade:** a default binding is included, but the customer may choose a compatible upgrade with any applicable price difference.

Compatibility must be data-driven. The UI must not offer every binding for every ski or snowboard.

### 4.5 Product selection behavior

- Selecting a product adds it to the basket after required variants and quantity are provided.
- The product card changes to a selected state and exposes edit/remove behavior.
- Basket contents, count, setup progress, and estimated price update immediately.
- If a product requires a size or variant, it cannot be added as a fully configured line until that choice is made.
- If a category already has a selected item, adding another item should support multiple units/setups where valid; it must not silently overwrite the existing selection.
- The customer can edit size/variant, quantity, or product, subject to availability and compatibility.
- Removing a component must update setup completeness and price. If a required component is removed, the setup becomes incomplete rather than being silently treated as complete.

---

## 5. Availability and inventory behavior

### 5.1 Date-specific availability

Availability is calculated for the selected pickup/return period and the exact product variant and requested quantity. General inventory status is not a substitute for date-specific availability.

The interface should use clear states such as:
- **Available:** requested variant and quantity can be fulfilled for the selected dates.
- **Limited stock:** some but not all of the requested quantity can be fulfilled.
- **Unavailable:** requested variant/quantity cannot be fulfilled for the selected dates.
- **Checking:** availability request is in progress.
- **Error / unavailable to verify:** availability service failed; do not imply that the product is available.

Do not show a definitive date-specific “Available” state before dates are selected.

### 5.2 Product-level availability

Availability must be checked at the specific product variant and quantity level. For example, one ski length may be available while another length of the same model is unavailable. If the customer requests two units and only one can be supplied, the interface must show the shortfall rather than treating the full request as available.

### 5.3 Package availability

A package is available only when every required component can be fulfilled for the selected dates and requested package quantity. Optional components do not block package availability. Included components must be counted as part of the package and must not be double-counted as separate inventory or price lines.

If a required component is unavailable:
- Do not label the package fully available.
- Identify the unavailable component where possible.
- Offer compatible replacement(s), package customization, or another package.
- Recalculate package pricing according to the package's pricing rules.

### 5.4 Availability checks

Availability is not a one-time checkout action. It is checked at these points:

1. **During browsing:** product and package availability reflects the selected dates.
2. **When adding or modifying equipment:** validate the exact variant, quantity, compatibility, and date range.
3. **When dates change:** revalidate all affected basket lines and packages.
4. **Before confirmation:** perform a final authoritative check.
5. **Reservation/hold:** production flow must prevent the same inventory from being confirmed for overlapping bookings.

### 5.5 Concurrency and reservation holds

A displayed availability result can become stale if another customer books the same inventory. Production booking must use a server-side reservation/hold mechanism or equivalent atomic inventory operation during confirmation. Front-end checks alone cannot guarantee stock.

Exact hold duration, expiry behavior, and release rules remain to be specified before production booking is implemented.

---

## 6. Pricing rules

### 6.1 Initial pricing model

The initial agreed model is:

**Line rental price = daily rate × rental days × quantity**

The order total is the sum of applicable rental lines and package charges, subject to included components and any defined package pricing rules.

### 6.2 Package pricing

A ready-made package may have a package-level daily rate. Included components must not also be charged as separate lines. If the customer upgrades or changes a component, the applicable price adjustment must be explicit and visible before confirmation.

### 6.3 Price transparency

The UI should show:
- Daily rate.
- Rental duration.
- Quantity.
- Line total.
- Package price and any upgrade/add-on adjustments.
- Order subtotal and final total when all applicable charges are known.

### 6.4 Pricing details still to define

The current decision is daily rate multiplied by rental days. The following operational details are intentionally open and must be confirmed before production pricing:
- Whether pickup and return calendar dates are both counted as rental days, or how partial days are handled.
- Whether there are minimum rental periods.
- Whether taxes, deposits, damage waivers, delivery, or other fees apply.
- Whether package discounts differ from the sum of individual daily rates.
- Rounding and currency display rules.

Do not invent these rules in code. Keep calculations configurable until confirmed.

---

## 7. Product catalogue data requirements

Product rules must be represented as catalogue data, not hardcoded as one-off frontend conditions.

Recommended product fields:

| Field | Purpose |
|---|---|
| Product ID | Stable unique identifier |
| Product name | Customer-facing name |
| Category / subcategory | Catalogue navigation |
| Product type | Ski, snowboard, boot, binding, pole, clothing, accessory, package component, etc. |
| Daily rental rate | Base price per rental day |
| Variants | Sizes, lengths, models, or other selectable options |
| Variant ID | Stable identifier for each rentable variant |
| Quantity | Requested units for the selected variant |
| Inventory reference | Link to the inventory unit or stock pool |
| Binding configuration | Included, separate required, or optional upgrade |
| Compatible product/variant IDs | Compatibility rules |
| Setup role | Required, conditional, or optional |
| Package eligibility | Whether it can be included in packages |
| Package component rules | Included quantity and configuration, where applicable |
| Availability status | Derived from inventory and selected dates; not a static product label |
| Active/orderable status | Whether the product can currently be rented |

Not every field applies to every product. Use explicit null/not-applicable behavior rather than inventing values.

---

## 8. Core data model (conceptual)

The implementation should support these entities, regardless of the eventual technology stack:

- **Rental Order:** customer/order-level record, selected dates, status, totals, and all rental contents.
- **Rental Setup:** a grouped equipment configuration within an order; multiple setups are allowed.
- **Package:** predefined group of components, rules, and package price.
- **Rental Line:** an individual product/variant, quantity, rate, and selected configuration.
- **Product:** catalogue identity, category, pricing, and rental rules.
- **Product Variant:** size/length/model-specific rentable option.
- **Inventory Unit or Stock Pool:** source of availability for a variant and date range.
- **Compatibility Rule:** allowed combinations between products/variants.
- **Availability Result:** date-specific quantity/availability response; should be treated as time-sensitive.
- **Reservation/Hold:** temporary or confirmed allocation of inventory to an order.

Package contents should be represented in a way that prevents included items from being double-counted for price or inventory. A package can be represented as a grouped basket selection with component lines.

---

## 9. Rental basket and booking review UX requirements

The basket should be accessible throughout the selection process. On desktop, use a persistent summary where practical; on mobile, use a compact expandable basket.

The basket should show:
- Each setup and its selected components.
- Package grouping and included components.
- Standalone optional products.
- Product names, variants/sizes, and quantities.
- Required/optional status and setup completeness.
- Date-specific availability state.
- Daily rate, rental days, line totals, and package adjustments.
- Clear edit, replace, and remove actions.

The booking review should summarize the entire order, not only the last setup or package. A customer must be able to return to selection and make changes without losing the order.

---

## 10. Functional requirements and acceptance criteria

### FR-01 — Rental method selection
**Requirement:** Customer can choose Ready-made package or Build Your Own.  
**Acceptance:** Each method proceeds to rental date selection before package/product browsing.

### FR-02 — Date selection
**Requirement:** Customer selects one rental date or a continuous date range in one calendar before browsing.  
**Acceptance:** The calendar defaults to the current month/year; supports month/year navigation; supports drag range selection, single-date selection, and a touch-compatible click fallback; confirms or cancels changes; rejects past dates and invalid ranges; and keeps the selected period visible and editable later.

### FR-03 — Date-specific catalogue availability
**Requirement:** Package and product availability reflects selected dates.  
**Acceptance:** Availability is variant- and quantity-aware; no definitive availability is shown before dates are selected.

### FR-04 — Package selection
**Requirement:** Customer can add one or more ready-made packages.  
**Acceptance:** Package availability accounts for all required components; included items are not double-counted.

### FR-05 — Individual product selection
**Requirement:** Customer can add individual products to a rental order.  
**Acceptance:** Select, edit, and remove actions work; required variants and quantities are captured before adding.

### FR-06 — Multiple setups
**Requirement:** One order can contain unlimited setups.  
**Acceptance:** Adding another setup does not overwrite existing setups or products.

### FR-07 — Optional clothing and accessories
**Requirement:** Customer can add optional clothing/accessories to a setup or as standalone items.  
**Acceptance:** Optional items do not block completion of a core ski/snowboard setup.

### FR-08 — Binding rules
**Requirement:** Product-specific binding configurations are respected.  
**Acceptance:** Included bindings are not double-charged; separately required bindings must be selected; upgrades are compatible and priced transparently.

### FR-09 — Quantity and variants
**Requirement:** Each rental line supports its own size/variant and quantity.  
**Acceptance:** Availability is validated for the exact variant and quantity.

### FR-10 — Shared basket
**Requirement:** Package and individual product paths share one basket.  
**Acceptance:** Switching catalogue views or opening/closing booking UI does not lose the basket.

### FR-11 — Date changes
**Requirement:** Customer can change dates after selection.  
**Acceptance:** All affected lines/packages are revalidated and unavailable items are clearly identified.

### FR-12 — Pricing
**Requirement:** Initial pricing uses daily rate × rental days × quantity.  
**Acceptance:** Rates, duration, quantity, line totals, and order total are visible; unresolved fee/day-count rules are not silently assumed.

### FR-13 — Final availability and reservation
**Requirement:** Final availability is checked before confirmation.  
**Acceptance:** Production confirmation uses an authoritative server-side inventory operation and prevents conflicting reservations.

### FR-14 — Alternatives
**Requirement:** Unavailable products/components can be replaced with compatible alternatives.  
**Acceptance:** Replacement options respect product compatibility, dates, sizes/variants, quantities, and pricing.

---

## 11. Non-functional and implementation principles

1. **Single source of truth:** basket/order state must be centralized rather than duplicated across the catalogue and booking modal.
2. **Data-driven rules:** product compatibility, included components, variants, and package composition belong in data.
3. **Availability authority:** production availability and reservations must be server-side; browser state is not authoritative.
4. **No silent substitutions:** never replace a selected product or variant without customer approval.
5. **No false availability claims:** if availability cannot be verified, communicate that clearly.
6. **Preserve the working website:** make incremental changes, avoid unrelated redesigns, and test existing navigation, language switching, product filters, and booking interactions after each change.
7. **Progressive implementation:** prototype interactions with clearly marked demo data first; integrate real inventory, booking, and payments only when their backend contracts exist.
8. **Avoid premature stack decisions:** this PRD defines product behavior, not a mandated technology stack.

---

## 12. Scope boundaries

### Current product scope

- Package and individual rental entry methods.
- Early pickup/return date selection.
- Date-specific package and product availability UX.
- Multiple setups in one order.
- Product variants and quantities.
- Required/optional equipment relationships.
- Product-specific binding configuration.
- Optional clothing and accessories.
- Shared basket.
- Daily-rate pricing baseline.
- Booking review and final availability validation.

### Not yet specified / future scope

These items require separate decisions and should not be invented as part of the current implementation:
- Production inventory administration and stock receiving.
- Staff/admin workflows for managing reservations and rental returns.
- Customer accounts and saved profiles.
- Payment provider, deposits, refunds, cancellation, and no-show rules.
- Delivery/pickup logistics.
- Damage, loss, maintenance, and equipment condition workflows.
- Discounts, coupons, loyalty, and advanced package pricing.
- Exact reservation-hold duration and expiry policy.
- Detailed rental-day counting, fees, taxes, and currency policy.

---

## 13. Open questions / decisions required before production

| Area | Open question |
|---|---|
| Rental day calculation | Are both pickup and return dates charged, or is duration calculated by elapsed 24-hour periods? |
| Package pricing | Is package price always independent of component rates, or can customizations change the price? |
| Quantity and people | Should the UI optionally group setups by renter/person, or are setups sufficient for MVP? |
| Inventory granularity | Is inventory tracked by unique physical unit, size-specific stock pool, or both? |
| Holds | How long should inventory be held during checkout, and when should holds expire? |
| Booking status | Which statuses are needed (draft, pending, held, confirmed, cancelled, returned, etc.)? |
| Fees and deposits | Which additional charges, if any, apply? |
| Poles and other components | Which components are included by default for each package/product? |
| Alternatives | Should the system suggest only exact compatible alternatives or also close substitutes? |

These are open questions, not approved assumptions.

---


## 14. Additional confirmed basket and availability decisions

### 14.1 Setup labels
Custom equipment groups are labelled sequentially as **Setup 1**, **Setup 2**, and so on. Renter/person names are not required for the initial experience.

### 14.2 Multiple copies of ready-made packages
Customers may add multiple copies of the same ready-made package to one order. The requested package quantity must be checked against the inventory required by every component in that package.

Package availability must communicate quantity, not just a binary state. For example, if a customer requests three copies and only two complete sets can be fulfilled for the selected dates, the interface must explicitly show that only two copies are available and that one is unavailable. It must not imply that all three are available. Where possible, identify the limiting required component and offer a compatible alternative or a lower available quantity.

### 14.3 Incomplete custom setups
A customer may keep an incomplete custom setup in the basket while continuing to browse and add equipment. The basket must clearly show which required components are missing and mark the setup as incomplete. An incomplete setup must not be represented as ready for final booking review/confirmation until its required configuration is completed or the customer changes/removes it.

### 14.4 Date changes and unavailable basket items
When a customer changes pickup or return dates, retain all existing basket items and setups. Revalidate every affected product, variant, quantity, and package against the new date range. If availability changes, keep the affected item in the basket and visibly flag it with a warning and a clear next action (such as change quantity, choose an alternative, or remove the item). Do not silently delete or replace it.

The date picker or its surrounding date-change interface must explain that changing rental dates can affect product/package availability. This warning should be visible before the customer applies the new dates, not only after an item becomes unavailable. After the date change, show any specific affected basket items and their updated availability states.

### 14.5 Package quantity acceptance criteria
- Customer can increase the quantity of a ready-made package beyond one.
- Availability is calculated for the full requested quantity and all required package components.
- Partial availability is explicit (for example, 2 of 3 packages available), with no false all-available state.
- The customer can adjust the requested quantity or review alternatives when stock is insufficient.
- Multiple package copies remain traceable as a grouped package selection in the shared basket.


## 15. Booking navigation and confirmation UX

- Each visible booking stage must have exactly one primary forward action: rental method selection uses **Continue**, date selection uses **Confirm dates**, and package/individual gear selection uses **Continue**.
- The primary action for one stage must not remain visible in another stage. In particular, the gear-selection Continue action must not appear on the rental-method or date-selection screens.
- The back action must occupy one consistent position: the right side of the row containing the three booking progress indicators. It returns to the immediately preceding stage (gear selection → dates → rental method).
- The date picker has one primary confirmation action in the shared bottom action area; no duplicate date-confirmation button should appear inside the calendar panel.
- Confirming the demo booking replaces the booking modal entirely with one centered confirmation view. The previous booking modal, its close control, and the review screen must not remain visible behind or alongside the confirmation.
- Calendar month-navigation arrows must be visually centered within their circular controls.

## 16. Custom setup builder visual design

The custom setup builder retains the approved composition and validation behavior while presenting it as a polished, visual configurator.

- The empty state must be a designed panel with a concise explanation and distinct visual actions for **Add snowboard setup** and **Add ski setup**. Avoid unstyled explanatory text followed by floating buttons.
- Each created setup is a separate card with a clear setup number, setup type, completeness status, and a compact remove action.
- Required equipment is shown in a dedicated required-equipment area. Snowboard setups require snowboard size/length and snowboard boot size; ski setups require ski size/length and ski boot size. Required fields must be visibly marked and must remain distinct from optional equipment.
- Required size fields use consistent labelled field cards, clear units/examples, and readable spacing. Keep values when the user changes optional selections or edits another field.
- Optional equipment is presented as selectable icon tiles with visible selected/unselected states. Both setup types offer helmet and goggles; ski setups additionally offer ski poles. Icons must be accompanied by text labels and accessible button semantics; icons alone are insufficient.
- The remove action must be visually secondary and must not resemble the primary Continue action.
- The layout must remain usable on mobile: icon tiles wrap cleanly, required fields stack, and setup cards do not overflow horizontally.
- Preserve the current behavior: multiple setups coexist, labels remain sequential after removal, each setup validates independently, incomplete setups block progression, and optional equipment does not block completion.
- The empty state and setup cards must use the existing RealDop visual system (paper background, ink, orange accent, rounded cards, strong typography) rather than browser-default controls.

## 17. Change log

| Version | Date | Change |
|---|---|---|
| 1.5 | 2026-12-29 | Added visual custom setup builder requirements: designed empty state, setup cards, required-field panels, selectable optional-equipment icon tiles, accessible labels, and responsive styling. |
| 1.4 | 2026-12-29 | Defined snowboard/ski setup composition, distinct boot types, structured product attributes, independent setup validation states, and required-field blocking behavior. |
| 1.3 | 2026-12-29 | Clarified one primary action per booking stage, consistent back-navigation placement, and replacement (not stacking) of the booking modal with the final confirmation view; specified centered calendar navigation arrows. |
| 1.2 | 2026-12-28 | Replaced separate pickup/return date controls with a single calendar supporting drag range selection and one-day selection; added month/year navigation, confirmation/cancellation, and touch-accessible selection requirements. |
| 1.1 | 2026-12-28 | Confirmed Setup 1/Setup 2 labels, multiple package quantities with component-level availability, incomplete custom setups, and date-change warnings with basket-item preservation. |\n| 1.0 | 2026-12-28 | Consolidated rental journey and product decisions: early date selection, date-specific availability, shared basket, multiple setups, variants/quantities, bindings, optional clothing/accessories, and daily-rate pricing baseline. |

### Document maintenance rule

Whenever a decision changes:
1. Update the relevant section in this PRD.
2. Add an entry to the change log with date and summary.
3. Commit the PRD change to Git.
4. If website behavior is affected, update implementation only after the PRD change is clear.
5. Test the affected flow and the existing core website interactions.
