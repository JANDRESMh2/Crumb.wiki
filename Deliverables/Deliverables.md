# Deliverable 1 – Crumb (Project Definition)

# 1. Introduction

## 1.1. Product perspective

Crumb is a web-based information system intended to support small bakery operations. It centralizes ingredient inventory, stock movements, production, sales, losses, alerts, and historical data so that bakery administrators can make operational decisions using consistent and traceable information.

The product will operate as an independent web application accessed through a browser. It will be developed in Python and Django and will use a persistent database. Crumb will follow Django's MVT organization and a layered separation of concerns. The system will also include data-analytics functionality derived from production, sales, and inventory history.

**External and operational interfaces**

- System interface: Crumb will integrate its inventory, production, sales, reporting, and analytics functions in a single web application.
- User interface: The bakery administrator will use responsive browser-based forms, tables, dashboards, alerts, and reports from desktop or mobile devices.
- Hardware interfaces: Standard keyboard, mouse, touchscreen, camera, and barcode reader support may be used. The exact barcode-scanner, camera, and NFC devices must be confirmed by the team.
- Software interfaces: Spreadsheet import/export, PDF generation, authentication services, and optional external services for AI recognition or WhatsApp communication. The selected libraries, APIs, deployment provider, and integration credentials must be confirmed after the proof of concept.
- Communication interface: Client-server communication will use HTTPS when the system is deployed.
- Memory: No fixed memory footprint has been defined for this version; Crumb is expected to operate within the standard resource limits of modern web browsers and mobile devices, without requiring dedicated local storage or offline caching.
- Operations: Authorized users will access the application through a web browser and perform daily inventory, production, and sales operations.
- Site adaptation requirements: No physical installation is required; the bakery only needs a device with internet access and a modern web browser.

## 1.2. Product functions

Crumb will provide the following groups of functions:

- User authentication and bakery profile management.
- Ingredient registration, classification, editing, deletion, search, and inventory viewing.
- Stock-in, stock-consumption, and manual correction records.
- Expiration and low-stock thresholds, alerts, and notification preferences.
- Daily production, sales, unsold-product, loss, and closing records.
- Spreadsheet import, validation, and Excel/PDF report export.
- Historical traceability, user activity logging, dashboards, and sales analytics.
- Barcode scanning and AI-powered photo-recognition workflows.

## 1.3. User characteristics

The primary user is the bakery administrator or owner responsible for inventory, purchases, production, and sales control. Secondary users may include authorized bakery employees who register operational information. Users may have low or moderate technical expertise and may interact with the system while performing time-sensitive physical tasks. Therefore, the interface must use clear labels, short workflows, visible confirmation messages, and recoverable errors.

The team must confirm the final user roles, permissions, preferred interface language, accessibility needs, and whether employees will use shared or individual accounts.

## 1.4. Limitations

**Limitations imposed by the course:**

- The solution must be a web application developed with Python and Django, following Django's MVT organization and a layered separation of concerns.
- The project must include data analytics and must go beyond basic CRUD operations.
- Project artifacts and requirements must be written in English and managed through GitHub.
- The final hosting platform, database engine, supported browsers, retention period, and third-party service limits must be confirmed by the team and validated with the professor.

**General limitations:**

- Regulatory policies: Crumb does not process payment information in this version, so no payment-related regulatory compliance (e.g., PCI-DSS) applies.
- Hardware limitations: Barcode scanning, camera-based photo recognition, and NFC identification depend on compatible devices, third-party services, and stable internet connectivity; the exact supported hardware must be confirmed by the team after the proof of concept.
- Interfaces to other applications: The team is still evaluating the feasibility of integrating Crumb with WhatsApp as a notification channel; this integration is not planned for the current version but remains under consideration for future iterations.
- Parallel operation: Crumb is designed for a single bakery administrator/staff role per tenant; concurrent multi-branch or multi-location operation is not addressed in this version.
- Audit functions: Audit needs are covered by the user activity log (DR08), which records the user, action, and timestamp of data-changing operations; no additional formal audit trail is planned for this version.
- Control functions: Control needs are covered by the data validation rules already defined at the requirement level (e.g., low-stock thresholds greater than zero, required fields for business profile setup); no separate control subsystem is planned for this version.
- Signal handshake protocols: Not applicable, since Crumb is a web application that communicates over standard HTTP/HTTPS and does not interface with hardware requiring low-level signal handshake protocols (e.g., XON-XOFF, ACK-NACK).
- Quality requirements: As an academic capstone project developed by a team of four students within a single semester, the system's scope and quality guarantees (e.g., performance, scalability) are bounded by the team's available time and technical capacity, and prioritize core reliability over advanced non-functional guarantees.
- Criticality of the application: Crumb is a business-support tool; it is not a safety-critical or life-critical system.
- Safety and security considerations: Personal and business data must only be accessible to authenticated and authorized users; passwords must never be stored in plain text.
- Physical/mental considerations: Crumb will be used in an active bakery environment, where staff may have flour- or dough-covered hands, work near heat sources, remain standing, or move frequently between stations. The interface should therefore prioritize large touch targets and minimal typing, though this has not yet been validated with real bakery staff and is identified as a design risk to test during development.

# 2. Specific requirements

Each requirement uses SHALL for mandatory functionality, SHOULD for recommended functionality, COULD for desirable functionality, and WON'T for functionality excluded from the current version. Functional requirements FR01–FR38 correspond to the prioritised and specified requirements published in the project's GitHub Wiki.

## 2.1. Functions

| ID | Requirement | Priority |
|---|---|---|
| FR01 | The Crumb system shall provide the bakery administrator with the ability to register a new ingredient, including its name, quantity, unit of measure, and expiration date, within 3 seconds. | Must |
| FR02 | The Crumb system shall provide the bakery administrator with the ability to select the unit of measure (kilograms, grams, units, or liters) for each ingredient at the moment of registration, restricting the selection to those four supported units, within 2 seconds. | Must |
| FR03 | The Crumb system shall provide the bakery administrator with the ability to edit the data of an existing ingredient within 3 seconds. | Must |
| FR04 | The Crumb system shall provide the bakery administrator with the ability to delete an existing ingredient from the inventory within 2 seconds. | Must |
| FR05 | The Crumb system shall provide the bakery administrator with the ability to view all the ingredients currently registered in the inventory within 3 seconds. | Must |
| FR06 | While an ingredient's expiration date is within the configured alert threshold, the Crumb system shall display an expiration alert to the bakery administrator within 2 seconds. | Must |
| FR07 | The Crumb system shall provide the bakery administrator with the ability to register a stock-in movement (ingredient purchase) within 3 seconds. | Must |
| FR08 | The Crumb system shall provide the bakery administrator with the ability to register the consumption of an ingredient within 3 seconds. | Must |
| FR09 | The Crumb system shall provide the bakery administrator with the ability to register the bakery's business profile information (name, address, contact data) during initial setup, in which at least the bakery name and address are required to complete the setup. | Must |
| FR10 | The Crumb system shall provide the bakery administrator with the ability to configure the low-stock threshold for each ingredient, accepting only numeric values greater than zero. | Must |
| FR11 | While an ingredient's quantity is below its configured low-stock threshold, the Crumb system shall display a low-stock alert to the bakery administrator within 2 seconds. | Must |
| FR12 | The Crumb system shall provide the bakery administrator with the ability to register the daily production of baked products within 3 seconds. | Must |
| FR13 | The Crumb system shall provide the bakery administrator with the ability to register the daily sales of baked products within 3 seconds. | Must|
| FR14 | As soon as the daily sales are registered, the Crumb system shall calculate the quantity of unsold products for that day within 2 seconds. | Must |
| FR15 | The Crumb system shall be able to import from an Excel/spreadsheet file all the ingredient records it contains within 10 seconds. | Must |
| FR16a | The Crumb system shall be able to export towards an Excel file the inventory report within 10 seconds. | Must |
| FR16b | The Crumb system shall be able to export towards a PDF file the inventory report within 10 seconds. | Must |
| FR17 | The Crumb system should be able to import from a barcode scanner the ingredient's identification data during registration within 2 seconds. | Should |
| FR18 | As soon as a barcode is scanned, the Crumb system should auto-fill the ingredient's registration fields within 2 seconds. | Should |
| FR19 | The Crumb system should provide the bakery administrator with the ability to register an ingredient by taking a photo, using AI-powered recognition to identify it, within 5 seconds. | Should |
| FR20 | After an ingredient photo is recognized, the Crumb system should provide the bakery administrator with the ability to confirm or retake the photo before completing the registration within 2 seconds. | Should |
| FR21 | While importing an Excel/spreadsheet file, the Crumb system should validate each record, flagging any record with missing or invalid fields, within 5 seconds per file. | Should |
| FR22 | The Crumb system should provide the bakery administrator with the ability to search an ingredient or product by name within 2 seconds. | Should |
| FR23 | The Crumb system should provide the bakery administrator with the ability to manually correct the quantity of an ingredient in the inventory, logging the change with date, user, and reason, within 3 seconds. | Should |
| FR24 | The Crumb system should provide the bakery administrator with the ability to filter the ingredients between a start date and an end expiration date within 2 seconds. | Should |
| FR25 | The Crumb system should provide the bakery administrator with the ability to view the history of all the production and sales records within 3 seconds. | Should |
| FR26 | The Crumb system should provide the bakery administrator with the ability to view a loss report of expired ingredients and overproduced items within 3 seconds. | Should |
| FR27 | As soon as the business day ends, the Crumb system should generate an automatic daily closing summary within 5 seconds. | Should |
| FR28 | The Crumb system should record each action performed by the bakery administrator in an activity log, including the date, time, and type of action performed, within 1 second of the action. | Should |
| FR29 | The Crumb system should provide the bakery administrator with the ability to configure the notification preferences for each alert type available in the system, within 2 seconds. | Should |
| FR30 | The Crumb system should provide the bakery administrator with the ability to edit the bakery's business profile information within 3 seconds. | Should |
| FR31a | The Crumb system should provide the bakery administrator with the ability to register a user account within 3 seconds. | Should |
| FR31b | The Crumb system should provide the bakery administrator with the ability to authenticate using the registered account within 3 seconds. | Should |
| FR32 | The Crumb system should provide the bakery administrator with the ability to recover the account password within 3 seconds. | Should |
| FR33 | The Crumb system could provide the bakery administrator with the ability to view a dashboard summarizing the bakery's key inventory and sales indicators within 3 seconds. | Could |
| FR34 | The Crumb system could provide the bakery administrator with the ability to schedule a future order of ingredients at least 24 hours in advance. | Could |
| FR35 | The Crumb system could provide the bakery administrator with the ability to categorize each ingredient by type, using a predefined list of categories, within 2 seconds. | Could |
| FR36 | The Crumb system could provide the bakery administrator with the ability to view sales analytics identifying the best-selling products within a selected period. | Could |
| FR37 | The Crumb system won't be able to integrate towards WhatsApp all the low-stock and expiration notifications, in this version of the project. | Won't (now) |
| FR38 | The Crumb system won't be able to identify from NFC stickers each ingredient's data, in this version of the project. | Won't (now) |

