# PrivVision

**PrivVision** is a privacy-preserving Chrome browser agent prototype that observes a webpage locally, performs OCR and visual detection on the device, redacts sensitive regions, sends only a sanitized request to a configurable reasoning backend, and executes one validated browser action at a time.

PrivVision began as an implementation for **SIH 2026, problem statement SIH26171 — "On-device Visual Perception for Light-weight Browser Agents."**

## The problem

Browser agents need enough page context to understand a task, but screenshots and DOM data can contain names, addresses, credentials, financial documents and other sensitive information. Sending that data directly to a remote AI model expands the privacy boundary.

PrivVision separates the workflow so that page understanding and privacy filtering happen locally before a remote request is prepared.

## What PrivVision provides

- Local Chrome page capture, including viewport and full-page capture
- DOM control discovery with observation-scoped element references
- English OCR using bundled Tesseract.js assets
- Face detection using bundled MediaPipe BlazeFace
- Document, fingerprint, signature and financial-document detection using a supplied ONNX model
- Sensitive-text classification and opaque pixel masking
- A redacted export preview for the exact outgoing representation
- A temporary in-memory value vault for explicitly approved profile references
- Strict Zod schemas for observations, requests and browser actions
- Transport to one configurable external reasoning endpoint
- Target revalidation, stale-observation rejection and step-by-step browser execution
- Stop, retry, navigation and service-worker recovery controls

## How it works

```mermaid
flowchart LR
    U[User instruction] --> P[PrivVision side panel]
    P --> C[Capture page and DOM]
    C --> V[Local vision workers]
    V --> O[OCR text]
    V --> F[Face regions]
    V --> D[Document regions]
    O --> R[Privacy and redaction gateway]
    F --> R
    D --> R
    C --> R
    R -->|Sanitized text and image| B[External reasoning backend]
    B -->|One structured action| X[Local action validator]
    X -->|Approved, current target| E[Browser action executor]
    E --> C
```

The external backend never receives raw source pixels or the private value mapping. Private values are kept locally and only opaque references are included in planning requests.

> PrivVision is a prototype. Detectors are not a complete PII or security guarantee, and real-world websites may contain unsupported layouts or dynamic content.

## Technology stack

| Area | Technology |
|---|---|
| Browser extension | Chrome Manifest V3, Side Panel, Scripting and Debugger APIs |
| Frontend | React 19, TypeScript, plain CSS |
| Build | Vite 6, npm |
| OCR | Tesseract.js 7.0.0 |
| Face detection | MediaPipe Tasks Vision 1.0.1, BlazeFace |
| Document detection | ONNX Runtime Web 1.30.0 |
| Contracts | Zod and Zod-to-JSON-Schema |
| Testing | Vitest, Playwright and Chromium |
| Transport | JSON over HTTPS or localhost HTTP |

## Repository structure

```text
PrivVision/
├── extension/
│   ├── src/
│   │   ├── ui/          # Side panel and redacted preview
│   │   ├── background/   # Task and capture coordination
│   │   ├── capture/      # Screenshot and stability handling
│   │   ├── dom/          # Page controls and action execution
│   │   ├── vision/       # OCR, face and document workers
│   │   ├── privacy/      # Detection, masking and local value references
│   │   └── agent/        # Lifecycle, transport and action protocol
│   ├── tests/
│   ├── scripts/
│   └── manifest.json
├── models/               # Supplied ONNX document model
├── tests/fixtures/       # Synthetic application portal
└── docs/                 # Implementation and privacy documentation
```

The `server/` directory is reserved for a future backend implementation and currently contains placeholders only.

## Local setup

Requirements:

- Node.js 20.19 or newer
- npm
- Chrome or Chromium 116 or newer

```bash
cd extension
npm ci
npm run build
npm run fixtures
```

Keep the fixture server running, then:

1. Open `chrome://extensions`.
2. Enable **Developer mode**.
3. Choose **Load unpacked** and select `extension/dist`.
4. Open `http://127.0.0.1:4173/`.
5. Click the extension toolbar icon to open the side panel.

The fixture server binds only to `127.0.0.1:4173` and prevents real form submission. It is intended for local testing with synthetic data.

## Development checks

```bash
npm run typecheck
npm run lint
npm test
npm run build
npx playwright install chromium
npm run test:browser
```

Browser tests use isolated temporary profiles and the local synthetic fixture.

For detailed implementation notes, start with:

- [Extension setup and usage](extension/README.md)
- [OCR implementation](docs/ocr.md)
- [MediaPipe and document vision](docs/mediapipe.md)
- [Privacy and redaction engine](docs/redaction-engine.md)
- [Privacy rules](docs/privacy.md)
- [Project handoff context](docs/project-context.md)

Planning documents such as [architecture.md](docs/architecture.md) and [development.md](docs/development.md) describe the broader roadmap and must not be read as proof that every proposed feature is implemented.

## External reasoning backend

The extension can send sanitized planning requests to one endpoint configured in `extension/src/backend.json`. The build updates the manifest host permission and Content Security Policy from that same configuration.

This repository does **not** include the backend service, model, credentials or a guarantee that a configured tunnel is currently reachable. The `server/` folder is a placeholder. The public extension endpoint therefore requires a separately deployed backend and should be removed or replaced before use outside an authorized test environment.

The external endpoint must use HTTPS, or an explicit localhost address for local development.

## Current status and limitations

Implemented:

- Local capture, DOM observation and detector workers
- Text, face and supplied-document region detection
- Conservative PII masking and redacted review
- Opaque approved-value references
- Strict request and action contracts
- External transport and one-step browser execution
- Retry and invalidation lifecycle handling

Not implemented or not guaranteed:

- A backend or model inside this repository
- Complete PII detection or zero-leak assurance
- General-purpose real-world website automation
- Cross-origin frames, CAPTCHA or dialog handling
- A complete production approval workflow
- Chrome Web Store packaging or deployment

The supplied ONNX model is distributed with AGPL-3.0-related license metadata. Review [models/README.md](models/README.md) and applicable commercial terms before redistribution.

## Contributors and acknowledgements

- [Nikhil Anand](https://github.com/adnik-2065)
- [Revenent-R](https://github.com/Revenent-R)

Developed for the SIH 2026 hackathon context and the problem statement SIH26171.

## References

- [Official SIH 2026 problem statements](https://sih.gov.in/sih2026PS)
