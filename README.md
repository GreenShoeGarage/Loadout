# FI 061: Loadout

**Field Instrument 061: Loadout** is a single-file HTML/CSS/JS web app for preparing physical work: workshops, repair clinics, inspections, classes, site visits, pop-up booths, and field jobs.

Loadout is a local-first preflight checklist. It helps you decide whether you are ready to leave, teach, inspect, repair, stage, return, restock, and improve the next trip.

Current version: **v4.2**

---

## What it does

Loadout manages the practical details that often get scattered across notebooks, spreadsheets, text messages, and memory:

- What to bring
- What to stage
- What to pack
- What to put in the vehicle
- What to prepare
- What to print
- What to confirm
- What must come back
- What was missing, broken, unused, or consumed
- What should be changed next time

It is designed in the Field Instruments spirit: practical, local-first, portable, dependency-free, and useful from a browser without a server.

---

## Design principles

- **Single file:** one HTML file containing the app, styling, and JavaScript.
- **Local-first:** data is saved in the browser using localStorage.
- **No backend required:** no accounts, no cloud service, no database, no build tools.
- **Portable:** export and import JSON backups.
- **Field usable:** large action buttons, focused modes, print-friendly reports, and container labels.
- **Reusable:** templates, kits, and location profiles reduce setup time for recurring work.
- **Visible version number:** the current app version is displayed in the header.

---

## Quick start

1. Download or copy `loadout.html` or `fi061-loadout-v4.2.html`.
2. Open the file in a modern web browser.
3. Start with the included demo loadout or click **New Loadout**.
4. Add items, prep tasks, print/confirm items, owners, containers, and notes.
5. Use **Today**, **Plan**, **Staging Table**, **Containers**, **Owners**, **Library**, **Review**, **Reports**, and **Manage** to work through the loadout.
6. Use **Export JSON** to back up your data.

No installation is required.

---

## Main workflow

A typical Loadout workflow looks like this:

1. **Plan** the loadout.
2. Add or apply a **template**.
3. Add reusable **kits**.
4. Assign items to **containers**.
5. Use **Today Mode** to focus on what needs action now.
6. Use the **Staging Table** to move items through stages.
7. Use **Pack Mode** and **Return Mode** style actions inside the app to update item state quickly.
8. Print or export reports and labels.
9. After the event, use **Review** to record lessons learned.
10. Update templates, restock items, and repair damaged gear before the next use.

---

## Navigation

### Today

A focused command view for the current loadout. It highlights:

- Go / No-Go readiness
- Open critical issues
- Needs Attention items
- Packing and return progress
- Fast field actions

Use this when you are actively preparing, packing, or returning gear.

### Plan

The main editing area for loadout details, items, prep tasks, and print/confirm tasks.

Use this to define:

- Loadout title
- Type
- Date
- Location
- Owner
- Weather or condition notes
- Items
- Prep tasks
- Documents and confirmations

### Staging Table

The movement board for physical work. Items can move through stages such as:

- Needed
- Staged
- Packed
- In Vehicle
- On Site
- Returned

This view also includes a loadout movement map that shows where items are in the process.

### Containers

A container-first view of the loadout.

Examples:

- Red Tool Bag
- Yellow Bin
- AV Case
- Print Folder
- Laptop Bag
- Vehicle
- Leave Behind Box

Container cards summarize packing progress, return progress, critical items, and container contents.

### Owners

A responsibility view grouped by owner.

Use this to see who is responsible for which items, prep tasks, and print/confirm tasks.

### Library

The reusable setup area.

Includes:

- Built-in templates
- Saved templates
- Built-in kits
- Custom kits
- Location profiles

Use this section to make recurring jobs faster.

### Review

The after-action area.

Use this after the event/job to capture:

- Missing items
- Broken items
- Items that ran out
- Items that were overpacked
- Problems encountered
- Lessons learned
- Template improvements

### Reports

The reporting and printing center.

Includes tools for:

- Mission packets
- Packing manifests
- Return checklists
- Owner checklists
- Container labels
- Restock reports
- Repair reports
- Color reports
- Ink-saving reports
- Large-type field reports

