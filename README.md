# Explainer for the Declarative Performance Observer

This proposal is an early design sketch by the Chrome loading team to describe the problem below and solicit
feedback on the proposed solution. It has not been approved to ship in Chrome.

## Proponents

- Shunya Shishido (sisidovski@chromium.org)

## Participate

- Discussion: [Issue tracker on GitHub](https://github.com/explainers-by-googlers/declarative-performance-observer/issues)

## Table of Contents

<!-- Update this table of contents by running `npx doctoc README.md` -->
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Introduction](#introduction)
- [Goals](#goals)
- [Non-goals](#non-goals)
- [Use cases](#use-cases)
  - [Use case 1: Detecting Early Network Failures](#use-case-1-detecting-early-network-failures)
  - [Use case 2: Measuring Application Journeys Terminated by OOM Crashes](#use-case-2-measuring-application-journeys-terminated-by-oom-crashes)
  - [Use case 3: Reliable Session End Recording](#use-case-3-reliable-session-end-recording)
- [Potential Solution](#potential-solution)
  - [Syntax](#syntax)
  - [Activation Timing](#activation-timing)
  - [Report Timing](#report-timing)
  - [Report Format](#report-format)
  - [Navigation Entry](#navigation-entry)
  - [Prerendering](#prerendering)
  - [Example Report Payload](#example-report-payload)
  - [Deactivation](#deactivation)
  - [How this solution would solve the use cases](#how-this-solution-would-solve-the-use-cases)
- [Detailed design discussion](#detailed-design-discussion)
  - [Deferred Reporting for Early Failures (capture-early-failures)](#deferred-reporting-for-early-failures-capture-early-failures)
  - [Multiple Reports per Document and `timelineId`](#multiple-reports-per-document-and-timelineid)
  - [Reporting End Time via `endTime`](#reporting-end-time-via-endtime)
- [Considered alternatives](#considered-alternatives)
  - [Network Error Logging (NEL)](#network-error-logging-nel)
  - [ServiceWorker](#serviceworker)
  - [Combination of Existing Technologies (NEL + JS PerformanceObserver + fetchLater() + Renderer Crash Reporting)](#combination-of-existing-technologies-nel--js-performanceobserver--fetchlater--renderer-crash-reporting)
  - [Extend performance.mark() instead of include-user-timing](#extend-performancemark-instead-of-include-user-timing)
- [Security and Privacy Considerations](#security-and-privacy-considerations)
  - [Denial of Service (DoS) Prevention (Memory)](#denial-of-service-dos-prevention-memory)
  - [Disk Quota for Buffered Reports (Storage DoS)](#disk-quota-for-buffered-reports-storage-dos)
  - [Safe API Design and Telemetry Hijacking](#safe-api-design-and-telemetry-hijacking)
  - [Telemetry Pollution by Third-Party Scripts](#telemetry-pollution-by-third-party-scripts)
  - [Timer Resolution and Side-Channels](#timer-resolution-and-side-channels)
  - [Reporting Endpoint Security](#reporting-endpoint-security)
  - [Correlating Reports with `timelineId`](#correlating-reports-with-timelineid)
  - [Data Minimization and Opt-in](#data-minimization-and-opt-in)
  - [Cross-Site Correlation and Storage Partitioning](#cross-site-correlation-and-storage-partitioning)
  - [Incognito / Private Browsing Mode](#incognito--private-browsing-mode)
  - [Crash Detection Heuristic vs. Explicit Field](#crash-detection-heuristic-vs-explicit-field)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Introduction

This proposal aims to fill a gap in web observability regarding the full lifecycle of user journeys in scenarios where current APIs have limited visibility. Existing APIs, such as [PerformanceObserver](https://w3c.github.io/performance-timeline/#performanceobserver) in JavaScript, are inherently bound to the execution environment of the page. Consequently, some early abandoned navigations or failures are not captured:

1. **JavaScript Dependency:** If a navigation fails early (e.g., DNS timeout, connection refused), no JavaScript runs, and the site remains unaware of the failure, making it impossible to calculate accurate success rates for user journeys.
1. **Reporting Reliability:** Existing methods to ensure all telemetry data is sent before a page disappears are complex and often unreliable. Beacons sent during abrupt terminations (like renderer crashes or tab closures on mobile) are often lost.
1. **End-of-Session Detection:** Sites cannot reliably detect when a user leaves a page. `unload` handlers are deprecated because they break BFCache, and on mobile OSs, renderer processes are frequently killed under memory pressure without invoking any JavaScript handlers.

![](https://github.com/user-attachments/assets/8ffaa012-8af0-473f-91a2-7a8d13e0a62c)

Currently, the web platform does not allow websites to reliably record user journeys from navigation start to page close. This document proposes the **Declarative Performance Observer**, a browser-based telemetry system activated via a declarative HTTP Response Header. It instructs the browser to capture performance metrics and application events out-of-band and report them reliably via the [Reporting API](https://w3c.github.io/reporting), both when the page becomes hidden and when the session ends.

## Goals

- Capture end-to-end user journey events from the navigation start to the page close without relying on JavaScript execution.
- Capture custom application-defined events during the page lifecycle.
- Automatically and reliably dispatch reports of these events when the page becomes hidden and when the session ends, surviving renderer crashes and early network failures.


![](https://github.com/user-attachments/assets/a24c7b4e-9828-453c-9dbd-34063720f7b5)


## Non-goals

- Replacing the JavaScript `PerformanceObserver` API.
- Replacing existing APIs to report errors, e.g., [Network Error Logging](https://www.w3.org/TR/network-error-logging/) or Crash Reporting.

## Use cases

### Use case 1: Detecting Early Network Failures

A web application needs to know how many users attempt to visit a critical page but fail due to DNS errors or TLS negotiation timeouts before any payload is delivered. Because JavaScript never loads, traditional analytics miss 100% of these users. While Network Error Logging (NEL) can capture network errors, it lacks the ability to correlate these failures with the full application context or specific user journeys.

### Use case 2: Measuring Application Journeys Terminated by OOM Crashes

Pages routinely suffer from Out-Of-Memory (OOM) crashes on low-end mobile devices. Traditional unload or pagehide beaconing fails because the OS terminates the process abruptly. The developer needs to see the sequence of performance events (e.g., FCP, LCP, or custom marks) immediately preceding the crash to debug the cause.

### Use case 3: Reliable Session End Recording

A developer wants to accurately track the total time a user spends on a page. While pagehide events can handle this in many cases, they may fail to run during abrupt terminations or crashes, leaving the session end time invisible.

## Potential Solution

We propose a new declarative HTTP Response Header: `Performance-Observer`. This header integrates with the Reporting API.

### Syntax

```
Performance-Observer: report-to="telemetry", entry-types=("navigation" "mark" "visibility-state"), include-user-timing=("hero-image-loaded" "next-link-clicked"), capture-early-failures=?1
Reporting-Endpoints: telemetry="https://log.com/v1"
```

- **report-to:** Routes the payload to the designated endpoint defined in `Reporting-Endpoints`.
- **entry-types:** Indicates which built-in performance events or visibility events should be recorded (e.g., "navigation", "mark", "visibility-state", matching [PerformanceObserver.supportedEntryTypes](https://w3c.github.io/performance-timeline/#supportedentrytypes-attribute)).
- **include-user-timing:** Specifies an allowlist of user-defined `performance.mark()` or `performance.measure()` events to sync to the browser.
- **capture-early-failures:** A boolean directive. If enabled, the browser persists an origin-level flag to record future early navigation failures.

### Activation Timing

Developers can let browsers report performance timeline events by sending Performance-Observer via HTTP response headers for navigations. Once the browser receives the header, it internally collects PerformanceNavigationTiming events and user other performance entries specified via entry-types until the session ends.

### Report Timing

The browser sends reports at two kinds of moments.

**When the page becomes hidden.** When the user switches tabs or sends the browser to the background, the browser sends the entries recorded so far. This does not end the session. The browser keeps observing, and entries recorded later go into a later report. If no entries were recorded since the previous report, the browser sends nothing.

**When the session ends.** The browser stops observing and sends a final report carrying `endTime` when it detects one of these terminal events:

- Tab Closure / Navigation Away: User leaves the page or navigates to a new page.
- BFCache Entry:  Page enters the back/forward cache. If restored, a new session automatically begins.
- Early Errors: E.g., network errors.
- Renderer Crash: E.g., OS OOM kills.

If no new entries were recorded since the previous report (for example, a backgrounded tab closes after its hidden report was already sent), the browser sends nothing. As a result, one document can produce more than one report. [Report Format](#report-format) describes how the endpoint can tell which reports belong together.

### Report Format

The payload is a JSON array of reports, delivered via the Reporting API (**application/reports+json**). Each report body contains a `timelineId`, an `entries` array of [PerformanceEntry](https://w3c.github.io/performance-timeline/#performanceentry) objects, and an optional `endTime` field on terminal reports.

Here is the high-level reporting format.

```
POST / HTTP/1.1
Host: telemetry.example.com
Content-Type: application/reports+json

[{
  "type": "performance-observer",
  "age": 10,
  "url": "https://example.com/foo",
  "user_agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36'"
  "body": {
    "timelineId": "550e8400-e29b-41d4-a716-446655440000",
    "endTime": 240200, // Optional. Present only on terminal reports.
    "entries": [
      PerformanceNavigationTiming,
      PerformanceMark,
      PerformanceMark,
      VisibilityStateEntry,
      ...
    ]
  }
}]
```

A document can produce more than one report (see [Report Timing](#report-timing)). Each report body carries a `timelineId`, a random UUID generated by the browser. Reports with the same `timelineId` share the same time origin, so the endpoint can merge their `entries` and order them by `startTime`. Each report contains only the entries recorded since the previous report, plus the `navigation` entry if it changed (see [Navigation Entry](#navigation-entry)).

The optional `endTime` field records when the browser observed session termination, an early navigation failure, or a pre-commit navigation abort. It is a non-negative `DOMHighResTimeStamp` (milliseconds relative to the document's time origin, clamped at `0`) and does not reveal the closure cause. Intermediate reports sent when the page becomes hidden omit `endTime` completely rather than setting it to `null` or `0`, so the endpoint can distinguish terminal reports by field presence. Because scripts can pass arbitrary `startTime` values to `performance.mark()`, `endTime` is not guaranteed to be greater than or equal to every `startTime` in `entries`. Because `endTime` sits on the report body rather than inside `entries`, it is still included on terminal reports even if the entry buffer reached its size limit.

Each time based fields are subject to https://w3c.github.io/hr-time/#clock-resolution.

### Navigation Entry

When `entry-types` includes `"navigation"`, each `timelineId` has one `navigation` entry. It has the same fields and values that `PerformanceNavigationTiming.toJSON()` returns in the document, as defined in [Navigation Timing](https://w3c.github.io/navigation-timing/#sec-PerformanceNavigationTiming). This explainer does not list the fields.

- **Who builds it:** The browser builds the entry from its own view of the navigation when the document commits, and replaces it with the document's entry once the document provides one. The entry is therefore available even if the renderer crashes early.
- **Updates:** The entry keeps changing while the document loads (for example, `loadEventEnd` is `0` until the `load` event finishes). If the entry changed after it was sent, the next report includes the updated entry, and the updated entry counts as a new entry for [Report Timing](#report-timing). When reports with the same `timelineId` contain more than one `navigation` entry, the endpoint should use the entry from the report that the browser generated last. The endpoint can order reports by subtracting each report's `age` from the time it was received.
- **Failed or aborted navigations:** When a navigation fails or is aborted before a document commits, only the browser-built entry exists. Milestones that were not reached are `0`, which shows where the navigation stopped.
- **URL of a failed navigation:** The entry `name` and the report `url` are the URL that the navigation was requesting when it failed (after any redirects), without credentials, query, and fragment. The query is removed because it can carry single-use tokens that the server never received. With `capture-early-failures`, this URL is stored on disk as part of the failure report until the report is sent or expires (see [Data Retention and Expiration](#data-retention-and-expiration)).
- **`type` and `deliveryType`:** These have the values that the document sees. A history navigation that loads a new document has the `type` `back_forward`. `deliveryType` is `navigational-prefetch` only when the response came from a prefetch.

### Prerendering

A document can be [prerendered](https://wicg.github.io/nav-speculation/prerendering.html) before the user navigates to it. The `Performance-Observer` header on a prerendered document takes effect, but nothing is reported until the user actually navigates to the page.

- **While prerendering:** The browser sends no report, and keeps the entries recorded during this time. Stored early-failure reports are not sent either.
- **Discarded without activation:** Nothing is reported for the document, because the user never saw it. Stored early-failure reports stay stored for a later navigation.
- **Activation:** The `timelineId` and the time origin (the start of the prerendering navigation) do not change. The `navigation` entry gets an `activationStart`, and its `type` and `deliveryType` stay as they were. The `visibility-state` entries are `hidden` at `startTime` `0` and then `visible` at activation. Entries recorded while prerendering, such as marks, are included in the first report after activation, and their `startTime` can be earlier than `activationStart`. From this point, reports are sent as described in [Report Timing](#report-timing).
- **Failed prerendering navigations:** These are not recorded as early failures, because the user did not navigate to the page.

### Example Report Payload

Here are example payloads sent to the reporting endpoint. Each payload is a JSON array, and the Reporting API can deliver several reports in one array. The `navigation` entries are abbreviated (see [Navigation Entry](#navigation-entry)).

The first payload is a deferred report for a navigation that failed early. Because the navigation ended in failure, the body includes `endTime`.

```
[
  {
    "type": "performance-observer",
    "age": 1000,
    "url": "https://www.example.com/first",
    "user_agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36",
    "body": {
      "timelineId": "0b2f6a5e-8a43-4d0c-9b1e-2f7c1d3a9e55",
      "endTime": 50,
      "entries": [
        {
          "name": "https://www.example.com/first",
          "entryType": "navigation",
          "startTime": 0,
          "duration": 0,
          "domainLookupStart": 50,
          // DNS error happened, all subsequent fields are zeroed out.
          "domainLookupEnd": 0,
          "connectStart": 0,
          "responseStart": 0
        }
      ]
    }
  }
]
```

The next two payloads come from one document, so they share a `timelineId`. The browser sends the first one when the page becomes hidden, so `endTime` is omitted.

```
[
  {
    "type": "performance-observer",
    "age": 100,
    "url": "https://www.example.com/second",
    "user_agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36",
    "body": {
      "timelineId": "550e8400-e29b-41d4-a716-446655440000",
      "entries": [
        {
          "name": "https://www.example.com/second",
          "entryType": "navigation",
          "startTime": 0,
          "domainLookupStart": 68,
          "domainLookupEnd": 120,
          "connectStart": 122,
          "secureConnectionStart": 160,
          "requestStart": 196,
          "responseStart": 562,
          "activationStart": 0
        },
        {
          "name": "hero-image-loaded",
          "entryType": "mark",
          "startTime": 780,
          "duration": 0,
          "detail": { "additionalinfo": "user defined arbitrary data" }
        },
        {
          "name": "hidden",
          "entryType": "visibility-state",
          "startTime": 13870,
          "duration": 0
        }
      ]
    }
  }
]
```

The user then returns to the page and later navigates away. The browser sends the second one when the session ends. It contains only the entries recorded after the first one, along with `endTime`.

```
[
  {
    "type": "performance-observer",
    "age": 10,
    "url": "https://www.example.com/second",
    "user_agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36",
    "body": {
      "timelineId": "550e8400-e29b-41d4-a716-446655440000",
      "endTime": 240200,
      "entries": [
        {
          "name": "visible",
          "entryType": "visibility-state",
          "startTime": 60000,
          "duration": 0
        },
        {
          "name": "next-link-clicked",
          "entryType": "mark",
          "startTime": 239800,
          "duration": 0
        }
      ]
    }
  }
]
```

Developers can set arbitrary information via the [detail](https://w3c.github.io/user-timing/#performancemarkoptions-detail) property in `performance.mark()`.

```js
performance.mark("user-timing-event", {detail: {additional_info: 12345}});
// This is sent as below format.
{
  "name": "user-timing-mark",
  "entryType": "mark",
  "startTime": 780,
  "duration": 0,
  "detail": {"additional_info": 12345}
}
```

### Deactivation

Observation doesn't outlive the document. The browser deactivates when the session ends and the last report is sent. Logs are not stored, persisted, and reported if there is no header.

One exception is `capture-early-failures` directive, since this information is stored as the origin-level flag. If this flag is set, any early navigation failures (e.g. network error) under the origin are persisted. Sending capture-early-failures=false will disable the flag.

### How this solution would solve the use cases

- **Use case 1 (Early Network Failures):** By using the `capture-early-failures` directive, the browser remembers the origin's intent to record performance. On subsequent navigations, if a network error occurs before the response is received, the browser records the failure as an incomplete `PerformanceNavigationTiming` entry and saves it to a persistent buffer. This report is flushed on the next successful navigation to the same origin.
- **Use case 2 (OOM Crashes):** As events occur, they are streamed to the browser process. If the renderer crashes, the browser process still holds the accumulated payload and safely flushes it to the network.
- **Use case 3 (Session End Recording):** When the browser observes renderer termination, tab closure, or navigation away with buffered entries remaining, it records the termination time in `endTime` on the final report without relying on JS execution. If a backgrounded tab closes with no new entries after its hidden report, or if the OS terminates the browser process in the background, the earlier hidden report still records how long the page remained active.

## Detailed design discussion

### Deferred Reporting for Early Failures (capture-early-failures)

For the very first navigation to a site, events are reported if the browser successfully receives the response header because it’s activated via the `Performance-Observer` response header. If a network error occurs before receiving the response, the browser wouldn't know how to track it.

To solve this, the Performance-Observer has the `capture-early-failures` directive. If enabled, from the next navigation, the browser will collect early navigation failures as `PerformanceNavigationTiming` entries happening before receiving the response, and persist them to the storage. 

However, when the browser doesn’t receive the `Reporting-Endpoints` header, it’s impossible to send the report. Because Reporting API V1 is designed to be ephemeral, and tied to a  document response. This means the endpoint info doesn’t outlive the document lifecycle, thus not available from the navigation start until response received.

To minimize this case but also respect the Reporting API V1 principle, we propose a deferred reporting approach. Specifically, we don't persist the reporting endpoint. Instead, we persist report data if the report is not available to be sent.

**How it works:**

1. The user navigates to your site, and it fails due to a DNS error etc.
1. The browser process records the failure and saves the report data in its internal persistent buffer.
1. The user tries again later, and the navigation succeeds. The server responds with: Reporting-Endpoints: telemetry="https://example.com/reporting-endpoint"
1. Now that a valid document and endpoint exist, the browser flushes both the old failure reports and current reports from the buffer to that endpoint at the timing of session termination.

![High-level workflow how entries are managed](https://github.com/user-attachments/assets/45f85919-a8a5-43e7-87eb-4082db74f48f)

By doing that, we can report network errors while respecting the Reporting API's current principle. As a tradeoff, if the user never returns to the site, the failure report is lost, but this might still capture the vast majority of failures. Also, to keep the memory and disk usage limited, the browser should have some quota. **Note that we have the `capture-early-failures directive` for the opt-in signal. By default, we don't persist events.**

### Multiple Reports per Document and `timelineId`

Waiting for the session to end and sending one consolidated report is the simplest model. In the origin trial, reporting rates under that model were lower than expected. A likely cause is that the report waited for the document to unload. On mobile, the operating system can terminate a backgrounded browser without unloading the document, and the buffered entries are lost with it ([#7](https://github.com/explainers-by-googlers/declarative-performance-observer/issues/7)).

To reduce this loss, the browser sends the buffered entries when the page becomes hidden, as JavaScript-based collectors commonly do on `visibilitychange`. We considered ending the session at that point, which would keep one report per document. However, the user can return to the page, and everything after the return, including a later renderer crash, would go unreported. The browser therefore keeps observing and sends later entries in later reports.

Because one document can produce several reports, the endpoint needs to tell which reports belong together. The report `url` is not enough, because the same URL can be open in several tabs. Each report body therefore carries a `timelineId` (see [Report Format](#report-format)).

Reports do not carry a sequence number. Entries in reports with the same `timelineId` share a time origin, so `startTime` already orders them. As a trade-off, the endpoint cannot detect that an intermediate report was lost.

### Reporting End Time via `endTime`

An earlier version of this proposal defined a new `PerformanceEntry` type (`PerformanceSessionEndTiming`, `entryType: "session-end"`) inside `entries`. Following discussion in [#6](https://github.com/explainers-by-googlers/declarative-performance-observer/issues/6), we replaced it with an optional `endTime` field on the report `body`.

Putting `endTime` on the report body keeps `entries` limited to standard `PerformanceEntry` types, avoids introducing a new web-exposed entry interface, and records termination, early-failure, and pre-commit abort times in one consistent place even when the entry buffer hits its size limit. Omitting `endTime` on intermediate reports follows existing browser-generated Reporting API bodies such as Crash Reporting (`stack`, `reason`) and COOP.

We considered two other options from [#6](https://github.com/explainers-by-googlers/declarative-performance-observer/issues/6) and did not adopt them:

- **Reporting API report `timestamp`:** Reflects when the report is queued in the Reporting API, not when an early navigation failure occurred before deferred delivery.
- **Extending `PerformanceNavigationTiming` (or reusing `navigation.duration`):** `PerformanceNavigationTiming.duration` is already defined as `loadEventEnd - startTime` (`0` when `load` is not reached). Reusing it breaks that definition, and extending `PerformanceNavigationTiming` requires changing the Navigation Timing specification and re-emitting the `navigation` entry on termination after it was already sent in an earlier hidden report.

As a trade-off, the browser does not send a terminal report when `entries` is empty. When a backgrounded tab closes without returning after its hidden report was already sent, the endpoint receives no extra empty report and no `endTime` beyond the earlier `hidden` visibility entry.

## Considered alternatives

Before arriving at the proposed design, several existing systems and alternative API shapes were evaluated:

### Network Error Logging (NEL)

NEL provides a mechanism for collecting client-side network errors via an HTTP response header, capturing early failures before JS execution. However, NEL is strictly scoped to network errors. We need a solution that captures the entire end-to-end events (network timings, page visibility, and user-defined application marks), not just network errors. Also, NEL depends on the Reporting API V0, which is already deprecated.

### ServiceWorker

ServiceWorkers can intercept network requests and observe closures, enabling end-to-end recording. However, adopting ServiceWorker introduces new complexity and performance overhead.

### Combination of Existing Technologies (NEL + JS PerformanceObserver + fetchLater() + Renderer Crash Reporting)

One might consider stitching together existing APIs: using `NEL` to catch early network failures, JS `PerformanceObserver` to record performance events, [fetchLater()](https://fetch.spec.whatwg.org/#dom-window-fetchlater) to guarantee beacon transmission when the page closes, and Renderer Crash Reporting to capture crashes. However, this fragmented approach fails to meet the requirements because `NEL` only captures network-level errors, while `fetchLater` and JS Performance APIs require the JavaScript environment to be successfully initialized. If the user closes the tab after the network response but before JS executes and registers the `fetchLater` beacon, the failure is completely invisible. Furthermore, `NEL` reports are generated independently by the network stack and have a fundamentally different structure than JS-generated beacons. There is no reliable way to correlate a `NEL` failure report with an intended application journey on the server side to calculate accurate success rates.

### Extend performance.mark() instead of include-user-timing

This alternative allows developers to specify which events are recorded via JavaScript by extending `markOptions` in the `performance.mark()` API. One concern is that any third-party scripts can set this option as well.

## Security and Privacy Considerations

For Security and Privacy considerations, please check [self-review questionnaires](https://github.com/explainers-by-googlers/declarative-performance-observer/blob/main/security_privacy_questionnaire_answers.md) as well.

### Denial of Service (DoS) Prevention (Memory)

To prevent malicious scripts from spamming performance events and causing an Out-Of-Memory (OOM) crash in the browser process, the API enforces a strict **640KB buffer size limit per document** lifecycle. If the buffer fills, newest incoming entries are silently dropped, preserving critical early-load metrics. This protects the privileged browser process from memory exhaustion.

### Disk Quota for Buffered Reports (Storage DoS)

The `capture-early-failures` feature requires persisting failure reports to disk when no active endpoint is available. To prevent a malicious site from filling the user's disk by repeatedly triggering failed navigations, the browser must enforce a strict **disk quota** for these buffered reports. Reports exceeding the quota should be dropped following a FIFO (First-In, First-Out) policy.

The spec will state that the user agent SHOULD enforce a disk quota for buffered reports, leaving the exact size implementation-defined. In Chromium, this is limited to **640KB** globally per storage partition (typically corresponding to a user profile).

### Data Retention and Expiration

To enforce data minimization principles, cached data has specific lifetime limits:

- **Failure Reports:** Persisted failure reports are ephemeral and, in Chromium, **expire after 7 days**. The browser periodically cleans up reports older than this threshold (e.g., during database initialization on startup). They are also deleted immediately once successfully retrieved and sent to the reporting endpoint.
- **Origin-level Opt-in Flag:** The opt-in flag indicating whether the origin has enabled `capture-early-failures` also **expires after 7 days** in Chromium. The browser cleans up expired policies on database initialization. Otherwise, it persists until:
  1. The origin explicitly opts out by serving a response header with `capture-early-failures=false`.
  2. The user manually clears their site settings or browsing data for the origin.

- **Interaction with User Clearing Site Data:** Both the persistent failure reports and the origin-level opt-in flags are fully integrated with the browser's data clearing mechanisms. They are purged when a `Clear-Site-Data` HTTP response header (supporting `"storage"`) is served by the origin, as well as when the user manually clears their site settings, cookies, or browsing data for the origin (or clears all history) through the browser UI. The corresponding entries are immediately removed from both the in-memory cache and the SQLite database on disk.


### Safe API Design and Telemetry Hijacking

The API is activated exclusively via declarative HTTP response headers, not through a JavaScript API. This prevents third-party scripts (such as malicious ads or trackers) from arbitrarily activating performance observation on a page without the origin's explicit server-side consent.

Also, this API is strictly limited to **first-party activation**. The API is driven by HTTP response headers on the main document navigation (top-level main frame). It is primarily intended for first-party use. Third-party resources (such as iframe documents or subresource requests) cannot trigger or activate these reports for the main document.


### Telemetry Pollution by Third-Party Scripts

While third-party scripts cannot activate the feature or modify the list of allowed marks, they can still call performance.mark() with names that are listed in the header's include-user-timing. If they do so, they could potentially pollute the telemetry data.

**Mitigation:** Origins should use specific, non-generic names for their critical performance marks to reduce the risk of accidental or intentional collision by third-party scripts. Future iterations could consider restricting mark capture to scripts originating from the same origin, though this adds complexity.

### Timer Resolution and Side-Channels

Time-based fields in the report are subject to standard clock resolution limits (coarsening) applied to high-resolution timers in the web platform. This mitigates the risk of using these reports as high-precision timers for side-channel attacks such as Spectre.

### Reporting Endpoint Security

The API relies on the infrastructure of the Reporting API for report delivery. The primary protection is isolation: reports generated for a document are only sent to the endpoints explicitly configured by that document's headers. This prevents unintentional data leakage. Note that if multiple origins choose to share the same reporting endpoint, that endpoint can correlate user activity across those sites (similar to sharing third-party analytics scripts), as noted in the Reporting API specification.

### Network Leakage and Network Changes

This API inherits the W3C Reporting API's principles for preventing network leakage (leaking past browsing history across different network interfaces):

- **In-Memory Reports Discarded on Network Change:** As defined in the [Reporting API specification (Section 3.6)](https://w3c.github.io/reporting/#network-leakage), any in-memory buffered reports currently queued for transmission in the network service are discarded immediately when a network interface change is detected. This prevents the new network from observing report delivery traffic for past sessions.
- **Persisted Failure Reports Retained:** Reports stored persistently on disk (under the `capture-early-failures` directive) are not automatically deleted on network change. However, these reports are only retrieved and transmitted when the user successfully navigates to the same origin again on the new network.
  - Since a transmission is only triggered by an active, successful navigation to the target origin, the new network already observes the user's connection to that origin. Therefore, transmitting the historic failure report does not expose any new hostnames to the new network.

### Correlating Reports with `timelineId`

Each report body carries a `timelineId` so that the endpoint can group the reports that come from one document (see [Report Format](#report-format)).

- **Random:** The browser generates the value as a random UUID. It is not derived from user, device, or browser state.
- **Short-lived:** The browser keeps the value in memory and never writes it to disk. It never reuses a value across documents, origins, or sites.
- **Not readable by script:** The value appears only in report bodies sent to the reporting endpoint that the document configured.
- **Same reach as a page-generated identifier:** The endpoint learns that several reports came from one document. A page can already get the same result by generating a random identifier in JavaScript and attaching it to its own beacons.
- **Network changes:** A document that stays open across a network change can send reports with the same `timelineId` on both networks. A page-generated identifier held in memory behaves the same way.

### Data Minimization and Opt-in

The API follows data minimization principles by only collecting entries explicitly requested by the developer via the entry-types and include-user-timing directives. The optional `endTime` field is anonymous and only contains the coarsened timestamp of when the browser observed termination, failure, or abort, without revealing the closure cause.

### Cross-Site Correlation and Storage Partitioning

Any state introduced by this API (such as the capture-early-failures flag and buffered failure reports) is stored in partitioned storage. It is isolated by the top-level site and cannot be used to link a user's activity across different sites. By default, events are not persisted unless the user opts in via capture-early-failures.

### Incognito / Private Browsing Mode

Persisted events and origin-level flags are isolated to partitioned storage and never leak between regular and Incognito modes. Data is purged when the Incognito profile is destroyed.
