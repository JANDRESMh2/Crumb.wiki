# Activities

## 1 Working Team

| Name | GitHub | Role (Sprint 1) |
|---|---|---|
| Isabella Hernández Posada | @IsaHernandezPosada | Scrum Master |
| Isabela Ruiz de la Ossa | @SailBliss | Developer |
| Jose Andres Mendoza | @JANDRESMh2 | Developer |
| Juan Manuel Ramirez Wilches | @Juanrw7 | Developer |
## 2 Product Vision Board

<img width="1920" height="1080" alt="1" src="https://github.com/user-attachments/assets/d4edc8f2-3702-419c-880d-48b66065a22b" />

## 3 Requirements Prioritisation (MoSCoW)
| ID | Functionality / Characteristic | Priority |
| --- | --- | --- |
| FR01 | Ingredient registration (name, quantity, unit, expiration date) | Must |
| FR02 | Unit of measure management (kg, g, units, liters) | Must |
| FR03 | Ingredient editing | Must |
| FR04 | Ingredient deletion | Must |
| FR05 | Current inventory viewing | Must |
| FR06 | Expiration alerts | Must |
| FR07 | Stock in (purchase registration) | Must |
| FR08 | Stock consumption registration | Must |
| FR09 | Business profile setup (bakery information) | Must |
| FR10 | Low stock threshold configuration | Must |
| FR11 | Low stock alerts | Must |
| FR12 | Daily production registration | Must |
| FR13 | Daily sales registration | Must |
| FR14 | Automatic unsold product calculation | Must |
| FR15 | Inventory import from Excel/spreadsheet | Must |
| FR16a| Report export to Excel | Must |
| FR16b| Report export to PDF | Must |
| FR17 | Barcode scanning for ingredient registration | Should |
| FR18 | Auto-fill product data from barcode scan | Should |
| FR19 | AI-powered photo recognition for ingredient registration | Should |
| FR20 | Photo confirmation/retry before registering | Should |
| FR21 | Import error validation | Should |
| FR22 | Search functionality | Should |
| FR23 | Manual inventory correction | Should |
| FR24 | Expiration date range filter | Should |
| FR25 | History tracking (production and sales) | Should |
| FR26 | Loss reporting (expired ingredients and overproduction) | Should |
| FR27 | Automatic daily closing summary | Should |
| FR28 | User activity log | Should |
| FR29 | Notification preferences | Should |
| FR30 | Business profile editing | Should |
| FR31a | User registration | Should |
| FR31b | User authentication | Should|
| FR32 | Password recovery | Should |
| FR33 | Dashboard | Could |
| FR34 | Scheduled Orders | Could |
| FR35 | Ingredient categorization | Could |
| FR36 | Sales analytics (best-selling products) | Could |
| FR37 | Integration with WhatsApp | Won't (now) |
| FR38 | NFC stickers | Won't (now) |
## 4 Requirements Specification (Using template)

