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
| FR13 | The Crumb system shall provide the bakery administrator with the ability to register the daily sales of baked products within 3 seconds. | Must |
| FR14 | As soon as the daily sales are registered, the Crumb system shall calculate the quantity of unsold products for that day within 2 seconds. | Must |
| FR15 | The Crumb system shall be able to import from an Excel/spreadsheet file all the ingredient records it contains within 10 seconds. | Must |
| FR16 | The Crumb system shall be able to export towards an Excel or PDF file the inventory report within 10 seconds. | Must |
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
| FR31 | The Crumb system should provide the bakery administrator with the ability to register a user account and subsequently authenticate with it, within 3 seconds. | Should |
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

# 3. Link video: https://canva.link/0hqb3htiih4x3bx

# 4. Document Link: https://docs.google.com/document/d/1x63MDxlwIHS83-htHFItihAIOuoU99BDtHPsGL6RofA/edit?usp=sharing


**Proposed core entities and relationships:** Bakery, User, Ingredient, UnitOfMeasure, IngredientCategory, StockMovement, AlertConfiguration, Product, ProductionRecord, SalesRecord, UnsoldRecord, LossRecord, ScheduledOrder, ScheduledOrderItem, NotificationPreference, ActivityLog, BarcodeIdentifier, and NFCIdentifier. One Bakery has many Users, Ingredients, Products, and operational records. One Ingredient has many StockMovements and may belong to one IngredientCategory. One ProductionRecord and one SalesRecord reference one Product. One ScheduledOrder has many ScheduledOrderItems.