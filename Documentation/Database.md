# Database

The app uses the SQLite library in iOS. The file is `Application Support/BosvoroGarage/garage.sqlite` in the app container. Photos are in `Attachments/` next to it.

## Settings

- Foreign keys on, WAL journal, `synchronous = FULL`
- iOS file protection `completeUnlessOpen`; there is **no separate database encryption**
- `quick_check` at start; on a problem the app shows an error and leaves the data untouched. See [Damaged database](Backup-Restore.md#damaged-database)

## Conventions

| Type | Stored as |
| --- | --- |
| ID | UUID text |
| Moment | Integer, milliseconds since 1970 |
| Day without a time | Since V1.1.1 `CalendarDay`: 12:00:00.777 UTC of that calendar day, so it is the same day in every time zone. The columns are in `Record.days`. An older value is a moment; it is read as before and becomes a day when the record is edited |
| Recurring payments | The days of a recurring expense are midnight where they were entered, or midnight UTC where that could be two days; `RecurringExpense.day` reads the same day in every time zone |
| Money | Integer, hundredths of the chosen currency. Changing the currency converts every column in `Schema.moneyColumns` in one transaction (`Domain/CurrencyChange.swift`) |
| Enum | Text |
| Boolean | 0 or 1 |

Distances are always kilometers, fuel liters, and temperatures °C. `UnitSystem` converts only when showing and entering.

`recurring_expenses.payment_day` holds the day of the month when `start_date` is in a shorter month, such as 31 for a series that now starts on February 28.

## Tables (schema version 16)

| Table | Purpose | When its parent is deleted |
| --- | --- | --- |
| `schema_migrations` | Applied migrations | – |
| `app_settings` | Drafts, the currency and other key/value data | – |
| `vehicles` | Vehicles, prices, seller | – |
| `inspections` | Inspection, cost estimate, decision | Deleted with vehicle |
| `inspection_sections` | Copied template sections | Deleted with inspection |
| `inspection_items` | Copied template items and results | Deleted with inspection |
| `defects` | Defects | Deleted with vehicle; kept without link when the inspection goes |
| `diagnostic_sessions` | OBD2 sessions | Same as defects |
| `scan_originals` | The original of a scan with the adapter, as JSON with a SHA-256. Written once; a trigger refuses every change. No VIN or mileage | Deleted with session |
| `diagnostic_codes`, `diagnostic_measurements`, `diagnostic_monitors` | Session contents | Deleted with session |
| `maintenance_records` | Completed work | Deleted with vehicle |
| `maintenance_tasks` | Planned work | Deleted with vehicle |
| `maintenance_reminders` | Reminder per task | Deleted with task |
| `attachments` | Photo file name, caption and owner | Removed by trigger |
| `vehicle_specs` | Specifications, one row per vehicle | Deleted with vehicle |
| `tire_sets` | Tire sets; tread depths in tenths of a millimeter | Deleted with vehicle |
| `service_templates` | Own standard services, for all vehicles | – |
| `mileage_entries` | Readings entered by hand, or by changing the mileage of a vehicle | Deleted with vehicle |
| `mileage_checks` | Verified or ignored readings, per source | Deleted with vehicle, by trigger with the source, or by the app when the mileage or the day of that reading changes |
| `mileage_corrections` | Old and new value with the reason | Deleted with vehicle |
| `tire_mounts` | Every period a tire set was on the car | Deleted with vehicle; kept when the set is deleted |
| `parts` | Parts and fluids; quantities in thousandths of the unit | Cannot be deleted while used |
| `part_vehicles` | Which cars a part fits | Deleted with part or vehicle |
| `stock_movements` | Stock in, out and corrections | Deleted with part |
| `part_usages` | Parts needed, reserved or used in work, with the price at that time | Deleted with the work; used parts become a stock-out, or return to stock if you choose that |
| `stock_log` | Readable history of every stock change | Deleted with part |
| `tools` | Tools, status and loan | Kept when the vehicle in `cost_vehicle_id` is deleted |
| `tool_events` | Maintenance, inspection, calibration and loans | Deleted with tool |
| `procedures`, `procedure_steps` | Instructions and their steps | Steps deleted with procedure |
| `procedure_vehicles` | Cars an instruction is for | Deleted with procedure or vehicle |
| `procedure_revisions` | Frozen copy of every revision | Deleted with procedure |
| `tool_links` | Tools needed for work | Deleted with the work; a linked tool can only be retired |
| `projects`, `project_tasks` | Projects and their tasks | Deleted with vehicle; parts used stay used |
| `modifications` | Modifications and wishlist | Deleted with vehicle |
| `accidents` | Damage and insurance claims | Deleted with vehicle; linked repairs are kept |
| `trip_templates`, `trip_template_items` | Own check templates | Items deleted with template |
| `trip_checks`, `trip_check_items` | Pre-trip checks | Deleted with vehicle |
| `fuel_entries` | Refills | Deleted with vehicle |
| `expenses` | One-off payments and confirmed terms | Deleted with vehicle |
| `recurring_expenses` | Recurring expenses | Deleted with vehicle; payments stay when only the recurrence is deleted |

Unique constraints ensure that one inspection item leads to at most one defect, maintenance record and task.

## Migrations

Migrations are in `Database/Schema.swift` and, from version 4, `Database/SchemaV3.swift`. Each one runs in a transaction together with its row in `schema_migrations`, so a failed migration leaves the old version intact. The app refuses a database that is newer than itself.

| Version | Change |
| --- | --- |
| 1 | First version |
| 2 | `maintenance_records`: `extra_categories` (comma-separated, next to the main `category`) and `other_work` (free text, one job per line) |
| 3 | New tables `vehicle_specs`, `tire_sets` and `service_templates` |
| 4 | New tables `mileage_entries`, `mileage_checks`, `mileage_corrections` and `tire_mounts`; mileage of an inspection and at purchase; `vehicles.base_mileage` keeps the mileage from before the history, without a date |
| 5 | New tables `parts`, `part_vehicles`, `stock_movements`, `stock_log` and `part_usages`; `maintenance_records.inventory_cost` |
| 6 | New tables `tools` and `tool_events` |
| 7 | New tables `procedures`, `procedure_steps`, `procedure_vehicles`, `procedure_revisions` and `tool_links`; `part_usages.procedure_id` |
| 8 | New tables `projects` and `project_tasks`; `project_id` on `part_usages`, `tool_links`, `defects` and `maintenance_records` (unique); `attachments.stage` |
| 9 | New tables `modifications` and `accidents`; `modification_id` on `part_usages` and `tool_links`; `accident_id` on `defects`, `projects` and `maintenance_records` |
| 10 | New tables `trip_templates`, `trip_template_items`, `trip_checks` and `trip_check_items`; `defects.trip_item_id` (unique) and `vehicles.trip_interval_days` |
| 11 | New tables `fuel_entries`, `expenses` (one row per term) and `recurring_expenses`; `vehicles.current_value` and `value_date`; `defects.costs_elsewhere` |
| 12 | `vehicles.labels`: own labels, separated by commas |
| 13 | `parts.barcode`: EAN or another code of the packaging; a UPC is stored as an EAN-13 |
| 14 | `parts.shop_number` and `parts.shop_page`: item number and page of the part on Autodoc |
| 15 | New table `scan_originals`: what the app read from the car, apart from the session that can be edited |
| 16 | `payment_day` in `recurring_expenses`: the day of the month of a payment, apart from the next due date. Empty for existing rows |

To change the schema:

1. Add a new `Migration` with the next version. Never edit a released one.
2. Update the models, `Schema.tables` for new tables (parents before children) and `GarageStore.recordTypes`.
3. Add a test that migrates existing data.