## 2.2. Usability requirements

| ID | Requirement | Priority |
|---|---|---|
| UR01 | The Crumb system should enable at least 80% of representative bakery administrators, after a five-minute guided introduction, to register a new ingredient without assistance within two minutes. | Should |
| UR02a | The Crumb system shall display each validation error next to the field that caused the error. | Must |
| UR02b | The Crumb system shall preserve all valid values already entered when a validation error occurs. | Must |
| UR03 | The Crumb system should provide usable layouts at viewport widths from 360 pixels to 1440 pixels without horizontal scrolling for primary workflows. | Should |
| UR04 | The Crumb system should allow an authenticated bakery administrator to reach the current inventory from the dashboard in no more than two navigation actions. | Should |
| UR05 | The Crumb system shall communicate alert severity and validation state using at least two distinct visual indicators (e.g., color and icon, or color and text label). | Must |
| UR06 | The Crumb system should allow all primary form controls to be reached and operated using a keyboard. | Should |
| UR07 | The Crumb system should use consistent terminology for ingredients, stock movements, production, sales, and losses across all screens and reports. | Should |
| UR08 | As soon as an operation succeeds or fails, the Crumb system shall display a visible confirmation or error message within 1 second. | Must |
| UR09 | The Crumb system should allow a user to cancel a destructive operation before data is permanently removed. | Should |
| UR10 | The Crumb system should enable at least 80% of representative users, during a usability test, to complete ingredient registration, stock consumption, daily production, and daily sales tasks without critical errors. | Should |

## 2.3. Logical database requirements

| ID | Requirement | Priority |
|---|---|---|
| DR01 | The Crumb system shall persist each ingredient with a unique identifier, name, current quantity, unit of measure, expiration date, category, status, and timestamps. | Must |
| DR02 | The Crumb system shall persist every stock movement with a unique identifier, ingredient reference, movement type, quantity, date, responsible user, and optional note. | Must |
| DR03 | The Crumb system shall prevent a stock-consumption or manual-correction operation from leaving an ingredient with a negative quantity unless an authorized exception is explicitly recorded. | Must |
| DR04 | The Crumb system shall persist each bakery profile with a unique identifier, name, address, contact information, and update metadata. | Must |
| DR05 | The Crumb system shall persist the low-stock threshold and expiration-alert configuration associated with each ingredient or bakery configuration. | Must |
| DR06 | The Crumb system shall persist daily production and sales records with the product, quantity, date, and responsible user. | Must |
| DR07a | The Crumb system shall persist unsold-product and loss records with traceable references to the related production, sales, ingredient, or product records. | Must |
| DR07b | The Crumb system shall maintain the traceability of each unsold-product and loss record even if the related production, sales, ingredient, or product record is later modified. | Must |
| DR08 | The Crumb system shall persist user accounts, roles, authorization data, and activity-log entries while preventing passwords from being stored in plain text. | Must |
| DR09 | The Crumb system should persist scheduled orders, notification preferences, ingredient categories, and external identifiers such as barcodes or NFC tags. | Should |
| DR10a | The Crumb system shall preserve historical operational records after related catalog records are deactivated. | Must |
| DR10b | The Crumb system shall prevent orphan references between related entities. | Must |

### b) Frequency of use

| Entity | Primary Workload Category | Read Volume/Pattern | Write Volume/Pattern | Read/Write Ratio | Peak Usage Windows |
|---|---|---|---|---|---|
| Bakery | Static / Multi-tenant Context | Very High | Very Low | 99% R / 1% W | Continuous business hours |
| User | Auth & Session Tracking | Very High | Low | 95% R / 5% W | Opening/closing shifts |
| Ingredient | High-Frequency OLTP | High | High | 60% R / 40% W | Peak sales & production hours |
| UnitOfMeasure | Static Reference Catalog | High | Extremely Low | 99% R / 1% W | Uniform across sessions |
| IngredientCategory | Static Reference Catalog | High | Extremely Low | 99% R / 1% W | Uniform across sessions |
| Recipe | Master Production Data | High | Low | 90% R / 10% W | Early morning production planning |
| RecipeIngredient | Master Production Data | High | Low | 90% R / 10% W | Early morning production planning |
| Product | High-Frequency OLTP | High | Low | 95% R / 5% W | Peak sales hours |
| StockMovement | Write-Heavy Ledger | Low/Moderate | High | 20% R / 80% W | Peak sales & production hours |
| AlertConfiguration | Automated Background | High | Low | 95% R / 5% W | Periodic automated checks |
| ProductionRecord | Shift / Batch Operational | Moderate | Moderate | 40% R / 60% W | Production completion times |
| SalesRecord | High-Frequency OLTP | Moderate | High | 10% R / 90% W | Customer peak traffic hours |
| UnsoldRecord | Batch Operational | Low | Moderate | 20% R / 80% W | Bakery closing time |
| LossRecord | Operational Event-Driven | Low | Low to Moderate | 20% R / 80% W | End of shift / expiration checks |
| ScheduledOrder | Operational OLTP | Moderate | Low to Moderate | 70% R / 30% W | Order intake & morning dispatch |
| ScheduledOrderItem | Operational OLTP | Moderate | Low to Moderate | 70% R / 30% W | Order intake & morning dispatch |
| NotificationPreference | Automated Background | Moderate | Very Low | 95% R / 5% W | Event-triggered (alerts) |
| ActivityLog | Immutable Event Stream | Low | Very High | 5% R / 95% W | Continuous full operational load |
| BarcodeIdentifier | Hardware Scanning | High | Low | 90% R / 10% W | Receiving stock & POS scanning |
| NFCIdentifier | Hardware Scanning | High | Low | 90% R / 10% W | Shift login & inventory checks |

### c) Database access rights

Create (C), Read (R), Update (U), Delete (D)

| # | Entity | Admin / Bakery Owner | Employee / Operator | Automated System Worker | Audit Worker |
|---|---|---|---|---|---|
| 1 | Bakery | R, U | R | R | No Access |
| 2 | User | C, R, U, D | R, U | R | No Access |
| 3 | NotificationPreference | C, R, U | C, R, U | R | No Access |
| 4 | UnitOfMeasure | C, R, U | R | R | No Access |
| 5 | IngredientCategory | C, R, U, D | R | R | No Access |
| 6 | Ingredient | C, R, U, D | R | R, U | No Access |
| 7 | Product | C, R, U, D | R | R | No Access |
| 8 | Recipe | C, R, U, D | R | R | No Access |
| 9 | RecipeIngredient | C, R, U, D | R | R | No Access |
| 10 | StockMovement | C, R, U | C, R | C | No Access |
| 11 | ProductionRecord | C, R, U, D | C, R | R | No Access |
| 12 | SalesRecord | C, R, U, D | C, R | R | No Access |
| 13 | UnsoldRecord | C, R, U, D | C, R | R | No Access |
| 14 | LossRecord | C, R, U, D | C, R | R | No Access |
| 15 | ScheduledOrder | C, R, U, D | C, R, U | R | No Access |
| 16 | ScheduledOrderItem | C, R, U, D | C, R, U | R | No Access |
| 17 | AlertConfiguration | C, R, U, D | R | R, U | No Access |
| 18 | ActivityLog | R | No Access | C | C, R |
| 19 | BarcodeIdentifier | C, R, U, D | R | R | No Access |
| 20 | NFCIdentifier | C, R, U, D | R | R | No Access |

