# Inspection template

File: `Sources/BosvoroGarage/Resources/InspectionTemplates/used-car-inspection-en-v1.json`
ID `used-car-inspection-en`, version 1, 24 sections, 350 entries.

| Type | Count | Meaning |
| --- | ---: | --- |
| `check` | 236 | Pass, Fail or N/A |
| `measurement` | 18 | Check with a measured value |
| `redFlag` | 20 | Warning sign; "Found" is always a critical finding |
| `task` | 46 | To-do that is ticked off |
| **Checklist items** | **320** | |
| `field` | 30 | Points to data entered elsewhere, such as the VIN or costs |

## Progress

- Checks, measurements and red flags count towards progress: 274 items, minus those that do not apply to the transmission.
- Tasks are left out, so ticking off a to-do does not make a technical inspection look further along.
- N/A counts as handled, but not in the Pass percentage.
- Without any Pass or Fail, no Pass percentage is shown.

## Languages

The app uses the English template. `used-car-inspection-nl-v1.json` has the same IDs and is only used to convert inspections from before the English app: a text is replaced when it still equals the Dutch template, everything else stays. `report-names-nl.json` holds the Dutch names. Other languages come from `Resources/Languages`. A test checks that the structures are the same.

## Versions

A new inspection copies all sections and items into the database, together with the template ID and version. A later template therefore never changes an existing inspection.

To publish a new version, add a new file ending in `-v2.json` with `"version": 2`, point `InspectionTemplate.bundled()` to it, and update the expected counts in the tests. Keep the ID of an item that has the same meaning; give an item with a new meaning a new ID.

## Item fields

Required: `id`, `order`, `name`, `type`, `severity`, `instructions`.
Optional: `explanation`, `location`, `symptoms`, `group`, `measurement`, `unit`, `maintenanceCategory`, `appliesTo`.

The template is validated when it loads. Problems such as duplicate IDs stop it from being used.

## Example photos

Folder: `Sources/BosvoroGarage/Resources/ExamplePhotos`

`examples.json` lists the photos (caption, maker, licence, source page) and links them to item IDs. It is separate from the template, so existing inspections show the photos too and changing them does not need a new template version.

The photos come from Wikimedia Commons and were reduced to at most 960 pixels. Checks without a clear, correct example have no photo. To add one, use a free licence that allows commercial use and changes, place the JPEG (at most 400 KB) in the folder and add it to `examples.json`. The tests check the rest.
