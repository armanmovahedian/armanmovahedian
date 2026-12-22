# Project portfolio | Arman Movahedian

[فارسی](PORTFOLIO.fa.md) · [Profile](README.md)

I focus on commerce systems that connect the customer experience to the day-to-day work behind an online store. My work spans product design, WordPress and WooCommerce development, operational tooling, integrations and reporting. Project descriptions below distinguish production work from prototypes and future ideas.

## Project map

| Area | Project | Delivery status |
| --- | --- | --- |
| Fulfillment | Smart Store Shipping | Production release; next iteration in development |
| Identity | WooCommerce Customer Access | Core rollout; unified access prototype |
| Customer experience | Checkout Experience | Production |
| Store operations | Order Operations Toolkit | Production with iterative refinements |
| Internal platform | Commerce Operations & Analytics | Selected production modules; other modules in development |
| Support | Customer Support Portal | Pilot |
| Finance | Standalone Accounting Workbook | Completed deliverable |
| Growth | Storefront Campaign & UX Toolkit | Production |
| Product exploration | Roadmap | Planned or experimental |

**How to read the status:** Production means a released implementation was deployed or observed in a live workflow. Pilot or experimental means a prototype or limited test exists but wider release is not established. Planned is a design direction, not a delivered feature. Qualitative impacts describe the workflow each solution addresses; no unverified sales, conversion or performance metrics are claimed.

<a id="smart-store-shipping"></a>
## 01 · Smart Store Shipping

**Problem.** A nationwide store often sells items from multiple fulfillment origins. One flat shipping option cannot accurately express carrier choices, dispatch lead times, payment responsibility and local service availability.

**Solution.** A dedicated WooCommerce plugin that translates product-level fulfillment rules and cart context into customer-facing shipping options.

- Multiple types of fulfillment origin and a configurable rule engine.
- City-aware, carrier-specific and payment-specific delivery options.
- Working-day calculations, cutoffs and approximate dispatch promises.
- Mixed-cart handling and safeguards when origin information is unavailable.
- Staff-facing configuration, catalog review and warnings for items requiring a shipping rule.
- Checkout display refinements, validation and compatibility checks.

**Engineering.** PHP, WooCommerce shipping lifecycle, server-side rule evaluation, versioned plugin packaging and isolated regression fixtures.

**Impact.** Makes the shipping quote easier for customers to understand and provides a more structured basis for fulfillment decisions. A production release was deployed across three storefronts. Changes to source-priority logic and official courier integrations continue as separate, staged work; they are not represented as fully live.

**Status:** Production release; next iteration in development.

<a id="customer-access"></a>
## 02 · WooCommerce Customer Access

**Problem.** Customers should be able to enter a commerce session quickly without entering the same information repeatedly or losing the intended checkout destination.

**Solution.** A mobile-first verification and sign-in experience for WooCommerce.

- Compact code-entry interface and phone-number normalization.
- Persian numeral support, keyboard/autofill handling and automatic form submission.
- Checkout-aware redirects and existing customer session compatibility.
- Dedicated verification message templates and delivery testing.
- Exploration of a unified login and registration entry point for phone, email and social sign-in.

**Engineering.** PHP, WooCommerce session handling, WordPress authentication, JavaScript and transactional messaging integrations.

**Impact.** Core verification interface improvements reached production. Unified cross-entry identity behavior is a separate prototype; complete rollout and end-to-end account linking are not claimed.

**Status:** Core rollout; unified access prototype.

<a id="checkout-experience"></a>
## 03 · Checkout Experience

**Problem.** Address forms and inconsistent checkout interactions can increase friction and make fulfillment information harder to use.

**Solution.** Responsive checkout customization for Persian-speaking customers.

- Reordered address inputs and a mobile-friendly address layout.
- Searchable selections for supported locations.
- Postal-code requirements that follow the selected delivery method.
- Optional-field handling, clearer coupon interaction and improved visual consistency.
- Adaptation to the store's existing theme and WooCommerce behavior.

**Engineering.** WooCommerce checkout hooks, PHP, JavaScript, responsive CSS and RTL interface design.

**Impact.** A cleaner checkout form and more structured shipping information without replacing the commerce platform.

**Status:** Production.

<a id="order-operations"></a>
## 04 · Order Operations Toolkit

**Problem.** Operators need to review payment, customer notes and fulfillment information repeatedly. Standard administration screens are not always optimized for a store's packing and dispatch workflow.

**Solution.** A collection of focused, maintainable WooCommerce administration extensions.

- Order-list and order-preview customizations with context-appropriate information.
- Copy actions for fulfillment information and product details.
- Quick access to update, print packing labels and generate invoices.
- Customer notes and ordered-quantity emphasis for packing accuracy.
- Reorderable administration controls and compact sidebar layout.
- Role-aware visibility for operational and financial information.
- Tracking-related actions integrated with the order workflow.

**Engineering.** PHP, WooCommerce order APIs, WordPress hooks, JavaScript, CSS, administration screens and compatibility-aware testing.

**Impact.** Brings frequently used operational actions directly into the order review workflow. Iterations improve usability and account for differences between store configurations; universal behavior across all edge cases is not assumed.