| ID | Requirement | Priority |
| --- | --- | --- |
| FR01 | The Crumb system **shall provide** the bakery administrator with the ability to register a new ingredient, including its name, quantity, unit of measure, and expiration date, within 3 seconds. | Must |
| FR02 | The Crumb system shall provide the bakery administrator with the ability to select the unit of measure (kilograms, grams, units, or liters) for each ingredient at the moment of registration, restricting the selection to those four supported units, within 2 seconds. | Must |
| FR03 | The Crumb system **shall provide** the bakery administrator with the ability to edit the data of an existing ingredient within 3 seconds. | Must |
| FR04 | The Crumb system **shall provide** the bakery administrator with the ability to delete an existing ingredient from the inventory within 2 seconds. | Must |
| FR05 | The Crumb system **shall provide** the bakery administrator with the ability to view all the ingredients currently registered in the inventory within 3 seconds. | Must |
| FR06 | While an ingredient's expiration date is within the configured alert threshold, the Crumb system **shall display** an expiration alert to the bakery administrator within 2 seconds. | Must |
| FR07 | The Crumb system **shall provide** the bakery administrator with the ability to register a stock-in movement (ingredient purchase) within 3 seconds. | Must |
| FR08 | The Crumb system **shall provide** the bakery administrator with the ability to register the consumption of an ingredient within 3 seconds. | Must |
| FR09 | The Crumb system **shall provide** the bakery administrator with the ability to register the bakery's business profile information (name, address, contact data) during initial setup, in which at least the bakery name and address are required to complete the setup. | Must |
| FR10 | The Crumb system shall provide the bakery administrator with the ability to configure the low-stock threshold for each ingredient, accepting only numeric values greater than zero. | Must |
| FR11 | While an ingredient's quantity is below its configured low-stock threshold, the Crumb system **shall display** a low-stock alert to the bakery administrator within 2 seconds. | Must |
| FR12 | The Crumb system **shall provide** the bakery administrator with the ability to register the daily production of baked products within 3 seconds. | Must |
| FR13 | The Crumb system **shall provide** the bakery administrator with the ability to register the daily sales of baked products within 3 seconds. | Must |
| FR14 | As soon as the daily sales are registered, the Crumb system **shall calculate** the quantity of unsold products for that day within 2 seconds. | Must |
| FR15 | The Crumb system **shall be able to import** from an Excel/spreadsheet file all the ingredient records it contains within 10 seconds. | Must |
| FR16a | The Crumb system shall be able to export towards an Excel file the inventory report within 10 seconds. | Must |
| FR16b | The Crumb system shall be able to export towards a PDF file the inventory report within 10 seconds. | Must |
| FR17 | The Crumb system **should be able to import** from a barcode scanner the ingredient's identification data during registration within 2 seconds. | Should |
| FR18 | As soon as a barcode is scanned, the Crumb system **should auto-fill** the ingredient's registration fields within 2 seconds. | Should |
| FR19 | The Crumb system **should provide** the bakery administrator with the ability to register an ingredient by taking a photo, using AI-powered recognition to identify it, within 5 seconds. | Should |
| FR20 | After an ingredient photo is recognized, the Crumb system **should provide** the bakery administrator with the ability to confirm or retake the photo before completing the registration within 2 seconds. | Should |
| FR21 | While importing an Excel/spreadsheet file, the Crumb system **should validate** each record, flagging any record with missing or invalid fields, within 5 seconds per file. | Should |
| FR22 | The Crumb system **should provide** the bakery administrator with the ability to search an ingredient or product by name within 2 seconds. | Should |
| FR23 | The Crumb system **should provide** the bakery administrator with the ability to manually correct the quantity of an ingredient in the inventory, logging the change with date, user, and reason, within 3 seconds. | Should |
| FR24 | The Crumb system **should provide** the bakery administrator with the ability to filter the ingredients between a start date and an end expiration date within 2 seconds. | Should |
| FR25 | The Crumb system **should provide** the bakery administrator with the ability to view the history of all the production and sales records within 3 seconds. | Should |
| FR26 | The Crumb system **should provide** the bakery administrator with the ability to view a loss report of expired ingredients and overproduced items within 3 seconds. | Should |
| FR27 | As soon as the business day ends, the Crumb system **should generate** an automatic daily closing summary within 5 seconds. | Should |
| FR28 | The Crumb system **should record** each action performed by the bakery administrator in an activity log, including the date, time, and type of action performed, within 1 second of the action. | Should |
| FR29 | The Crumb system **should provide** the bakery administrator with the ability to configure the notification preferences for each alert type available in the system, within 2 seconds. | Should |
| FR30 | The Crumb system should provide the bakery administrator with the ability to edit the bakery's business profile information within 3 seconds. | Should |
| FR31a | The Crumb system should provide the bakery administrator with the ability to register a user account within 3 seconds. | Should |
| FR31b | The Crumb system should provide the bakery administrator with the ability to authenticate using the registered account within 3 seconds. | Should |
| FR32 | The Crumb system **should provide** the bakery administrator with the ability to recover the account password within 3 seconds. | Should |
| FR33 | The Crumb system **could provide** the bakery administrator with the ability to view a dashboard summarizing the bakery's key inventory and sales indicators within 3 seconds. | Could |
| FR34 | The Crumb system **could provide** the bakery administrator with the ability to schedule a future order of ingredients at least 24 hours in advance. | Could |
| FR35 | The Crumb system **could provide** the bakery administrator with the ability to categorize each ingredient by type, using a predefined list of categories, within 2 seconds. | Could |
| FR36 | The Crumb system **could provide** the bakery administrator with the ability to view sales analytics identifying the best-selling products within a selected period. | Could |
| FR37 | The Crumb system **won't be able to integrate** towards WhatsApp all the low-stock and expiration notifications, in this version of the project. | Won't (now) |
| FR38 | The Crumb system **won't be able to identify** from NFC stickers each ingredient's data, in this version of the project. | Won't (now) |


## Component Diagram
<img width="876" height="271" alt="image" src="https://github.com/user-attachments/assets/a1c6194c-e524-4a04-b033-1230a852998d" />

## Data Model / Relational Diagram
<img width="1536" height="844" alt="image" src="https://github.com/user-attachments/assets/cdcc8faa-e142-48d1-ae23-67272f00d8b8" />

## Deployment Diagram
<img width="1233" height="652" alt="image" src="https://github.com/user-attachments/assets/9cee37bf-973c-4116-a5c5-7b879ce02a6c" />


## EXCEL 

[Crumb_Evaluacion_Usabilidad_UX_con_Evaluacion_Cruzada_BidHaus.xlsx](https://github.com/user-attachments/files/32527825/Crumb_Evaluacion_Usabilidad_UX_con_Evaluacion_Cruzada_BidHaus.xlsx)