c) 1. Tenant & Authentication Domain


1. Entity: Bakery
Description: Represents the root organizational tenant. All operational data is scoped to a specific bakery to guarantee multi-tenant isolation.
Attributes:
bakery_id (PK, UUID): Unique identifier for the bakery profile.
name (String, Required): Business name.
address (String, Optional): Physical location.
phone (String, Optional): Primary contact phone number.
email (String, Optional): Primary business email.
tax_id (String, Optional): Tax registration identifier.
created_at, updated_at (Timestamps): System creation and modification metadata.
Relationships: 1 to Many with User, Ingredient, IngredientCategory, Product, Recipe, ProductionRecord, SalesRecord, UnsoldRecord, LossRecord, ScheduledOrder, and ActivityLog.
Traceability: Fulfills DR04.
2. Entity: User
Description: Represents accounts authorized to interact with the system under a specific bakery tenant.
Attributes:
user_id (PK, UUID): Unique user identifier.
bakery_id (FK, UUID, Required): Reference to parent Bakery.
username (String, Unique, Required): Login handle.
email (String, Unique, Required): User contact email.
password_hash (String, Required): Cryptographically hashed credential (never plain text).
first_name, last_name (String, Optional): Personal identity attributes.
role (Enum: Admin, Employee, Required): Access privilege level.
is_active (Boolean, Default: True): Account operational state.
last_login (Timestamp, Optional): Timestamp of last authenticated session.
created_at (Timestamp): Record creation metadata.
Relationships: Many to 1 with Bakery; 1 to 1 with NotificationPreference; 1 to Many with StockMovement, ProductionRecord, SalesRecord, UnsoldRecord, LossRecord, ScheduledOrder, and ActivityLog.
Traceability: Fulfills DR08.
3. Entity: NotificationPreference
Description: Stores user configuration choices for system alerts and communication channels.
Attributes:
preference_id (PK, UUID): Unique identifier.
user_id (FK, UUID, Unique, Required): Reference to parent User.
email_notifications_enabled (Boolean, Default: True): Email alert toggle.
whatsapp_notifications_enabled (Boolean, Default: False): External messaging toggle.
in_app_alerts_enabled (Boolean, Default: True): Dashboard notification toggle.
low_stock_frequency (Enum: Realtime, DailySummary): Alert cadence.
expiration_frequency (Enum: Realtime, DailySummary): Expiration warning cadence.
Relationships: 1 to 1 with User.
Traceability: Fulfills DR09.
2. Materials & Catalog Domain


4. Entity: UnitOfMeasure
Description: Standardized units used for inventory stock, recipes, and movement quantities.
Attributes:
unit_id (PK, UUID): Unique unit identifier.
name (String, Required): Full unit name (e.g., Kilogram, Gram, Liter, Unit).
abbreviation (String, Required): Short symbol (e.g., kg, g, L, u).
unit_type (Enum: Mass, Volume, Count, Required): Physical metric group.
Relationships: 1 to Many with Ingredient and RecipeIngredient.
Traceability: Fulfills DR01, DR09.
5. Entity: IngredientCategory
Description: Logical classification groupings for organizing raw materials.
Attributes:
category_id (PK, UUID): Unique category identifier.
bakery_id (FK, UUID, Required): Reference to tenant Bakery.
name (String, Required): Category title (e.g., Flours, Dairy, Sugars).
description (Text, Optional): Classification notes.
Relationships: Many to 1 with Bakery; 1 to Many with Ingredient.
Traceability: Fulfills DR01, DR09.
6. Entity: Ingredient
Description: Master raw material catalog item tracked in inventory.
Attributes:
ingredient_id (PK, UUID): Unique ingredient identifier.
bakery_id (FK, UUID, Required): Reference to parent Bakery.
category_id (FK, UUID, Optional): Reference to IngredientCategory.
unit_id (FK, UUID, Required): Reference to default UnitOfMeasure.
name (String, Required): Raw material name.
current_quantity (Decimal, Required, Default: 0.00): Live stock balance.
cost_per_unit (Decimal, Required): Current purchasing cost.
expiration_date (Date, Optional): Expiration date of active batch.
status (Enum: Active, Inactive, Required): Catalog operational flag.
created_at, updated_at (Timestamps): Audit tracking metadata.
Relationships: Many to 1 with Bakery, IngredientCategory, UnitOfMeasure; 1 to 1 with AlertConfiguration; 1 to Many with RecipeIngredient, StockMovement, LossRecord, BarcodeIdentifier, NFCIdentifier.
Traceability: Fulfills DR01, DR03, DR10a, DR10b.
7. Entity: Product
Description: Finished bakery goods offered for sales or production tracking.
Attributes:
product_id (PK, UUID): Unique product identifier.
bakery_id (FK, UUID, Required): Reference to parent Bakery.
name (String, Required): Product commercial name.
sku (String, Optional): Stock keeping unit or internal code.
unit_price (Decimal, Required): Retail selling price.
status (Enum: Active, Inactive, Required): Catalog status.
created_at, updated_at (Timestamps): Metadata tracking.
Relationships: Many to 1 with Bakery; 1 to 1 with Recipe; 1 to Many with ProductionRecord, SalesRecord, UnsoldRecord, LossRecord, ScheduledOrderItem, BarcodeIdentifier.
Traceability: Fulfills DR06, DR07a, DR10a, DR10b.
3. Recipe & Production Domain


8. Entity: Recipe
Description: Formulation specifying raw material requirements to manufacture a product.
Attributes:
recipe_id (PK, UUID): Unique recipe identifier.
bakery_id (FK, UUID, Required): Reference to parent Bakery.
product_id (FK, UUID, Unique, Required): Associated Product.
name (String, Required): Recipe title.
target_yield_quantity (Decimal, Required): Standard output batch count.
instructions (Text, Optional): Step-by-step preparation guidelines.
created_at, updated_at (Timestamps): Versioning timestamps.
Relationships: Many to 1 with Bakery; 1 to 1 with Product; 1 to Many with RecipeIngredient.
Traceability: Fulfills DR06, DR09, DR10b.
9. Entity: RecipeIngredient
Description: Junction entity detailing required quantity of a specific ingredient per recipe batch.
Attributes:
recipe_ingredient_id (PK, UUID): Unique item identifier.
recipe_id (FK, UUID, Required): Parent Recipe.
ingredient_id (FK, UUID, Required): Referenced Ingredient.
unit_id (FK, UUID, Required): Unit of measure for recipe proportion.
required_quantity (Decimal, Required): Exact ingredient quantity required.
Relationships: Many to 1 with Recipe, Ingredient, UnitOfMeasure.
Traceability: Fulfills DR01, DR06, DR10b.
10. Entity: ProductionRecord
Description: Historical log capturing completed product batch manufacturing events.
Attributes:
production_id (PK, UUID): Unique production event identifier.
bakery_id (FK, UUID, Required): Reference to parent Bakery.
product_id (FK, UUID, Required): Manufactured Product.
user_id (FK, UUID, Required): Responsible operator.
produced_quantity (Decimal, Required): Actual quantity produced.
production_date (Timestamp, Required): Execution date and time.
expiration_date (Date, Optional): Calculated expiration for finished batch.
status (Enum: Completed, Cancelled, Required): Event state.
notes (Text, Optional): Production remarks.
Relationships: Many to 1 with Bakery, Product, User; 1 to Many with StockMovement (Raw material automated deductions).
Traceability: Fulfills DR06, DR07a, DR07b, DR10a.
4. Inventory Ledger & Alert Domain


11. Entity: StockMovement
Description: Immutable transactional ledger recording every inventory quantity change.
Attributes:
movement_id (PK, UUID): Unique ledger movement identifier.
bakery_id (FK, UUID, Required): Reference to parent Bakery.
ingredient_id (FK, UUID, Required): Affected Ingredient.
user_id (FK, UUID, Required): Authorizing user.
production_id (FK, UUID, Optional): Reference to triggering ProductionRecord.
loss_id (FK, UUID, Optional): Reference to triggering LossRecord.
movement_type (Enum: StockIn, Consumption, Correction, Loss, Required): Operation type.
quantity (Decimal, Required): Value change (positive or negative).
movement_date (Timestamp, Required): Event timestamp.
note (Text, Optional): Audit justification.
Relationships: Many to 1 with Bakery, Ingredient, User, ProductionRecord (optional), LossRecord (optional).
Traceability: Fulfills DR02, DR03, DR07b, DR10a.
12. Entity: AlertConfiguration
Description: Operational thresholds defining automated triggers for reorder levels and expiration warnings.
Attributes:
alert_config_id (PK, UUID): Unique configuration identifier.
ingredient_id (FK, UUID, Unique, Required): Target Ingredient.
minimum_stock_threshold (Decimal, Required): Reorder warning quantity.
expiration_warning_days (Integer, Required): Days prior to expiration to raise alert.
is_active (Boolean, Default: True): Operational status.
Relationships: 1 to 1 with Ingredient.
Traceability: Fulfills DR05.
5. Sales & Orders Domain


