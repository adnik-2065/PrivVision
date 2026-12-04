# PrivVision - Project Context and Implementation Handoff

**Purpose:** Provide a source-based overview of the current implementation.
Actual source code and tests remain the primary source of truth.

PrivVision began as an implementation for **SIH 2026 problem statement
SIH26171 — "On-device Visual Perception for Light-weight Browser Agents."**
The public project name is PrivVision.

## Current implementation

The repository implements a Chrome Manifest V3 side-panel extension that can:

1. Capture the active HTTP(S) tab using the Chrome Debugger API.
2. Collect visible DOM controls and observation-scoped element references.
3. Run Tesseract OCR, MediaPipe BlazeFace and a supplied ONNX document detector
   locally in workers.
4. Classify sensitive text and build an opaque redacted PNG.
5. Produce a strict, sanitized planning request.
6. Send that request to one configurable external reasoning endpoint.
7. Validate the server's proposed action against the current observation.
8. Execute one supported browser action at a time.

The repository does not contain the external reasoning server or model. The
`server/` directories are placeholders.

## Runtime flow

```text
User task
  -> Chrome side panel
  -> Active-tab capture and DOM snapshot
  -> Local OCR / face / document workers
  -> Privacy classification and redacted-image gateway
  -> Sanitized request
  -> External reasoning backend
  -> Structured action response
  -> Local target and safety validation
  -> One browser action
  -> Fresh observation
```

## Main source areas

| Area | Responsibility |
|---|---|
| `extension/src/ui/` | React side panel, status, preview and settings |
| `extension/src/background/` | Task state, capture sequencing and action dispatch |
| `extension/src/capture/` | Native capture, tiles and page stability |
| `extension/src/dom/` | DOM observation, element references and execution |
| `extension/src/vision/` | OCR, face and ONNX document adapters |
| `extension/src/privacy/` | PII classification, masking and value references |
| `extension/src/agent/` | Lifecycle, transport, protocol and loop handling |
| `extension/src/contracts.ts` | Authoritative runtime and export schemas |
| `extension/src/backend.json` | External reasoning endpoint configuration |
| `extension/tests/unit/` | Vitest unit coverage |
| `extension/tests/browser/` | Playwright and Chromium integration coverage |
| `tests/fixtures/` | Synthetic local application fixture |

## Observation and capture

Capture supports a visible viewport and bounded full-page tiles. Native Chrome
capture is used rather than scrolling the live page to fabricate a full-page
image. The process checks the active tab, origin, layout stability, document
size and target geometry.

At most 200 visible controls are exported from 2,000 DOM candidates. References
are observation-scoped and are released after invalidation, navigation, stop,
page-hide or service-worker recovery.

Capture is not guaranteed to be atomic for arbitrary animated pages, canvas or
video content, cross-origin frames or closed shadow DOM.

## Local vision

### OCR

Tesseract.js processes English text in workers and returns original-image
coordinates and confidence. Recognition is limited to 500 words and a 90-second
deadline.

### Face detection

MediaPipe BlazeFace processes the whole image and overlapping crops, translates
crop coordinates back to screenshot pixels and suppresses duplicate detections.
It does not recognize identity.

### Document detection

A supplied Ultralytics ONNX export is run locally through ONNX Runtime Web. It
has identity-document, fingerprint, signature and financial-document classes.
The model may miss or misclassify real-world documents.

The model metadata identifies an AGPL-3.0 license. Applicable redistribution
and commercial terms should be reviewed before release.

## Privacy and redaction

The gateway:

- Checks task, observation, document, origin, tab and generation bindings.
- Normalizes text and applies conservative PII rules.
- Masks OCR, face, document and sensitive-control regions on a separate canvas.
- Produces a new PNG rather than exporting the source image.
- Keeps private value mappings in memory.
- Exposes only random opaque value references to the planner.
- Rechecks the serialized request against its own policy.

Passwords and OTP data must not become reusable server references. Incomplete
detector coverage, oversized resources or an encoding failure block export.

This is a privacy-focused prototype, not a guarantee of zero leakage.

## Reasoning and browser actions

The external transport is configured in `extension/src/backend.json`. The build
derives the manifest host permission and `connect-src` entry from that same
value. External endpoints must use HTTPS.

Supported actions include click, fill, select, type, choose, scroll, wait,
Enter, back, navigate and done. Server-generated selectors and XPath values are
ignored; the server can address only element IDs exported in the redacted
request.

Literal text is rejected for credential fields. Approved profile values are
resolved locally immediately before execution. The executor revalidates target
geometry and rechecks current page state.

Submission confirmation, consequential-action approval and outcome
verification are not complete production workflows.

## Persistence and cleanup

Raw screenshots and private mappings are intended to remain memory-only.
Session storage contains task metadata such as status, task ID, tab ID, origin,
observation ID and generation. Stop, invalidation and worker recovery clear
observation validity and local references.

The UI is not proof that an inspected page is safe from every sensitive-data
leak.

## External backend status

The repository has a configurable `/agent` endpoint but no backend source,
credentials or guaranteed tunnel availability. A separately deployed backend
must implement the contract in `extension/src/contracts.ts` and
`extension/src/agent/wire.ts`.

The configured ngrok hostname in `backend.json` is a development endpoint and
must not be treated as a public service included in or operated by this
repository.

## Verification

Run the extension checks from `extension/`:

```bash
npm run typecheck
npm run lint
npm test
npm run build
npx playwright install chromium
npm run test:browser
```

Browser tests use temporary profiles and a local synthetic fixture. They cover
capture, OCR, face localization, privacy preview, redacted pixels, stale
observations, navigation, action execution and failure recovery.

## Current limitations

- No backend implementation in this repository
- English OCR only
- Face detection does not recognize people
- Document and PII detection can miss or misclassify content
- No complete browser-wide policy or cross-origin frame support
- No production-grade credential or secret management
- No submission, purchase or deletion approval workflow
- No Chrome Web Store packaging or production deployment
- External backend availability and model quality are not guaranteed
