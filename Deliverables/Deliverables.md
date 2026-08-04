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

**Project constraints imposed by the course:**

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