13. Entity: SalesRecord
Description: Operational Point of Sale transaction entry recording product sales.
Attributes:
sale_id (PK, UUID): Unique sale transaction identifier.
bakery_id (FK, UUID, Required): Reference to parent Bakery.
product_id (FK, UUID, Required): Sold Product.
user_id (FK, UUID, Required): Responsible seller.
quantity_sold (Decimal, Required): Units sold.
unit_price_at_sale (Decimal, Required): Historical price snapshot.
total_amount (Decimal, Required): Transaction total (quantity_sold * unit_price_at_sale).
sale_timestamp (Timestamp, Required): Date and time of sale.
Relationships: Many to 1 with Bakery, Product, User.
Traceability: Fulfills DR06, DR07a, DR07b, DR10a.
14. Entity: ScheduledOrder
Description: Advance customer orders requiring future production planning and delivery.
Attributes:
order_id (PK, UUID): Unique order identifier.
bakery_id (FK, UUID, Required): Reference to parent Bakery.
user_id (FK, UUID, Required): User who booked the order.
client_name (String, Required): Customer identifier.
client_contact (String, Optional): Phone or email details.
scheduled_delivery_date (Timestamp, Required): Target delivery time.
status (Enum: Pending, InProduction, Delivered, Cancelled, Required): Order lifecycle.
total_estimated (Decimal, Required): Total financial value.
created_at (Timestamp): Booking timestamp.
Relationships: Many to 1 with Bakery, User; 1 to Many with ScheduledOrderItem.
Traceability: Fulfills DR09, DR10b.
15. Entity: ScheduledOrderItem
Description: Detail line item specifying products and quantities for a scheduled order.
Attributes:
order_item_id (PK, UUID): Unique item identifier.
order_id (FK, UUID, Required): Parent ScheduledOrder.
product_id (FK, UUID, Required): Requested Product.
quantity (Decimal, Required): Product quantity ordered.
unit_price (Decimal, Required): Quoted price per unit.
Relationships: Many to 1 with ScheduledOrder, Product.
Traceability: Fulfills DR09, DR10b.
6. Losses, Unsold Products & Audit Domain


16. Entity: UnsoldRecord
Description: End-of-day register recording unsold finished goods and their disposition.
Attributes:
unsold_id (PK, UUID): Unique register identifier.
bakery_id (FK, UUID, Required): Reference to parent Bakery.
product_id (FK, UUID, Required): Unsold Product.
user_id (FK, UUID, Required): User executing the register.
quantity_unsold (Decimal, Required): Leftover count.
date_recorded (Date, Required): Closing date.
action_taken (Enum: Discarded, Discounted, Donated, Required): Disposition action.
Relationships: Many to 1 with Bakery, Product, User.
Traceability: Fulfills DR07a, DR07b, DR10a.
17. Entity: LossRecord
Description: Incident register tracking waste, spoiled ingredients, or damaged goods.
Attributes:
loss_id (PK, UUID): Unique loss record identifier.
bakery_id (FK, UUID, Required): Reference to parent Bakery.
ingredient_id (FK, UUID, Optional): Affected raw material (if applicable).
product_id (FK, UUID, Optional): Affected finished product (if applicable).
user_id (FK, UUID, Required): Reporting user.
quantity_lost (Decimal, Required): Lost quantity.
loss_reason (Enum: Expired, Damaged, Spilled, QualityDefect, Required): Incident cause.
cost_impact (Decimal, Required): Calculated financial loss.
loss_date (Timestamp, Required): Incident timestamp.
Relationships: Many to 1 with Bakery, User, Ingredient (optional), Product (optional); 1 to Many with StockMovement.
Traceability: Fulfills DR07a, DR07b, DR10a.
18. Entity: ActivityLog
Description: Immutable system audit trail capturing user interactions and system modifications.
Attributes:
log_id (PK, UUID): Unique log entry identifier.
bakery_id (FK, UUID, Required): Reference to parent Bakery.
user_id (FK, UUID, Required): Performing user.
action_performed (Enum: CREATE, UPDATE, DELETE, LOGIN, EXPORT, Required): Event type.
affected_entity (String, Required): Target entity name (e.g., "Ingredient").
entity_id (UUID, Optional): Target entity primary key reference.
ip_address (String, Optional): Client network IP.
details_json (JSON, Optional): Context snapshot of changes.
timestamp (Timestamp, Required): System timestamp of event.
Relationships: Many to 1 with Bakery, User.
Traceability: Fulfills DR08.
7. Hardware Integration Domain


19. Entity: BarcodeIdentifier
Description: Hardware scanning mapping linking physical barcode values to catalog items.
Attributes:
barcode_id (PK, UUID): Unique mapping identifier.
ingredient_id (FK, UUID, Optional): Linked Ingredient.
product_id (FK, UUID, Optional): Linked Product.
barcode_value (String, Unique, Required): Scanned barcode string (EAN/UPC/Code128).
is_active (Boolean, Default: True): Scanning status.
Relationships: Many to 1 with Ingredient (optional) or Product (optional).
Traceability: Fulfills DR09.
20. Entity: NFCIdentifier
Description: Hardware tag mapping linking physical NFC tags to raw materials or user credentials.
Attributes:
nfc_id (PK, UUID): Unique mapping identifier.
ingredient_id (FK, UUID, Optional): Linked Ingredient.
user_id (FK, UUID, Optional): Linked User for rapid hardware authentication.
nfc_tag_uid (String, Unique, Required): Physical NFC tag hardware UID.
is_active (Boolean, Default: True): Scanning status.
Relationships: Many to 1 with Ingredient (optional) or User (optional).
Traceability: Fulfills DR09

Integrity constraints; 

1. Multi-Tenant & Domain Integrity Constraints
REQ-DB-INT-01 (Strict Multi-Tenancy Boundary): Every tenant-dependent record (User, Ingredient, Product, Recipe, StockMovement, SalesRecord, ProductionRecord, UnsoldRecord, LossRecord, ScheduledOrder, ActivityLog) must maintain a non-null Foreign Key reference to bakery_id. Cascading operations or orphan creation across tenant boundaries are strictly prohibited.
REQ-DB-INT-02 (Unique Entity Identifiers): Primary key attributes across all 20 entities must use 128-bit universally unique identifiers (UUIDv4) to guarantee collision-free records across distributed deployments and multi-tenant backups.
REQ-DB-INT-03 (Unique Natural Keys per Tenant): Within the scope of a single bakery_id, the system shall enforce composite uniqueness constraints on:
Ingredient.name + bakery_id (Prevents duplicate ingredient entries per bakery).
Product.sku + bakery_id (Prevents duplicate catalog identifiers per bakery).
User.username and User.email (Global uniqueness across the platform).
BarcodeIdentifier.barcode_value and NFCIdentifier.nfc_tag_uid (Global system uniqueness for hardware tags).
2. Business Logic & Domain Value Constraints
REQ-DB-INT-04 (Non-Negative Inventory Stock Constraint - DR03): The database shall prevent any StockMovement or manual stock correction from leaving an Ingredient.current_quantity with a negative numeric value ($current\_quantity \ge 0.00$), unless an authorized override flag (is_authorized_exception = True) and a valid user reference are explicitly supplied.
REQ-DB-INT-05 (Positive Numeric Quantities & Financial Amounts):
Quantities registered in SalesRecord.quantity_sold, ProductionRecord.produced_quantity, LossRecord.quantity_lost, and UnsoldRecord.quantity_unsold must strictly satisfy $quantity > 0.00$.
Pricing attributes (Product.unit_price, Ingredient.cost_per_unit, SalesRecord.unit_price_at_sale) must satisfy $amount \ge 0.00$.
REQ-DB-INT-06 (Date & Timestamp Chronology):
ProductionRecord.expiration_date must be greater than or equal to ProductionRecord.production_date.
Ingredient.expiration_date must be greater than or equal to the current registration date.
ScheduledOrder.scheduled_delivery_date must be set in the future relative to created_at.
3. Referential Integrity & Cascade Control Constraints
REQ-DB-INT-07 (Orphan Reference Prevention - DR10b): The database system shall enforce Foreign Key constraints using restrictive delete actions (ON DELETE RESTRICT or ON DELETE PROTECT) on core master records (Ingredient, Product, Recipe, UnitOfMeasure, Bakery). Deleting a master entity referenced by operational history records is strictly blocked by the database engine.
REQ-DB-INT-08 (Exclusive Target Polymorphism):
In BarcodeIdentifier and NFCIdentifier, a record must reference either an Ingredient or a Product/User, but never both simultaneously ($ingredient\_id \oplus product\_id$).
In LossRecord, a waste entry must reference exactly one target: either an Ingredient or a Product.
4. Security & Audit Integrity Constraints
REQ-DB-INT-09 (Plain-Text Credential Prohibition - DR08): The User.password_hash attribute shall never store unencrypted or plain-text passwords. The application layer must hash credentials using PBKDF2 with SHA-256 or Argon2 prior to database insertion.
REQ-DB-INT-10 (Audit Trail Immutability): The ActivityLog and StockMovement tables operate under append-only rules. Database roles assigned to application workers shall be denied UPDATE and DELETE SQL permissions on these ledger entities to ensure untampered operational traceability.


