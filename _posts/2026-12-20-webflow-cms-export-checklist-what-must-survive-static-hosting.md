---
layout: post
title: "Webflow CMS Export Checklist: What Must Survive Static Hosting"
description: "A practical Webflow CMS export checklist for preserving routes, assets, metadata, forms, and redirects before moving to static hosting."
date: 2026-12-20 07:38:36 +0000
categories: [tools, how-to]
tags: [webflow, cms, static-hosting, website-migration, exflow]
canonical_url: ""
image: "/assets/img/posts/2026-12-20-webflow-cms-export-checklist-what-must-survive-static-hosting/cover-d2020981e8c0.webp"
---

A Webflow CMS export is ready for static hosting only when it preserves the public routes people can reach, the files those routes need, and the services that static HTML cannot replace on its own. Start by inventorying collection URLs and dependencies; then use a platform-aware exporter such as [ExFlow's Webflow exporter](https://exflow.site/webflow) to create the static copy; finally, test it on the destination host before switching DNS.

That sequence matters because a visually correct home page can hide a missing article, a failed form, or a redirect that sends old traffic nowhere. The goal is not simply to download a folder. It is to make the published Webflow site portable without losing the reader paths that make it useful.

![Route map and CMS page cards prepared for static export](/assets/img/posts/2026-12-20-webflow-cms-export-checklist-what-must-survive-static-hosting/image-01-cddb5a9e83b8.webp)

## Make an inventory before you export

A CMS site is not just the Designer canvas. It is the set of public URLs produced from Collections: articles, case studies, team members, locations, product detail pages, pagination, category pages, and the assets each route requests. Capture a crawl or sitemap list while the current site is live. Add pages linked only from navigation, footer, campaign emails, and old social posts.

| Item | Record now | Why it matters after export |
| --- | --- | --- |
| Route | canonical URL and trailing-slash behavior | lets you compare the static host route-for-route |
| Collection template | collection name and representative items | exposes missing item pages |
| Asset | image, font, video, script, and CSS URL | catches path and lazy-load failures |
| Service | form, search, checkout, login, analytics | identifies work static files do not perform |
| Redirect | old path and intended destination | protects existing inbound links |

This inventory is also a useful boundary for a redesign. If schema changes are part of the project, validate the data shape before making the export the source of truth; this [Webflow schema test guide](https://tools-and-how-tos.github.io/2026/12/12/how-to-test-a-notion-to-webflow-schema-before-you-automate-it/) is a practical companion.

## Export the published site, not an imagined version

For a static handoff, begin with the public, published URL. ExFlow documents a Webflow workflow that can crawl public pages—including CMS collection pages—download HTML, CSS, JavaScript, images and media, rewrite asset URLs, and return a ZIP or sync to Git, S3, FTP, or its hosting option. Turn on the options that match the inventory, especially assets and all public pages.

That is a different job from copying a few design files. The portable deliverable should be a folder that opens without Webflow serving the page at request time. If versioned deployment is the reason for moving, pair this with the guide on how to [back up a Webflow CMS site to Git as static files](https://how-to.the-lean-ecommerce.com/2026/12/04/how-to-back-up-a-webflow-cms-site-to-git-as-static-files/).

Do not over-promise what an export does. ExFlow lists native form submissions, Ecommerce checkout, site search, password-protected pages, and the Editor as request-time Webflow services that need another solution once a site is static. For forms, a static page still needs a real endpoint and deliberate request format; [MDN's form guide](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Sending_and_retrieving_form_data) is a useful implementation reference.

## Test in this order: routes, assets, behavior, metadata

![Workshop-style test rig for links, images, and responsive pages](/assets/img/posts/2026-12-20-webflow-cms-export-checklist-what-must-survive-static-hosting/image-02-6f597a4e59cd.webp)

Put the export on a staging hostname first. Test the same URLs in the inventory rather than only clicking the top navigation.

1. **Routes:** Open representative CMS item URLs directly in a private window. Test an old shared URL too. A home page proves almost nothing about deep routes.
2. **Assets:** Inspect a long collection page at desktop and phone widths. Look for missing responsive images, fallback fonts, background media, and CSS-loaded assets.
3. **Behavior:** Try navigation, menus, accordions, tabs, sliders, lightboxes, embeds, and consent tooling. Mark every server-backed feature as replaced, intentionally removed, or still blocking.
4. **Metadata:** Compare title, description, canonical URL, social image, robots instructions, and structured data for important templates.
5. **Redirects:** Load retired URLs and verify the actual response path. A redirect spreadsheet is safer than a memory-based cleanup.

The same discipline applies beyond Webflow. This [Framer share-preview export check](https://how-to-blog.gitlab.io/2026/12/10/how-to-check-framer-share-previews-after-a-static-export/) shows why social metadata deserves direct inspection rather than an assumption.

## Decide what the static version is for

There are three sensible outcomes. For a **backup**, keep the ZIP, route inventory, and a private-host smoke test; replace nothing until recovery is needed. For a **client handoff**, include a deploy note, external-service list, domain/DNS owner, and the last verified build. For a **production move**, connect the destination, implement replacement services, set redirects, test the staged domain, then change DNS during a monitoring window.

![Static files moving into a version-controlled deployment tray](/assets/img/posts/2026-12-20-webflow-cms-export-checklist-what-must-survive-static-hosting/image-03-1dd261838d8e.webp)

For a production move, a Git destination makes the review point explicit: inspect a commit, deploy it to a preview, then promote it. For a simple archive, downloading the ZIP may be enough. The choice is operational, not ideological.

## A short failure-mode checklist

Before declaring success, ask: Can a visitor open a randomly chosen old CMS URL without first visiting the home page? Are collection images, custom fonts, and scripts loading from paths that exist on the new host? Has every form, search box, gated page, and checkout been replaced, removed, or deliberately kept on the original platform? Do canonical and social URLs point to the public domain rather than staging? Is there one owner for redirects and a rollback path?

If any answer is no, the export is a useful artifact, but not yet a safe production migration.

## Use the exporter as the repeatable step

Once the inventory and test card exist, re-exporting becomes far less dramatic. [ExFlow for Webflow](https://exflow.site/webflow) is designed for the repetitive step: turn a published Webflow site into static pages and assets, download it, or send it to a deployment destination. ExFlow also has dedicated paths for [Squarespace](https://exflow.site/squarespace) and [Framer](https://exflow.site/framer), but keep this checklist Webflow-specific—the service gaps are not identical.

A useful next action is simple: choose five high-value collection URLs, write them on the inventory card, and test those exact routes on a static preview before planning a full cutover.