### Manage

The administration area.

Includes:

- Archive and restore
- Safer import with preview
- JSON export/import
- CSV export/import
- Diagnostics/test harness
- Storage summary

---

## Core concepts

### Loadout

A loadout is one event, job, class, visit, inspection, workshop, or trip.

Each loadout can include:

- Items
- Prep tasks
- Print/confirm tasks
- Problems
- Lessons learned
- Location notes
- Owners
- Containers
- Review notes

### Item

An item is something physical or trackable.

Common fields include:

- Name
- Category
- Quantity
- Status
- Container
- Owner
- Checkpoint
- Critical flag
- Return-required flag
- Consumable flag
- Starting quantity
- Used quantity
- Restock threshold
- Condition
- Notes

### Prep task

A prep task is work that must happen before, during, or after the loadout.

Examples:

- Charge batteries
- Confirm venue access
- Print handouts
- Test projector
- Prepare demo files
- Pack extension cords
- Label bins

### Print / Confirm item

A print/confirm item is a document, packet, or confirmation that must be handled.

Examples:

- Sign-in sheet
- Floor plan
- Safety form
- Permission form
- Host confirmation
- Room access confirmation
- QR code printout

### Container

A container is a physical grouping or destination for items.

Examples:

- Tool Bag
- AV Case
- Vehicle
- Print Folder
- Site Table
- Leave Behind

### Kit

A kit is a reusable group of items that can be added to a loadout.

Examples:

- Soldering Kit
- AV Rescue Kit
- Safety Kit
- Inspection Kit
- Repair Intake Kit

### Template

A template is a reusable starting point for an entire loadout.

Examples:

- Repair Clinic
- Workshop/Class
- Facilities Inspection
- Maker Booth
- Field Measurement Visit

### Location profile

A reusable profile for a site or venue.

Useful fields:

- Address
- Parking notes
- Loading notes
- Power notes
- Wi-Fi notes
- Contact notes
- Known constraints

---

## Statuses and phases

### Common item statuses

- Needed
- Staged
- Packed
- In Vehicle
- On Site
- Used
- Returned
- Missing
- Damaged
- Left Behind

### Item condition

- Good
- Needs Refill
- Needs Repair
- Missing
- Damaged
- Retired

### Mission phases

- Plan
- Stage
- Pack
- Deploy
- Return
- Review

The app uses these states to calculate readiness, identify problems, and generate reports.

---

## Go / No-Go readiness

Loadout calculates readiness using item status and critical item resolution.

The app will show a **GO** or **NO-GO** style readiness indicator.

A loadout should generally remain **NO-GO** while critical items are unresolved.

Critical items are things that would block the event or job if missing, such as:

- Keys
- Laptop
- Projector adapter
- Safety glasses
- Required tool
- Permit
- Sign-in sheet
- Charged batteries

---

## Needs Attention

The Needs Attention system gathers problems into one place.

Examples:

- Critical item unresolved
- Blocked prep task
- Critical print/confirm item open
- Return-required item missing or damaged
- Consumable below restock threshold
- Duplicate item name
- Missing loadout date
- Missing loadout location
- Item without a container

Use this panel to decide what to fix next.

---

## Autosave

The app autosaves to browser localStorage.

The header shows a save indicator so you can see whether the current data is saved.

Important notes:

- Autosave is local to the browser and device.
- Clearing browser data can remove saved loadouts.
- Use **Export JSON** regularly for backups.
- Use **Import JSON** to restore or move data to another browser/device.

---

## Export and import

### JSON export

Use **Export JSON** to save a complete backup of your app data.

The JSON export may include:

- Active loadouts
- Archived loadouts
- Templates
- Kits
- Locations
- Restock/repair data
- App settings

### JSON import with preview

The Manage section supports safer import options:

- Replace everything
- Merge everything
- Import loadouts only
- Import templates only
- Import kits only

Use preview before applying an imported file.

### CSV export

CSV export is useful for spreadsheets.

Available exports include:

- Items
- Prep tasks
- Print/confirm list

### CSV item import

CSV item import can add items to the current loadout.

Recommended columns:

```csv
name,category,qty,container,critical,returnRequired,status,condition,owner,checkpoint,notes
```

Example:

```csv
name,category,qty,container,critical,returnRequired,status,condition,owner,checkpoint,notes
Extension Cord,Power,3,Yellow Bin,true,true,Needed,Good,Mike,Before,Bring long cords
Sign-in Sheet,Documents,1,Print Folder,true,false,Needed,Good,Sarah,Day Before,Print 25 copies
```

---

## Reports and printing

Loadout includes several report and packet options.

Possible outputs include:

- Color Mission Packet
- Packing Manifest
- Return Checklist
- Owner Checklist
- Restock / Repair Report
- Container Manifest
- Label Sheet
- Ink-saving packet
- Large-type field packet

### Printing reports

1. Go to **Reports**.
2. Choose the report or packet type.
3. Generate or export the report.
4. Use your browser print command.
5. Enable background graphics for best color output.

### Printing container labels

1. Go to **Reports**.
2. Choose the label sheet option.
3. Open or export the label sheet.
4. Click **Print Labels** on the label page.
5. Use portrait layout, default or minimum margins, and background graphics if you want the colored styling.

---

## Templates

Templates are reusable loadout starting points.

A template can include:

- Default items
- Prep tasks
- Print/confirm items
- Categories
- Containers
- Return requirements
- Critical items

Use templates for recurring work such as:

- Repair clinics
- Workshops
- Inspections
- Maker booths
- Field jobs
- AV setups

---

## Kits

Kits are reusable item groups that can be added to any loadout.

Use kits when the same group of items is needed across many loadouts.

Examples:

- Soldering Kit
- AV Rescue Kit
- Safety Kit
- First Aid Kit
- Inspection Kit
- Teaching Kit

---

## Location profiles

Location profiles save reusable site information.

Use them for recurring venues, buildings, classrooms, shops, or field sites.

A location profile can store reminders such as:

- Parking
- Loading dock
- Room access
- Power availability
- Wi-Fi
- Contact person
- Known issues

---

## Archive and restore

Use archive when you want to clean up the active loadout list without deleting history.

Archived loadouts can be:

- Restored
- Duplicated as a new active loadout
- Deleted permanently

Archive is useful for recurring classes, clinics, and inspections where old loadouts are reference material.

---

## Diagnostics

The Manage section includes a built-in diagnostics/test harness.

Diagnostics are intended to catch common regressions, including:

- Data structure validity
- Missing active loadout
- Export/import readiness
- Required arrays
- Duplicate IDs
- Version consistency

Use diagnostics after major changes or before sharing a new version.

---

## Browser support

Recommended browsers:

- Chrome
- Edge
- Firefox
- Safari

Because this is a local single-file app, some browser features may behave differently depending on security settings. If pop-up windows are blocked, exported report files are used as a fallback.

---

## Data safety

Loadout stores data locally in the browser.

Best practices:

- Export JSON backups regularly.
- Keep backup files somewhere safe.
- Export before trying a new app version.
- Export before clearing browser data.
- Use import preview when restoring data.

---

## Deployment

This app can be deployed as a static file.

Options:

- Open directly from your computer.
- Upload to a website as `loadout.html`.
- Host on any static web server.
- Place alongside other Field Instruments.

No build step is required.

---

## Development notes

The app is intentionally dependency-free.

When making changes:

- Keep it as a single HTML file.
- Do not add external scripts or remote fonts.
- Keep the version number visible in the UI.
- Preserve JSON import/export compatibility where possible.
- Run the built-in diagnostics after changes.
- Test autosave, import, export, reports, labels, and mobile layout.

---

## Suggested future improvements

Possible next enhancements:

- More refined mobile Today Mode
- Better drag-and-drop affordances
- More report layouts
- More label sizes
- Smarter template update workflow
- Better CSV conflict handling
- Optional QR code labels without external dependencies
- More sample templates and kits
- Keyboard shortcuts for field use
- Additional diagnostics

---

## Credits

**FI 061: Loadout**  
M.B. Parks, Green Shoe Garage  
© 2026. All rights reserved.