Permanent Core Data (Indefinite Lifetime): Tenant configuration, master user records, and core catalog metadata preserved throughout the operational lifecycle of the bakery account.
Financial & Operational History Tier (5-Year Minimum Legal Retention): Transactional ledgers, sales records, losses, and production batch logs required for business analytics, financial reporting, and tax/audit compliance.
Transient Operational Data (Short-Term Retention): Real-time hardware tags, scheduled orders once completed/fulfilled, and active threshold configurations that expire upon system resolution.
Security & System Audit Logs (12-Month Rolling Retention): Detailed activity logs, user logins, and administrative modification trails preserved for operational security reviews.

Proposed core entities and relationships: Bakery, User, Ingredient, UnitOfMeasure, IngredientCategory, StockMovement, AlertConfiguration, Product, ProductionRecord, SalesRecord, UnsoldRecord, LossRecord, ScheduledOrder, ScheduledOrderItem, NotificationPreference, ActivityLog, BarcodeIdentifier, and NFCIdentifier. One Bakery has many Users, Ingredients, Products, and operational records. One Ingredient has many StockMovements and may belong to one IngredientCategory. One ProductionRecord and one SalesRecord reference one Product. One ScheduledOrder has many ScheduledOrderItems.


# 3. Link video: https://canva.link/0hqb3htiih4x3bx

# Deliverable 2: Solution design + Functionality preview

# 1. Architecture & Data

Crumb is a web application built with Python and Django, following Django's MVT
organization with an additional layered separation of concerns. Every feature
travels the same path: `models.py` holds the data and the constraints the
database itself enforces, `forms.py` validates user input, `services.py` holds
the business rules inside atomic transactions, `views.py` is a thin HTTP layer,
and the templates render the result. Keeping the rules in `services.py` is what
allowed four requirements built by three different people to be merged during
Sprint 2 without rewriting each other's code.

The system currently serves a single bakery per deployment, because user
accounts (FR31) are not implemented yet. `get_current_bakery()` is the single
point that will change once authentication exists.

## 1.1. Deployment Diagram
<img width="900" alt="Crumb Deployment drawio (1)" src="https://github.com/user-attachments/assets/a6bfd68f-e135-435d-80f2-0cb94f560da9" />

The bakery administrator reaches Crumb from a browser, either on a computer or
on a tablet, over HTTPS. A USB or Bluetooth barcode scanner is attached to the
computer as a peripheral: it behaves as a keyboard, so it needs no driver and
feeds the barcode field during ingredient registration (FR17).

The application is deployed on a Linux server (Ubuntu 22.04 LTS) running
Python 3.14, with Django 6.0.7 as the framework and Gunicorn and WhiteNoise
planned for production. The database is SQLite 3, stored as a file next to the
project, so there is no separate database server. Crumb does not consume any
external service in this version: FR19 (AI photo recognition) would add one and
is not built, and FR37 (WhatsApp) and FR38 (NFC) are Won't Have.

## 1.2. Component Diagram
<img width="900" alt="ST0251 High-level design-Components drawio (5)" src="https://github.com/user-attachments/assets/dfdd5df4-0945-4ffc-a68b-ca1d477b7eae" />

Crumb has two components of its own, matching the two Django applications:
`inventory`, which owns ingredients, units of measure, stock movements, alerts
and barcodes, and `bakery`, which owns the business profile. Every ingredient
belongs to a bakery, so `inventory` depends on `bakery`.

Each circle is an interface the component provides, named as the functionality
appears in the Requirements Prioritisation table, and the badge next to it is
the requirement it implements. The diagram covers the sixteen interfaces
committed across Sprint 1 and Sprint 2: for the `inventory` component, the
Sprint 1 interfaces are drawn above it and the Sprint 2 interfaces below it,
and `bakery` provides the business profile setup interface from Sprint 1.


## 1.3. Data Model
<img width="900" alt="Crumb Data Model drawio" src="https://github.com/user-attachments/assets/03148a77-e827-4cad-b09d-d39b301b900b" />

The data model is organised by application: the `bakery` app owns the business
profile, and the `inventory` app owns everything related to ingredients, stock
and alerts. Entities and fields drawn with a dashed grey border are part of the
design but are not implemented yet.

| Entity | Purpose | Key relationships |
|---|---|---|
| Bakery | The bakery's business profile. Name and address are required; phone, email and tax id are optional | One bakery has many ingredients and many stock movements |
| User | The accounts that will access the system, with an ADMIN or STAFF role. **Planned (FR31), not implemented yet** | One bakery has many users |
| UnitOfMeasure | The four units the system accepts (kg, g, units and liters), seeded by a data migration and restricted by a database constraint | One unit is used by many ingredients |
| Ingredient | A raw material with its current quantity and expiration date. Deleting it is a soft delete through `is_active`, so its history is never lost | Belongs to one bakery and one unit of measure |
| AlertConfiguration | The per-ingredient thresholds that drive the alerts: the minimum stock level (FR10, FR11) and the expiration warning period (FR06) | Exactly one configuration per ingredient |
| StockMovement | Every change in stock, typed as stock-in, consumption, correction or loss, with its quantity, date and note | Belongs to one bakery and one ingredient |
| BarcodeIdentifier | The barcode linked to an ingredient during registration (FR17). The value is unique across the whole system | One ingredient can have several barcodes |

**Design decisions**

- Primary keys are UUIDs instead of sequential integers, so a record can be
  created without revealing how many records exist.
- Data integrity is enforced by the database, not only by the forms: an
  ingredient's quantity cannot become negative, a stock movement's quantity must
  be greater than zero, an ingredient name is unique within a bakery, and a unit
  of measure must be one of the four supported ones.
- `StockMovement.user_id` records who performed each movement, as required by
  DR02. It is drawn as planned because it depends on the User entity, which
  arrives with FR31.

# 2. Mockups
<img src="https://github.com/user-attachments/assets/cc5ec8c3-902d-48a2-9090-1e41b51b39fd" alt="Mockup 1" style="max-width:100%; height:auto;">
<img src="https://github.com/user-attachments/assets/954c8310-1bcb-4205-917e-c830cbec6fdf" alt="Mockup 2" style="max-width:100%; height:auto;">
<img src="https://github.com/user-attachments/assets/4cd79710-b81f-4c49-8603-ab6c95b47801" alt="Mockup 3" style="max-width:100%; height:auto;">
<img src="https://github.com/user-attachments/assets/c13f77a2-561b-4cfa-8cdb-70a080fc5222" alt="Mockup 4" style="max-width:100%; height:auto;">
<img src="https://github.com/user-attachments/assets/c4176d8c-3d75-4c30-bdd1-adbf7db9c76f" alt="Mockup 5" style="max-width:100%; height:auto;">
<img src="https://github.com/user-attachments/assets/ff69f6b4-313f-4f3a-a6fa-ccc47764b6df" alt="Mockup 6" style="max-width:100%; height:auto;">
<img src="https://github.com/user-attachments/assets/ab26cb84-5c61-44c0-88c4-396a13ffbe3e" alt="Mockup 7" style="max-width:100%; height:auto;">


# 4. Link video: https://canva.link/ma9boy44ighc9b0

# 5. Project management

**Framework.** The team works in sprints following Scrum practices adapted to a
four-person academic team. The Scrum Master role rotates every sprint: Isabella
Hernández held it during Sprint 1 and Isabela Ruiz holds it from Sprint 2 on.
The other members work as developers.

**Backlog and board.** The product backlog is the prioritised requirement list
(FR01–FR38, MoSCoW) published in the Activities page of this wiki. Each
requirement has its own GitHub issue with a single owner, tracked on the project
board: https://github.com/users/JANDRESMh2/projects/15