**Status:** Production with iterative refinements.

<a id="commerce-operations"></a>
## 05 · Commerce Operations & Analytics

**Problem.** Coordinating multiple storefronts requires useful context about catalog health, inventory, fulfillment, financial information and website performance.

**Solution.** Internal commerce operations and reporting work within a Laravel-based platform.

### Operational reporting and reconciliation

- Finance-oriented summaries and separation of order revenue, expected settlement and observed payments.
- Fee-aware net settlement views for authorized staff.
- Date-range and storefront-specific views, with attention to the distinction between expected and confirmed values.

### Inventory and catalog operations

- Cross-store catalog review and stock-aware reports.
- Source/fulfillment data quality audits, identification of missing and ambiguous classifications, and prioritized review queues.
- Product availability, duplicate handling, and ideas for reliable catalog synchronization.

### SEO and performance intelligence

- Store-level coverage reporting and indexing status interpretation.
- Differentiation between submitted and confirmed indexing states.
- Distinction between lab measurements and field performance data.
- Recheck, prioritization and coverage reporting concepts for large catalogs.

**Engineering.** Laravel, Filament, PHP, relational data modeling, REST integrations, admin dashboards and reporting workflows.

**Impact.** Organizes operational information into reviewable workflows rather than scattered exports and disconnected views. Selected reporting and interface changes were deployed; broader reconciliation, synchronization and intelligence capabilities remain under development or exploration. No accounting or SEO result is claimed beyond the verified scope.

**Status:** Selected production modules; continuing development.

<a id="customer-support"></a>
## 06 · Customer Support Portal

**Problem.** Support requests need a structured route to the right operator, with clear customer communication and appropriate access controls.

**Solution.** A customer-facing support portal linked to a staff-facing workflow.

- Topic-based customer guidance and request submission.
- Request history and operator review concepts.
- Role-restricted access to customer records and attachments.
- Store-context-aware request handling and multilingual administration concepts.
- A foundation for later communication integrations and service-quality analysis.

**Engineering.** Laravel, Filament, WordPress integration, authentication and authorization, UI design.

**Impact.** Organizes common support paths and establishes a foundation for a more consistent service workflow. Limited synthetic and storefront checks were performed; a comprehensive production support rollout is not claimed.

**Status:** Pilot.

<a id="accounting-workbook"></a>
## 07 · Standalone Accounting Workbook

**Problem.** A small e-commerce operation needs to understand orders, purchase costs, payment fees, expenses, deposits and settlement without requiring a separate accounting application.

**Solution.** A standalone spreadsheet with structured manual-entry tables and automated calculation.

- Order, expense, payout and reconciliation worksheets.
- Fee-aware settlement calculations and separation of estimated and observed payment data.
- Payment and cancellation status handling.
- Adjacent Gregorian and Solar Hijri dates, consistent currency denomination and an RTL layout.
- Input instructions and tested calculation scenarios.

**Engineering.** Excel-compatible workbook design, formulas, data validation and scenario-based verification.

**Impact.** Provides a practical starting point for tracking transactions and comparing operational records. The completed workbook was delivered for manual use; it is not represented as a certified accounting platform.

**Status:** Completed deliverable.

<a id="campaign-ux"></a>
## 08 · Storefront Campaign & UX Toolkit

**Problem.** Marketing-focused store enhancements should communicate promotions effectively while avoiding unnecessary loading or visual interruptions.

**Solution.** Reusable storefront customizations for campaign and merchandising workflows.

- Responsive promotional banners and campaign destinations.
- Contextual discount messaging and configurable discount-display behavior.
- Product-discovery widgets and storefront UI refinements.
- Mobile and RTL styling, with attention to reusable implementation patterns.

**Engineering.** WordPress, WooCommerce, PHP, JavaScript, HTML/CSS and theme-level customization.

**Impact.** Makes promotional presentation and selected customer interaction patterns easier to maintain within existing storefronts.

**Status:** Production implementations; individual campaigns have finite lifecycles.

<a id="roadmap"></a>
## Product exploration & roadmap

The following are directions for further development, not completed production features:

- More precise courier service-area determination and optional map-based delivery point selection.
- Unified and consistently verified phone, email and social identity.
- More automation for multi-store catalog quality, source selection and inventory monitoring.
- A broader support workflow that combines customer context, operational communication and reporting.
- Privacy-preserving operational metadata and structured staff-only visibility.

## Selected storefronts

These publicly accessible storefronts are examples of the commerce environment in which this work has been developed:

- [Ashpazoon](https://ashpazoon.com/)
- [Rahatia](https://rahatia.com/)
- [Tajhiz Sakhteman](https://tajhizsakhteman.com/)

## Engineering approach

- Build for real customer and operator workflows rather than replacing established processes unnecessarily.
- Keep business rules configurable and implementation changes reviewable.
- Separate active, experimental and planned capabilities.
- Favor reversible updates, isolated scenario testing, versioned releases and a careful rollout.
- Protect customer data, credentials and operational information in all public materials.

This public catalog is a description of work, not a distribution of proprietary code, live configuration, private interfaces or customer data. Code samples or demonstrations can be added after a separate review.
