# Moving Inventory Template (customs packing list)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/wemove-best/moving-inventory-template)](https://github.com/wemove-best/moving-inventory-template/commits/main/)

A clean CSV template for the **customs inventory of personal effects** used in international moves. Files:

- [`inventory-template.csv`](inventory-template.csv) — column structure with 10 realistic example rows (replace or delete example rows with your own items).

Columns: `№,category,item,qty,value,box_or_pallet_no` (UTF-8, opens directly in Excel / Google Sheets / LibreOffice).

## Why a customs inventory is different from "a list for myself"

A customs inventory answers **"what is crossing the border and why is it personal effects?"** — the inspector bases risk analysis and inspection decisions on it.

Rules that prevent border holds:

1. **Category + quantity, not vague boxes.** Write `Kitchen — dinner plates — 12 pcs — box 1`, not "the whole kitchen in 3 boxes".
2. **Books, vinyl records and discs — item by item.** Author, title, year for every unit. Customs counts media separately.
3. **No evaluative adjectives.** Not "expensive antique dining set" — just facts: `wooden dining table — 1 pc.`, `dining chair — 6 pcs.`
4. **Value column is mainly for insurance and new goods.** A personal-effects inventory is quantitative; value is needed for **declared-value insurance** and for customs assessment on any *new* items that do not qualify for duty-free personal-use relief.
5. **Inventory mismatch = risk #1 at the border.** The most common cause of shipment holds is finding an item in a box that is not on the signed inventory. **Everything that travels is on the list; everything that stays behind is not packed.** Found an extra item after signing? Tell the mover **before loading** — corrections on site are free, corrections at the border cost days.

## How WeMove compiles your inventory (photo-based)

1. During packing the crew photographs each box **open (contents visible)**, then **closed with its number sticker**.
2. From those photos our team compiles the structured customs inventory (category, item, quantity, box number) for the destination customs package (e.g. Germany form 0350 or UK ToR declaration).
3. You review and **sign** the ready list. Our customs broker files it together with the declaration — you do not handle border paperwork yourself.

## Related guides

- [Inventory of personal effects for customs — WeMove tip](https://wemove.best/en/journal/tip-inventory-list-customs/) ([RU](https://wemove.best/journal/tip-inventory-list-customs/))
- [International Moving Guide](https://github.com/wemove-best/international-moving-guide) — country-specific customs rules (EN + RU).
- [Moving Volume Calculator](https://github.com/wemove-best/moving-volume-calculator) — estimate pallets/boxes for your inventory.

## About WeMove

WeMove ([wemove.best](https://wemove.best/)) — international moving and personal belongings shipping: official contract, photo-documented packing, customs clearance and door-to-door delivery (5+ years in moving, 500+ relocations). License: MIT.
