# Shopify Catalog Safety Templates & Checklists (Free / MIT)

Clean, ready-to-use CSV templates and pre-import safety checklists for Shopify store operators, operations managers, and agencies handling supplier price lists, wholesale case packs, seasonal sales, and large product CSV imports.

No login, no macros, no paywalls — copy the CSV templates straight into Excel or Google Sheets, or test your own files 100% locally in your browser.

---

## Included Templates

| File | Purpose | Free Browser Validator (100% Local) |
|---|---|---|
| [`templates/supplier-case-pack-to-unit-cost.csv`](templates/supplier-case-pack-to-unit-cost.csv) | Convert wholesale case/carton prices (`$39 / case of 6`) into per-unit Shopify `Cost per item`, catch hidden pack-size shrinks (`6 → 4`), and hold zero-pack rows | [Case-Pack & FX to Unit Cost Converter](https://revise.unkrypt.com/tools/case-cost-converter) |
| [`templates/pre-sale-margin-guard.csv`](templates/pre-sale-margin-guard.csv) | Check supplier cost hikes and storewide sale discounts (e.g., 15%–25% OFF) before launch to catch below-cost SKUs and compute minimum safe selling prices | [Pre-Flight Margin & Max-Safe-Discount Simulator](https://revise.unkrypt.com/tools/margin-simulator) |
| [`templates/shopify-product-csv-clean-baseline.csv`](templates/shopify-product-csv-clean-baseline.csv) | Validated Shopify Product CSV header & multi-image row baseline to avoid `Invalid CSV header`, duplicate SKUs, inverted compare-at prices, and accidental zero-stock overwrites | [Shopify Product CSV Safety Checker](https://revise.unkrypt.com/tools/csv-checker) |

---

## Pre-Import Safety Checklist (6 Mistakes That Break Live Stores)

1. **Separate `Cost per item` updates from inventory columns.** Never leave a blank or `0` `Variant Inventory Qty` column in a price-only CSV upload.
2. **Check pack size, not just case price.** A flat `$36` case that shrinks from `6` units to `4` units is a hidden **+50% unit-cost increase** (`$6.00 → $9.00`).
3. **Hold rows with missing or `0` pack sizes.** Never divide by zero or import a case price directly into Shopify `Cost per item`.
4. **Verify `Handle` continuity and SKU uniqueness.** Changing a `Handle` creates duplicate products instead of updating existing ones; duplicate SKUs break POS and warehouse sync.
5. **Compute max safe discount % before any sale.** Even a 15% storewide promo can push recently hiked SKUs below cost.
6. **Avoid blind CSV re-imports for rollback.** Re-importing an old export overwrites any manual price, tag, or stock edits your team made afterwards.

---

## Practical Guides (No Sign-Up Required)

- [Shopify CSV Import Errors Checklist: 6 Mistakes to Catch Before Upload](https://revise.unkrypt.com/guides/shopify-csv-import-errors-checklist)
- [How to Fix Shopify "Invalid CSV header" & Encoding Errors](https://revise.unkrypt.com/guides/shopify-invalid-csv-header-fix)
- [Case Price to Unit Cost: What to Check Before Updating Shopify](https://revise.unkrypt.com/guides/case-price-to-unit-cost)
- [How to Prevent Below-Cost SKUs Before a Shopify Sale](https://revise.unkrypt.com/guides/prevent-below-cost-skus-before-shopify-sale)
- [How to Undo a Shopify Bulk Edit Safely Without Overwriting Newer Changes](https://revise.unkrypt.com/guides/undo-shopify-bulk-edit-safely)

---

## Optional Automation

If your team repeats these supplier PDF/Excel cost updates, margin checks, stock syncs, or bulk edits every month, we also build **[Revise: Cost, Stock & Bulk](https://revise.unkrypt.com/)** (Free forever plan `$0/month` for up to 5 documents / 300 rows; paid plans from `$9/month` with a 30-day free trial).

## License

MIT License — free to use, fork, and adapt for internal store operations or client agency SOPs.
