---
layout: post
title: "WebAssembly Threads for RAW Previews: A COOP/COEP Deployment Checklist"
description: "Set up and test COOP and COEP for a threaded browser RAW preview, with a fallback that keeps uploads useful when isolation is unavailable."
date: 2026-12-22 05:30:55 +0000
categories: [tools, how-to]
tags: [webassembly, raw-images, browser-tools, web-workers, flashraw]
canonical_url: ""
image: "/assets/img/posts/2026-12-22-webassembly-threads-for-raw-previews-a-coop-coep-deployment-checklist/cover-f91cac3a3153.webp"
---

# WebAssembly Threads for RAW Previews: A COOP/COEP Deployment Checklist

A threaded browser RAW preview is worth shipping only if its hosting setup can support it cleanly. The practical answer is to make cross-origin isolation a deliberate deployment mode: test `crossOriginIsolated`, serve the required headers on the preview route, and keep a single-threaded or embedded-preview fallback for everyone else. That gives capable devices the fast path without making an upload form fragile.

[FlashRaw](https://flashraw.ybouane.com/) is one option for local RAW decoding in the browser: its JavaScript package supports browsers and workers, and its demo decodes files on the device. That does not mean every deployment should turn on threaded WebAssembly on day one. First decide whether the large-file speedup is important enough to own the header and third-party-asset constraints.

![Physical workflow for browser RAW decoder deployment](/assets/img/posts/2026-12-22-webassembly-threads-for-raw-previews-a-coop-coep-deployment-checklist/image-01-27209c5dbd62.webp)

## What you are enabling—and what you are not

WebAssembly threads commonly rely on `SharedArrayBuffer`. In the web platform, that means the document must be cross-origin isolated. The usual route is a `Cross-Origin-Opener-Policy: same-origin` response header plus an embedder policy such as `Cross-Origin-Embedder-Policy: require-corp`. [MDN's COOP reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Opener-Policy) explains the browsing-context separation, while its [COEP reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Embedder-Policy) covers the stricter treatment of cross-origin subresources.

Those headers do **not** make RAW decoding universally faster, and they do not prove a camera file is supported. They only make a browser environment eligible for features such as shared memory when the rest of the application and its resources meet the policy. Check the exact camera and compression variant against FlashRaw's [format matrix](https://github.com/ybouane/flashraw/blob/main/docs/formats.md) before promising that a customer file will open.

## The deployment decision in one table

| If your preview page has… | Start with… | Why |
| --- | --- | --- |
| Large files, an owned asset domain, and a controlled app shell | A worker plus a cross-origin-isolated threaded build | You can test both the header contract and the memory budget. |
| Third-party analytics, chat widgets, or remote images you cannot change | A worker without threads, then measure | COEP can block assets that lack the right CORS or resource policy. |
| A catalog upload where a quick visual confirmation is enough | Embedded-preview extraction first | It keeps the interaction useful before full decode is needed. |
| Unknown hosting behavior or an iframe integration | A feature-detected fallback | Do not make a failed isolation check look like a failed file upload. |

This is the same separation of concerns behind a [browser RAW decoder delivery checklist](https://tools-and-how-tos.github.io/2026/11/29/browser-raw-decoder-delivery-checklist-one-build-three-runtime-paths/): choose the runtime path before you optimize it. If your main concern is responsiveness rather than shared-memory threading, keep decoding in a worker; [moving that boundary](https://how-to.the-lean-ecommerce.com/2026/11/17/how-to-keep-a-browser-raw-preview-responsive-with-a-web-worker/) prevents expensive work from freezing the page even on the conservative path.

## A small header contract

Put the isolated viewer on its own route first, such as `/raw-preview/`, rather than flipping headers for an entire marketing site. A minimal server configuration looks like this:

```nginx
location /raw-preview/ {
  add_header Cross-Origin-Opener-Policy same-origin always;
  add_header Cross-Origin-Embedder-Policy require-corp always;
  try_files $uri $uri/ /raw-preview/index.html;
}
```

Treat this as a starting shape, not a copy-and-forget recipe. Your CDN, framework, service worker, fonts, images, WASM file, and analytics requests must still pass the resulting policy. `require-corp` can refuse cross-origin resources unless they are fetched with CORS or explicitly permit cross-origin embedding. Test the deployed response headers; a local development server is not evidence that production will behave the same way.

![Three-state cross-origin isolation test bench](/assets/img/posts/2026-12-22-webassembly-threads-for-raw-previews-a-coop-coep-deployment-checklist/image-02-7a7e56a4e384.webp)

## Run this three-state test before you announce the feature

Use a small fixture pack: one known-good camera file, one deliberately unsupported format or variant, and one oversized-but-permitted file that represents a real customer upload. Then record these outcomes.

1. **Isolation on:** load the production-like route and verify `window.crossOriginIsolated === true`. Decode in a worker; verify the preview appears and the main UI stays interactive.
2. **Isolation off:** remove or bypass the headers in a staging deployment. Your page should choose the non-threaded worker or embedded-preview path, explain the reduced capability plainly, and never claim the file is invalid merely because threads are unavailable.
3. **Resource failure:** intentionally serve one remote font, image, or script without the needed policy. Confirm you see the blocked resource in developer tools and have a concrete response: self-host it, configure CORS/CORP, defer it from the viewer, or remove it.

For the file side of the test, reuse the discipline from [a six-file RAW fixture ladder](https://how-to-blog.gitlab.io/2026/12/08/how-to-test-a-browser-raw-preview-with-a-six-file-fixture-ladder/). A preview that opens one familiar sample proves very little about camera coverage, memory use, or the failure message customers will see.

## Keep the fallback useful

A browser RAW tool needs two separate promises: “we can accept this file” and “we can render a full preview here.” The fallback may be an embedded preview, a single-threaded decode, or a clear handoff to a desktop workflow. The right choice depends on the job.

For example, a supplier-upload form can first show the embedded preview and metadata, then offer full development only after the browser passes its capability check. That is a stronger contract than hiding a spinner until a huge decode finishes. FlashRaw exposes both preview extraction and display-ready output paths; use the lighter path when the reader only needs a quick inspection. Its published [benchmarks](https://github.com/ybouane/flashraw/blob/main/docs/benchmarks.md) are useful for forming a test plan, but their results are tied to a defined corpus and machines—not a guarantee for your own camera mix.

![Fallback routing for a browser RAW decoder](/assets/img/posts/2026-12-22-webassembly-threads-for-raw-previews-a-coop-coep-deployment-checklist/image-03-5934577a5409.webp)

## The release receipt I would keep

Before shipping, save a short record with these fields:

- Viewer URL and the exact COOP/COEP response headers observed in production
- `crossOriginIsolated` result in each supported browser
- Worker, threaded, and fallback behavior for each fixture
- Every third-party resource that is loaded on the viewer route, plus its CORS/CORP decision
- Approximate file size, decode mode, and visible responsiveness result—not a borrowed benchmark number
- The human-facing message for unsupported files, policy failures, and memory pressure

This receipt turns a browser-only performance feature into something support and engineering can reproduce. It also complements the support planning in [a four-state browser RAW fallback plan](https://the-lean-ecommerce.gitlab.io/2026/11/07/browser-raw-upload-fallbacks-a-four-state-support-plan/): successful upload, preview available, preview deferred, and unsupported file are different states and deserve different copy.

## Ship the narrow route first

Start with one isolated RAW viewer route, one worker-based implementation, and one honest fallback. Verify the production headers and test resources before adding threads to every upload surface. If the isolation contract remains clean, evaluate [FlashRaw’s browser path](https://flashraw.ybouane.com/) against your own files and acceptance criteria; if it does not, a responsive worker and embedded preview are still a useful product.

The next action is simple: add `crossOriginIsolated` to your preview route’s release check and run the three-state test before you call WebAssembly threads a launch requirement.
