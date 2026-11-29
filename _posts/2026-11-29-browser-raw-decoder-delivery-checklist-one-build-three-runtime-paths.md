---
layout: post
title: "Browser RAW Decoder Delivery Checklist: One Build, Three Runtime Paths"
description: "Ship a browser RAW decoder with a clear local, worker, and fallback path—without overstating support or blocking every user."
date: 2026-11-29 20:27:11 +0000
categories: [tools, how-to]
tags: [raw, webassembly, web-workers, image-processing, browser-tools]
canonical_url: ""
image: "/assets/img/posts/2026-11-29-browser-raw-decoder-delivery-checklist-one-build-three-runtime-paths/cover-5603aa30d8e1.webp"
---

A browser RAW decoder should ship as three explicit runtime paths: a small local path for ordinary files, a worker path for slow work, and an honest fallback when the browser cannot meet the job. That keeps the page responsive without pretending every camera, device, or hosting setup behaves the same. [FlashRaw](https://flashraw.ybouane.com/) is useful here because its JavaScript package supports browser, worker, and Node.js use—but the deployment contract is still yours to design.

![Three runtime routes for processing RAW files](/assets/img/posts/2026-11-29-browser-raw-decoder-delivery-checklist-one-build-three-runtime-paths/image-01-16418b37c16f.webp)

## Start with the promise, not the decoder

Before writing an import button, decide what a successful upload means. Is the goal an embedded preview, sensor metadata, a display-ready RGB image, or a full edit-ready render? These are different workloads. A quick embedded preview can be the right first response; a full RAW-to-sRGB conversion is a different promise with different memory, colour, and wait-time consequences.

Treat support as a matrix, too. FlashRaw's [format documentation](https://github.com/ybouane/flashraw/blob/main/docs/formats.md) tracks support by format and mode—not merely by filename extension. A CR3 or DNG suffix is not an acceptance test. Put the exact camera files and compression modes you intend to support in your release fixture pack.

## Pick one of three runtime paths

The practical rule is simple: keep the first useful interaction on the main thread; move sustained decoding off it; send work elsewhere only when local capability or policy says so.

| Path | Use it when | What the user should see |
| --- | --- | --- |
| Main-thread local preview | Files are small and you can return a preview or metadata quickly | A responsive picker and an immediate, clearly labelled preview |
| Web Worker decode | Full decode or development may take long enough to interrupt scrolling or controls | Progress, cancellation, and a preview that arrives without freezing the page |
| Server or desktop fallback | Device memory, format support, browser policy, or output requirements do not fit the local path | A direct explanation of what failed and a safe next action |

A worker is not a magic performance switch. It protects interaction quality by moving work away from the UI thread. You still need a file-size ceiling, cancellation, error reporting, and a result contract. If you transfer an `ArrayBuffer`, do not expect the sending side to keep using it; if you copy instead, account for the extra memory.

This boundary is worth writing down before implementation. Our earlier [six-file fixture-pack guide](https://tools-and-how-tos.github.io/2026/11/24/raw-decoder-evaluation-build-a-six-file-fixture-pack-before-you-migrat/) is a useful companion for defining the files that exercise each route.

## Make isolation a declared deployment choice

![Cross-origin isolation and fallback deployment decision](/assets/img/posts/2026-11-29-browser-raw-decoder-delivery-checklist-one-build-three-runtime-paths/image-02-539953cdfce2.webp)

Threaded WebAssembly needs cross-origin isolation. In practice, that means testing the response headers your real host sends—not just a local development server. [MDN's cross-origin isolation guide](https://developer.mozilla.org/en-US/docs/Web/API/crossOriginIsolated) explains the browser gate and its relationship to `Cross-Origin-Opener-Policy` and `Cross-Origin-Embedder-Policy`.

Do not quietly make every visitor pay for that requirement. Choose one of these policies and state it in the product UI:

- **Isolated build required:** appropriate when threaded decode is core to the product. Validate headers in production and keep every required subresource compatible.
- **Single-thread local build:** appropriate when a slower local decode is acceptable and broad embedding matters more than peak throughput.
- **Feature-detected upgrade:** start with the path available to the current browser, then offer the isolated or worker-enhanced path where the environment supports it.

The good failure message is specific: “This browser cannot run the threaded local decoder on this site; try the standard local preview or send the file to the approved processing route.” The bad message is an endless spinner.

## Define the worker message contract before the UI

The minimum contract needs more than `decode(file)`. Give every job an ID, report a small number of stages, and make each stage cancelable. Keep metadata and rendering separate so the UI can show camera information before a display-ready image exists.

```ts
// Conceptual message shape; adapt it to your package API.
type DecodeRequest = { id: string; file: ArrayBuffer; goal: 'preview' | 'metadata' | 'srgb' };
type DecodeEvent =
  | { id: string; stage: 'opened' | 'decoding' | 'developing' }
  | { id: string; stage: 'done'; previewUrl?: string; metadata?: Record<string, unknown> }
  | { id: string; stage: 'failed'; code: 'unsupported' | 'limit' | 'decode' };
```

Keep that final error vocabulary small enough that the main thread can offer a real next step. “Unsupported” should point to a format/camera note; “limit” should name the size or memory policy; “decode” should preserve diagnostic context without exposing a raw stack trace. FlashRaw exposes sensor interpretation data, embedded previews, and display-ready RGB paths, as described in its [project documentation](https://github.com/ybouane/flashraw), but you should only request the output your screen actually needs.

## Set limits that match the route

A sensible launch checklist is: cap local file size, reject known-unsupported modes early, use a worker for expensive local work, release decoded buffers after use, and never turn an unbounded queue into a tab-wide memory incident. For a catalogue uploader, add concurrency one file at a time before you promise bulk processing.

This is also where benchmark discipline matters. FlashRaw publishes reproducible comparisons with corpus, machine, thread count, and workload details in its [benchmark notes](https://github.com/ybouane/flashraw/blob/main/docs/benchmarks.md). Those results are evidence for an evaluation, not a universal latency guarantee for a phone, a browser, or your own images. If speed matters, measure your fixture pack with the exact output mode you ship.

![RAW decoder test fixture pack](/assets/img/posts/2026-11-29-browser-raw-decoder-delivery-checklist-one-build-three-runtime-paths/image-03-6b9445628408.webp)

## Run a delivery drill before calling it supported

Use six or more lawful fixtures that represent the boundary of your promise: one ordinary supported file, one large file, one file needing a less common compression mode, one malformed input, one file above the local limit, and one intentionally unsupported sample. For each, record the selected route, first response, final outcome, cancellation behaviour, and the sentence shown to the user.

That drill catches the most expensive mistake in browser imaging: treating a successful demo as a support policy. It also gives support staff a clear way to reproduce a report. If your upload flow includes supplier assets, pair this with [a browser RAW upload validation checklist](https://how-to.the-lean-ecommerce.com/2026/10/27/how-to-validate-browser-camera-raw-uploads-before-building-a-previewer/) and [a local-preview memory budget](https://the-lean-ecommerce.github.io/2026/11/18/how-i-set-a-memory-budget-for-browser-raw-previews/).

## The smallest useful next step

Install [FlashRaw](https://www.npmjs.com/package/flashraw), choose exactly one output for your first screen, and run it through a worker with a file-size limit and a cancellation button. Then test the same build under your production headers with the fixture pack. Add threads, GPU work, or a server path only after you can explain which user need it solves.

A browser RAW decoder earns trust when it is clear about what stays local, what gets expensive, and what happens when the happy path ends.