**Branching model.** The repository uses three levels:

    main  ←  develop  ←  feature/*

Each requirement is developed on its own branch, named after the requirement it
implements, and merged into `develop` through a pull request. `develop` is
promoted to `main` through its own pull request once the sprint's work is stable.

**Sprint 2 status.** Eight requirements were committed for Sprint 2:

| Requirement | Status |
|---|---|
| FR06 — Expiration alerts | Delivered |
| FR08 — Stock consumption registration | Delivered |
| FR10 — Low stock threshold configuration | Delivered |
| FR11 — Low stock alerts | Delivered |
| FR17 — Barcode scanning for ingredient registration | Delivered |
| FR24 — Expiration date range filter | Delivered |
| FR15 — Inventory import from Excel/spreadsheet | Delivered |
| FR18 — Auto-fill product data from barcode scan | Delivered |

Every delivered requirement is covered by the automated test suite, which grew
from 38 to 113 passing tests during the sprint.

**Follow-up and communication.** Each member publishes a weekly report answering
three questions (what was completed, what blocked them, and what they plan next)
on the Weeklies page, and the team writes a Continue / Start / Stop
retrospective at the end of each sprint on the Retrospectives page. The team
also meets to divide the work and review progress before each delivery.

# Deliverable 3: MVP

# 1. Architecture & Data

Crumb follows Django's MVT architecture with an additional separation between models, forms, services, views, and templates. During Sprint 3, the architecture was extended to incorporate production management and accommodate new operational requirements while preserving the existing inventory and business profile functionality.

## 1.1. Deployment Diagram
<img width="1192" alt="image" src="https://github.com/user-attachments/assets/2f2028a0-c9c6-45ee-bc2b-ea8db85385ca" />

Figure 1.1 – Deployment Diagram. Users access Crumb through a web browser on a PC, tablet or phone, with an optional USB/Bluetooth barcode scanner on the PC (FR17). The Django 6.0.7 application is proposed to run on a Render.com Web Service (Ubuntu 22.04, Python 3.14), with three apps (bakery, inventory and production), a front end written in plain HTML and CSS with no external framework, and a SQLite 3 database.

## 1.2. Component Diagram
<img width="1640" alt="ST0251 High-level design-Components drawio (6)" src="https://github.com/user-attachments/assets/e488e1b0-db22-429b-967c-633c3fa76ed1" />

Crumb is organised into three functional components: bakery manages business profiles, inventory manages ingredients and stock operations, and production manages products and daily bakery operations. Each interface is identified by its corresponding functional requirement.

## 1.3. Data Model
<img width="1832" alt="image" src="https://github.com/user-attachments/assets/a78c8c9f-00e9-479b-8c1f-022d2cf5f5ce" />

Figure 1.3 – Data Model. Relational model of Crumb's SQLite database, grouped by Django app. Solid entities are part of Sprint 3: Bakery and User; UnitOfMeasure, Ingredient, AlertConfiguration, BarcodeIdentifier and StockMovement (inventory); and Product, ProductionRecord, SalesRecord and UnsoldRecord (production). Grey dashed entities are designed for upcoming sprints: ActivityLog (FR28), NotificationPreference (FR29) and DailyClosingSummary (FR27).

# 2. Corporate Image
Crumb's identity is inspired by a traditional bakery: warm, simple and easy to read at a workbench. The same colors and typography defined in the brand are the ones used in the application's code (templates/base.html).

**Logo.** A terracotta circle with a white serif "C" next to the "crumb" wordmark in espresso brown. The same circle is used as the browser icon.

**Slogan.** "Every crumb counts, every ingredient under control." (Spanish original: "Cada migaja cuenta, cada ingrediente bajo control".)

**Brand colors.**

| Color | Hex | Use |
|---|---|---|
| Terracotta | #A8541D | Logo circle, buttons, links and brand accents |
| Espresso | #241D16 | "crumb" wordmark and main text |
| Cream | #FAF7F2 | Page background |

**Supporting interface colors.**

| Color | Hex | Use |
|---|---|---|
| Dark terracotta | #7E3E14 | Hover and pressed states |
| Warm beige | #F4EDE2 | Secondary surfaces |
| Warm grey | #756A5C | Secondary text |
| Green | #1F7A43 | Success messages |
| Amber | #8A6416 | Warnings (expiring or low stock) |
| Red | #A3271E | Errors and expired items |

**Typography.** Georgia (serif) for the logo and titles, and the system sans-serif font for body text.

**Brand in the product.** The screenshots show the main interfaces (ingredient catalog, production and sales registration, and the production and sales history) with the brand palette, typography and logo already integrated.

<img width="1920"  alt="C (2)" src="https://github.com/user-attachments/assets/4830c4a3-5d3a-4798-8eac-b4d75cd1ad10" />


<img width="1901"  alt="image" src="https://github.com/user-attachments/assets/a6d5910d-d4df-4985-b8f2-4660c9d411aa" />

# 4. Video: 
## https://canva.link/u2e83drdfdx6agu

# 5. Project Management

The team works in sprints following Scrum practices adapted to a four-person academic team. During Sprint 3, Juan Manuel Ramírez acted as Scrum Master and the other members worked as developers. Each requirement is tracked as a GitHub issue with a single owner on the project board (https://github.com/users/JANDRESMh2/projects/15), developed on its own `feature/*` branch and merged into `develop` through a pull request; `develop` is promoted to `main` once the sprint's work is stable.

## 5.1. Backlog

The complete product backlog (FR01–FR38, prioritised with MoSCoW) and the specification of each requirement, written with the requirements template and including its acceptance criteria, are in the [Activities](https://github.com/JANDRESMh2/Crumb/wiki/Activities) page. Each requirement has its own GitHub issue with a single owner and its tasks, tracked on the project board: https://github.com/users/JANDRESMh2/projects/15

**Sprint 3 status**

| Requirement | Owner | Status |
|---|---|---|
| FR12 — Daily production registration | Juan Manuel Ramírez | Done (PR #58) |
| FR13 — Daily sales registration | Juan Manuel Ramírez | Done (PR #60) |
| FR23 — Manual inventory correction | Isabella Hernández | Done (PR #59) |
| FR25 — History tracking (production and sales) | Isabella Hernández | Done (PR #61) |
| FR14 — Automatic unsold product calculation | Isabela Ruiz | Done |
| FR30 — Business profile editing | Isabela Ruiz | Done |
| FR21 — Import error validation | Jose Andrés Mendoza | Done |
| FR31a/b — User registration and authentication | Jose Andrés Mendoza | Done |

Every delivered requirement is covered by automated tests, and each one was integrated into `develop` through its own pull request before promoting `develop` to `main`.

# Deliverable 4: PMV + Documentation
## 1. Validation of Product Vision and Course Requirements

### 1.1. Product Vision Board Validation

| Element | Initial Definition | Achievement Level | Evidence |
|---|---|---|---|
| Vision | A service for small bakery owners who need to manage their daily ingredient inventory and bread production without real-time visibility into stock, expiration dates, or daily output. Crumb is a web application that lets them register ingredients, track expiration dates, and record daily production in one place. Unlike manual notebooks or spreadsheets, it reduces losses from expired ingredients and overproduction by giving bakers real-time visibility into their inventory and production. | Achieved | The three things the vision promises exist in one application: ingredients with their expiration dates (FR01, FR06), daily production and sales (FR12, FR13), and the losses that follow from both, measured and valued in the loss report (FR26). |
| Target group | Small, independent bakeries that handle production and sales in the same location, without a formal inventory management system. | Achieved | One deployment serves one bakery, and every screen assumes production and sales happen in the same place. Nothing in the system requires prior inventory knowledge: the catalog, the alerts and the daily registration are the whole workflow. |
| Needs | Problem: lack of visibility into ingredient inventory and expiration dates, and no record of daily production, leading to expired ingredients, insufficient production, and unsold bread. Benefit: real-time visibility into ingredient inventory and daily production data, enabling better planning and reduced losses. | Achieved | The ingredient list shows stock and expiration with alerts (FR05, FR06, FR11); production and sales are recorded and kept (FR12, FR13, FR25); and the unsold calculation (FR14) and the sales analytics (FR36) turn those records into decisions about how much to bake. |
| Product | Authentication, Inventory Management, Barcode Scanning, AI Recognition, Inventory Import, Inventory Editing, Inventory Deletion, Inventory Monitoring, Search, Categorization, Expiration Alerts, Low Stock Alerts, Stock In, Stock Consumption, Production Management, Sales Management, Unsold Product Calculation, History Tracking, Sales Analytics, Dashboard, Loss Reporting, Scheduled Orders, NFC stickers, integration with WhatsApp, Smart Production Planner. | Partially achieved | 18 of the 25 capabilities are built. Categorization, Dashboard and Scheduled Orders are in progress at the time of this delivery. AI Recognition was dropped from the scope during Sprint 4; NFC stickers and WhatsApp integration were marked Won't have from the start; and the Smart Production Planner was never written as a requirement. |
| Business Goals | Reduce economic losses due to waste of inputs and unsold production in small bakeries. Offer an accessible alternative to expensive and complex ERP/POS inventory systems. Build a scalable base that can be extended to other small food businesses. | Partially achieved | The first goal is met: the loss report (FR26) puts a figure on expired ingredients and overproduction. The second is met in cost but not in reach: Crumb needs no licence, but it is not deployed yet, so a bakery cannot use it from its own counter. The third rests on the layered architecture and the separation by app, although today one installation serves one bakery and stores its data in a single SQLite file. |
 
### 1.2. Data Analytics Requirement Validation

| Analytics Feature | Data Used | Insight Generated | Decision Supported |
|---|---|---|---|
| Sales analytics (FR36) | Sales records: product, quantity sold and amount | Which products sell most often, and which bring in the most money — the two are not the same product | What to bake more of |
| Loss reporting (FR26) | Expired ingredients with stock left, and production against sales | Where the bakery is losing money, with the overproduction valued at the price of what was not sold | What to buy less of, and how much to bake |
| Daily closing summary (FR27) | Production and sales of every day that is already over | How much each business day produced, sold and left over | How big the daily batch should be |
| Unsold products (FR14) | Production against sales, per product and per day | Daily overproduction, product by product | How much of each product to bake the next day |

### 1.3. Project Requirements
| Requirement Identifier | Requirement Description | Developed (Yes / No) | Sprint | Responsible Team Member |
|---|---|---|---|---|
| FR01 | The Crumb system shall provide the bakery administrator with the ability to register a new ingredient, including its name, quantity, unit of measure, and expiration date, within 3 seconds. | Yes | 1 | Isabella Hernández Posada |
| FR02 | The Crumb system shall provide the bakery administrator with the ability to select the unit of measure (kilograms, grams, units, or liters) for each ingredient at the moment of registration, restricting the selection to those four supported units, within 2 seconds. | Yes | 1 | Isabela Ruiz de la Ossa |
| FR03 | The Crumb system shall provide the bakery administrator with the ability to edit the data of an existing ingredient within 3 seconds. | Yes | 1 | Juan Manuel Ramirez Wilches |
| FR04 | The Crumb system shall provide the bakery administrator with the ability to delete an existing ingredient from the inventory within 2 seconds. | Yes | 1 | Juan Manuel Ramirez Wilches |
| FR05 | The Crumb system shall provide the bakery administrator with the ability to view all the ingredients currently registered in the inventory within 3 seconds. | Yes | 1 | Jose Andres Mendoza |
| FR06 | While an ingredient's expiration date is within the configured alert threshold, the Crumb system shall display an expiration alert to the bakery administrator within 2 seconds. | Yes | 2 | Isabela Ruiz de la Ossa |
| FR07 | The Crumb system shall provide the bakery administrator with the ability to register a stock-in movement (ingredient purchase) within 3 seconds. | Yes | 1 | Jose Andres Mendoza |
| FR08 | The Crumb system shall provide the bakery administrator with the ability to register the consumption of an ingredient within 3 seconds. | Yes | 2 | Isabella Hernández Posada |
| FR09 | The Crumb system shall provide the bakery administrator with the ability to register the bakery's business profile information (name, address, contact data) during initial setup, in which at least the bakery name and address are required to complete the setup. | Yes | 1 | Isabella Hernández Posada |
| FR10 | The Crumb system shall provide the bakery administrator with the ability to configure the low-stock threshold for each ingredient, accepting only numeric values greater than zero. | Yes | 2 | Juan Manuel Ramirez Wilches |
| FR11 | While an ingredient's quantity is below its configured low-stock threshold, the Crumb system shall display a low-stock alert to the bakery administrator within 2 seconds. | Yes | 2 | Isabela Ruiz de la Ossa |
| FR12 | The Crumb system shall provide the bakery administrator with the ability to register the daily production of baked products within 3 seconds. | Yes | 3 | Juan Manuel Ramirez Wilches |
| FR13 | The Crumb system shall provide the bakery administrator with the ability to register the daily sales of baked products within 3 seconds. | Yes | 3 | Juan Manuel Ramirez Wilches |
| FR14 | As soon as the daily sales are registered, the Crumb system shall calculate the quantity of unsold products for that day within 2 seconds. | Yes | 3 | Isabela Ruiz de la Ossa |
| FR15 | The Crumb system shall be able to import from an Excel/spreadsheet file all the ingredient records it contains within 10 seconds. | Yes | 2 | Jose Andres Mendoza |
| FR16a | The Crumb system shall be able to export towards an Excel file the inventory report within 10 seconds. | Yes | 4 | Juan Manuel Ramirez Wilches |
| FR16b | The Crumb system shall be able to export towards a PDF file the inventory report within 10 seconds. | Yes | 4 | Juan Manuel Ramirez Wilches |
| FR17 | The Crumb system should be able to import from a barcode scanner the ingredient's identification data during registration within 2 seconds. | Yes | 2 | Isabella Hernández Posada |
| FR18 | As soon as a barcode is scanned, the Crumb system should auto-fill the ingredient's registration fields within 2 seconds. | Yes | 2 | Jose Andres Mendoza |
| FR19 | The Crumb system should provide the bakery administrator with the ability to register an ingredient by taking a photo, using AI-powered recognition to identify it, within 5 seconds. | No | — | Dropped from the scope during Sprint 4 |
| FR20 | After an ingredient photo is recognized, the Crumb system should provide the bakery administrator with the ability to confirm or retake the photo before completing the registration within 2 seconds. | No | — | Dropped from the scope during Sprint 4, together with FR19 |
| FR21 | While importing an Excel/spreadsheet file, the Crumb system should validate each record, flagging any record with missing or invalid fields, within 5 seconds per file. | Yes | 3 | Jose Andres Mendoza |
| FR22 | The Crumb system should provide the bakery administrator with the ability to search an ingredient or product by name within 2 seconds. | Yes | 1 | Isabela Ruiz de la Ossa |
| FR23 | The Crumb system should provide the bakery administrator with the ability to manually correct the quantity of an ingredient in the inventory, logging the change with date, user, and reason, within 3 seconds. | Yes | 3 | Isabella Hernández Posada |
| FR24 | The Crumb system should provide the bakery administrator with the ability to filter the ingredients between a start date and an end expiration date within 2 seconds. | Yes | 2 | Juan Manuel Ramirez Wilches |
| FR25 | The Crumb system should provide the bakery administrator with the ability to view the history of all the production and sales records within 3 seconds. | Yes | 3 | Isabella Hernández Posada |
| FR26 | The Crumb system should provide the bakery administrator with the ability to view a loss report of expired ingredients and overproduced items within 3 seconds. | Yes | 4 | Isabella Hernández Posada |
| FR27 | As soon as the business day ends, the Crumb system should generate an automatic daily closing summary within 5 seconds. | Yes | 4 | Isabella Hernández Posada |
| FR28 | The Crumb system should record each action performed by the bakery administrator in an activity log, including the date, time, and type of action performed, within 1 second of the action. | Yes | 4 | Isabella Hernández Posada |
| FR29 | The Crumb system should provide the bakery administrator with the ability to configure the notification preferences for each alert type available in the system, within 2 seconds. | Yes | 4 | Isabella Hernández Posada |
| FR30 | The Crumb system should provide the bakery administrator with the ability to edit the bakery's business profile information within 3 seconds. | Yes | 3 | Isabela Ruiz de la Ossa |
| FR31a | The Crumb system should provide the bakery administrator with the ability to register a user account within 3 seconds. | Yes | 3 | Jose Andres Mendoza |
| FR31b | The Crumb system should provide the bakery administrator with the ability to authenticate using the registered account within 3 seconds. | Yes | 3 | Jose Andres Mendoza |
| FR32 | The Crumb system should provide the bakery administrator with the ability to recover the account password within 3 seconds. | Yes | 4 | Juan Manuel Ramirez Wilches |
| FR33 | The Crumb system could provide the bakery administrator with the ability to view a dashboard summarizing the bakery's key inventory and sales indicators within 3 seconds. | Yes | 4 | Jose Andres Mendoza |
| FR34 | The Crumb system could provide the bakery administrator with the ability to schedule a future order of ingredients at least 24 hours in advance. | Yes | 4 | Isabela Ruiz de la Ossa |
| FR35 | The Crumb system could provide the bakery administrator with the ability to categorize each ingredient by type, within 2 seconds. | Yes | 4 | Isabella Hernández Posada |
| FR36 | The Crumb system could provide the bakery administrator with the ability to view sales analytics identifying the best-selling products within a selected period. | Yes | 4 | Isabella Hernández Posada |
| FR37 | The Crumb system won't be able to integrate towards WhatsApp all the low-stock and expiration notifications, in this version of the project. | No | — | Won't have in this version |
| FR38 | The Crumb system won't be able to identify from NFC stickers each ingredient's data, in this version of the project. | No | — | Won't have in this version |
| FR39 | The Crumb system should provide the bakery administrator with the ability to switch the interface between English and Spanish, keeping the chosen language for the rest of the session, within 2 seconds. | Yes | 4 | Isabella Hernández Posada |

### 1.4. Deployment Validation

this is the link: http://54.227.200.130/

eployment tests:
<img width="1898"  alt="image" src="https://github.com/user-attachments/assets/6407aa8f-bfe9-4587-ad8e-4ab425a1a738" />

<img width="1913"  alt="image" src="https://github.com/user-attachments/assets/67cd3e51-caab-4214-8e64-f02094fc6953" />








## 2. System design

### 2.1. Deployment View
<img width="1192" alt="image" src="https://github.com/user-attachments/assets/b8d9445b-1405-4bd4-92a8-a2fe353aaaf4" />

### 2.2. Implementation View
<img width="1917" alt="image" src="https://github.com/user-attachments/assets/09f0cfad-624f-4ae0-baca-0272c526fad6" />
<a href="https://n9.cl/2qfp5">Crumb - Components</a>

### 2.3. Data Model
<img width="1302" alt="image" src="https://github.com/user-attachments/assets/8a61d6c0-dc0c-425d-9453-00523474c5ed" />


## 3. Usability analysis

| Usability Issue | Severity (High / Medium / Low) | Improvement implemented |
|---|---|---|
| Quantities typed with a comma were saved wrong without warning anyone: typing 9,56 stored 956, because the browser applied its own language to the number field | High | Every form now uses a shared decimal field that reads a comma and a dot the same way, and refuses an ambiguous amount such as 1,000 instead of guessing what it means |
| The interface was only in English, while the people who use it work in Spanish | Medium | The whole interface is translated and the header carries an EN / ES switch that keeps the choice for the session (FR39). The screen now shows 13,5% and the form already accepted 12,5, so what is read and what is typed finally agree |
| When the Product Owner tried the application he asked for the daily workflows to be quicker | Medium | Alerts can be turned off one type at a time (FR29), so the ingredient list only shows what the baker is actually watching |
| The production and sales history did not say who had registered each record | Low | Stock-ins, corrections and sales are recorded with their user, and the activity log (FR28) shows them in one place |

## 4. Repository

**Repository:** https://github.com/JANDRESMh2/Crumb

The commits of every member are in the repository history, each one naming the requirement it develops, for example `feat(production): implement FR13 daily sales registration`.

**Branching model.** `main` holds what has been reviewed and accepted; `develop` is the integration branch; every requirement is built on its own `feature/frXX-...` branch and reaches `develop` through a pull request. Each pull request describes what it adds, what a reviewer should look at, and what was deliberately left out.

**Running the project.** The full instructions are in the `README.md` at the root of the repository. In short:

| Step | Command |
|---|---|
| Create the virtual environment | `python -m venv .venv` |
| Install the libraries | `pip install -r requirements.txt` |
| Create the database | `python manage.py migrate` |
| Run the application | `python manage.py runserver` |
| Run the test suite | `python manage.py test` |

The libraries and their pinned versions are listed in `requirements.txt`: Django 6.0.7, pandas and openpyxl. No front-end build step is needed, because the interface is made of Django templates and hand-written CSS.

## 5. Executive Project Infographic


<img width="2400" alt="Crumb_Executive_Infographic_Vector" src="https://github.com/user-attachments/assets/90eff7f5-917b-4a4c-a7e2-1e69ada01a20" />


## 6. Limitations and Future Work 

Crumb is designed to support the day-to-day operations of small bakeries through ingredient inventory management, stock movements, expiration and low-stock alerts, production and sales records, and operational reporting. With the requirements assigned to Sprint 4 completed, the final scope also includes Excel/PDF report export (FR16), loss reporting (FR26), automatic daily closing summaries (FR27), user activity logs (FR28), notification preferences (FR29), password recovery (FR32), scheduled orders (FR34), ingredient categorization (FR35), and sales analytics (FR36).

These capabilities provide a functional foundation for bakery administration. Nevertheless, the solution retains limitations related to scalability, the depth of operational automation, data quality, and external integrations. The following analysis distinguishes those limitations from features intentionally left outside the completed Sprint 4 scope.

### 6.1. Technical Limitations

| Technical Limitation | Description | Potential Future Improvement |
|---|---|---|
| **Database scalability** | Crumb uses SQLite, a practical choice for development and small-scale operation. A larger deployment with more simultaneous users and transactions would require additional testing and may benefit from a different database engine. | Evaluate PostgreSQL and introduce database performance monitoring, transaction tests, and a migration strategy. |
| **Single-bakery architecture** | The current application is centered on one bakery per deployment rather than a complete multi-tenant platform with independent organizations. | Introduce bakery-specific account membership, data isolation, and permissions so multiple businesses can use the same hosted system safely. |
| **Production-to-inventory integration** | Production records and ingredient stock movements are managed within Crumb, but there is no complete recipe or bill-of-materials workflow that automatically deducts raw ingredients when finished products are produced. | Add recipes, ingredient quantities per product, and transactional stock deductions linked to confirmed production records. |
| **User permissions** | Registration, authentication, password recovery, and activity logging support account management and traceability. However, a detailed role-based authorization model for different bakery employees and administrators remains an opportunity for improvement. | Define employee and administrator roles, enforce permissions for sensitive operations, and verify access restrictions through automated tests. |
| **Production deployment and non-functional validation** | Functional implementation alone does not establish sustained performance, uptime, security, or responsiveness under real bakery workloads. The system requires environment-specific verification before larger-scale use. | Use production-safe settings, HTTPS, automated deployment checks, application monitoring, load tests, and end-to-end validation on the target hosting environment. |

### 6.2. Functional Limitations

| Functional Limitation | Description | Potential Future Improvement |
|---|---|---|
| **Barcode-assisted registration** | Barcode functionality can identify previously registered ingredients, particularly during stock-in. Automatically retrieving and filling complete details for a previously unknown ingredient is more limited without an external product-information source. | Integrate an appropriate product database and add a review step before saving retrieved information. |
| **Spreadsheet error reporting** | The import workflow validates required columns and some invalid values, but feedback for a file containing multiple incorrect rows can be made more complete and actionable. | Provide row numbers, field-specific messages, and a downloadable validation report so users can correct all issues before importing. |
| **Monetary loss evaluation** | Loss reporting can identify operational waste, such as expired ingredients and unsold products, but estimating the full financial impact requires reliable ingredient purchase costs and production cost information. | Record ingredient acquisition costs, model recipe costs, and calculate estimated monetary losses and margins. |
| **Predictive decision support** | Scheduled orders, daily summaries, report exports, and sales analytics support operational decisions. However, predictive demand forecasting and automatic purchasing recommendations are beyond the implemented scope. | Analyze sales trends over time and develop forecasting tools to support production volumes and procurement decisions. |

### 6.3. Planned Features Not Completed

The following requirements are outside the set of GitHub issues labeled **Sprint 4**. They are therefore not treated as completed under the final Sprint 4 scope assumed for this document.

| Requirement | Planned Functionality | Status and Reason for Deferral |
|---|---|---|
| **FR19** | AI-powered photo recognition for ingredient registration | The issue is currently marked *Won't Have*, rather than *Sprint 4*. Camera-based recognition would require an image-processing workflow, reliable recognition results, and additional validation. |
| **FR20** | Photo confirmation or retry before ingredient registration | This issue is not assigned to Sprint 4. It depends on a photo-recognition workflow and should be implemented alongside FR19 if that capability is introduced. |
| **FR33** | Dashboard of key inventory and sales indicators | The dashboard is an optional *Could Have* requirement without a Sprint 4 assignment. Existing reports and analytics cover specific information needs, while a unified dashboard remains an enhancement. |
| **FR37** | WhatsApp integration for low-stock and expiration notifications | Explicitly deferred from the current release. Integration would introduce third-party service setup, messaging policies, and ongoing maintenance. |
| **FR38** | NFC-based ingredient identification | Explicitly deferred from the current release. The feature would require NFC-compatible devices and an additional identification workflow. |

**Scope clarification:** FR34 (Scheduled Orders), FR35 (Ingredient Categorization), and FR36 (Sales Analytics) are **not** listed as incomplete features because their GitHub issues carry the **Sprint 4** label and are assumed completed here, alongside the other Sprint 4 requirements.

### 6.4. Future Enhancements

1. **Recipe-based stock automation.** Connect each finished product to its ingredients and automatically reduce raw-material inventory when production is recorded. This would strengthen the relationship between inventory, production, losses, and purchasing.
2. **Cost and profitability analysis.** Capture acquisition and production costs to extend existing sales analytics and loss reports with margins, waste costs, and more detailed financial indicators.
3. **Multi-bakery support and advanced roles.** Allow several bakery businesses to operate independently and manage administrator and employee permissions without exposing one bakery's records to another.
4. **Predictive planning.** Build on production, sales analytics, and scheduled orders to estimate demand, recommend production quantities, and identify future replenishment needs.
5. **Unified operational dashboard.** Implement FR33 to bring key stock, sales, production, and loss indicators together in one overview, with filters and historical comparisons.
6. **Additional data-entry and communication channels.** Reassess photo recognition and confirmation (FR19–FR20), WhatsApp alerts (FR37), and NFC identification (FR38) if user research demonstrates sufficient value to justify their integration and maintenance costs.

### 6.5. Conclusion

With the Sprint 4 requirements completed, Crumb offers an integrated foundation for managing a small bakery's inventory, production, sales, reporting, loss tracking, notifications, and user accounts. The remaining limitations mainly concern expanding the system beyond its initial operational context and increasing automation and analytical depth.

Future development should prioritize the connection between recipes and inventory movements, cost-aware reporting, stronger multi-user controls, and validation in realistic deployment conditions. These improvements would help Crumb evolve from an academic minimum viable product into a more scalable operational platform without losing its emphasis on clear, accessible workflows for small bakeries.


## 7. Project Management

## 7.1. Backlog

The complete product backlog (FR01–FR39, prioritised with MoSCoW) and the specification of each requirement, written with the requirements template and including its acceptance criteria, are in the [Activities](https://github.com/JANDRESMh2/Crumb/wiki/Activities) page.

Every requirement has its own GitHub issue, with a single owner and its tasks, tracked on the project board: https://github.com/users/JANDRESMh2/projects/15

The board carries the updated status of each item at the close of Sprint 4.



