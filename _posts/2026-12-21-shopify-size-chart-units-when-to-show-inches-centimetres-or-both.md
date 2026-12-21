---
layout: post
title: "Shopify Size Chart Units: When to Show Inches, Centimetres, or Both"
description: "Choose inches, centimetres, or both for a Shopify size chart with a practical unit policy, conversion check, and shopper test."
date: 2026-12-21 13:32:29 +0000
categories: [tools, how-to]
tags: [shopify, size-chart, ecommerce, product-pages, apparel]
canonical_url: ""
image: "/assets/img/posts/2026-12-21-shopify-size-chart-units-when-to-show-inches-centimetres-or-both/cover-2d6e20c1031b.webp"
---

# Shopify Size Chart Units: When to Show Inches, Centimetres, or Both

A Shopify size chart should use the unit your shopper can measure in without doing mental arithmetic. For a mostly domestic catalog, one unit can be clearer; for an international audience, show a primary unit and offer a reliable conversion. The important part is that every number describes the same thing—either the garment or the body—not that the table has the most columns.

That distinction is where many charts go sideways. A customer measures their chest, compares it to a flat-lay garment width, then blames the chart. Before you add a second unit, make the measurement object and method obvious.

![Metric and imperial tape measures beside a garment guide](/assets/img/posts/2026-12-21-shopify-size-chart-units-when-to-show-inches-centimetres-or-both/image-01-965cd6fbee75.webp)

## Pick a unit policy before you build the table

There is no universally correct unit. There is a readable policy. Start with the market you ship to, then keep the policy consistent within one fit family. A size chart that quietly changes from inches to centimetres between a tee and its matching sweatshirt makes comparison harder than it needs to be.

| Store situation | Practical default | What to add |
| --- | --- | --- |
| One market where shoppers normally use inches | Inches | A centimetre toggle if you actively sell internationally |
| One market where shoppers normally use centimetres | Centimetres | Inches only when your support questions show demand |
| Meaningful shipping to both unit cultures | One primary unit plus a toggle | The same labels and measurement method in each view |
| Footwear or manufacturer-supplied sizing | Preserve the source system | A clear conversion note and the manufacturer size label |

Do not turn this into a precision contest. A converted value is useful for comparison; it does not make a garment fit identical across brands. Keep any fit note close to the chart: “relaxed fit,” “measure the garment flat,” or “use body measurement,” as appropriate.

For a refresher on choosing useful fields before the unit question even arises, see [How to Choose the Right Measurements for a Shopify Size Chart](https://tools-and-how-tos.github.io/2026/10/11/how-to-choose-the-right-measurements-for-a-shopify-size-chart/).

## Separate garment measurements from body measurements

This is the check that protects the rest of the chart. A garment measurement is taken from the item itself—often laid flat. A body measurement is taken around the person. They cannot share a column heading just because they both say “chest.”

A compact pattern for a garment chart is: `Chest width (garment, laid flat)` and `Length (garment, shoulder to hem)`. If shoppers need to choose from body measurements, say so directly and show where the tape goes. Do not expect a product photo to carry that instruction.

Supra Size Chart pairs a table with a labelled measurement guide, then lets a merchant reuse that guide across charts. Its [Shopify App Store listing](https://apps.shopify.com/supra-size-chart) also documents per-column units and in/cm conversion. That is a useful setup when the underlying measurement method stays fixed while the shopper changes units.

![Three physical product-page size-chart display options](/assets/img/posts/2026-12-21-shopify-size-chart-units-when-to-show-inches-centimetres-or-both/image-02-5622ee036c42.webp)

## Make conversion a view, not a second source of truth

If you publish both units, maintain one source measurement and derive the other. Copying two manually maintained columns invites drift during an update. A quick example: if a flat chest width changes after a pattern revision, update the source value once, then confirm the converted view changes with it.

Use sensible display precision. Centimetres with one decimal place and inches with one decimal place are usually easier to scan than a long string of digits. More decimals imply a promise the measuring method may not support. Round consistently across the table.

A practical conversion check takes less than a minute:

1. Pick the smallest, middle, and largest size.
2. Compare the source value with the displayed alternate unit.
3. Confirm the measurement label, note, and guide describe the same object in both views.
4. Test the switch on a phone, where a wide table and a unit control have the least room to coexist.

That test belongs beside your normal chart coverage check. If the same chart covers related products, first make sure those products truly share a fit family; [this guide to splitting size charts by fit family](https://tools-and-how-tos.github.io/2026/10/18/how-to-split-shopify-size-charts-by-fit-family/) is a useful boundary.

## Put the chart where a shopper can use it

A perfect conversion hidden behind an obscure interaction still creates sizing questions. For a short chart with a critical measurement note, an inline table keeps the decision visible. An accordion can work when the product page is already dense. A modal gives a larger reading area, but the trigger needs an explicit label such as “Size guide,” not a vague icon.

Supra Size Chart supports inline, accordion, and modal display through a theme app block, so the presentation can follow the product template instead of being pasted into product-description HTML. Shopify describes metaobjects as structured entries with defined fields that can be managed in the admin and accessed in themes; that structure is a better long-term home for reusable catalog information than duplicated prose. See Shopify’s [metaobjects overview](https://help.shopify.com/en/manual/custom-data/metaobjects) for the underlying model.

![Size-chart quality assurance kit with a garment guide and checklist](/assets/img/posts/2026-12-21-shopify-size-chart-units-when-to-show-inches-centimetres-or-both/image-03-9908c5e0af72.webp)

## Run a shopper test before you ship the chart

Open the product page as if you do not know the catalog. Can you answer these in under 30 seconds?

- Am I measuring my body or the garment?
- Where exactly do I place the tape?
- Which unit am I reading, and can I change it if needed?
- Does this product share the chart because it has the same fit, not merely the same product type?
- Can I reach the chart on a phone without losing my place in the variant selector?

If one answer is “not quite,” fix that before expanding the rule. A rule-based system is powerful because it can apply a chart by product, collection, product type, vendor, or tag; it can also spread a confusing chart very efficiently. Use [a size-chart rule audit](https://tools-and-how-tos.github.io/2026/10/30/how-to-audit-shopify-size-chart-rules-before-a-catalog-launch/) before a collection-wide rollout, then spot-check a small sample of live product pages.

## Build the simplest chart your shoppers can trust

For a domestic store, that may be one unit, one clear measurement guide, and a fit note. For an international store, it may be a primary unit plus an optional conversion. In both cases, keep the measurement object, labels, and rounding stable.

If your existing tables live in product descriptions, [Supra Size Chart](https://supra-size-chart.sktch.io/) can centralize them, assign them by catalog rules, and retain the data as Shopify metaobjects with CSV or JSON export. Start with one high-traffic fit family, test the chart on mobile, and only then extend the rule across the catalog.

For the next pre-launch pass, pair this with the [Shopify 3D capture preflight](https://tools-and-how-tos.github.io/2026/12/20/shopify-3d-capture-preflight-check-these-6-things-before-you-scan/) to make sure product information is just as decision-ready as product media.
