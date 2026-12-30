# Hey Assistant

**Hey Assistant** is intended to be an Android-first, voice-first, multimodal personal AI assistant. It is designed to do more than answer chat messages: it can understand requests, research, work with supported apps, complete approved tasks, analyse media, teach through visuals and create useful files.

> **Current implementation status:** The repository audit found documentation but no verified Android application or backend implementation. The capabilities below describe the intended product; they must not be interpreted as features that are already available.

## What Hey Assistant is intended to do

- **Talk and understand:** natural voice and text interaction, supported languages, voice selection, transcripts, interruption and session controls.
- **Research:** web, academic, GitHub and document research; source comparison; evidence verification; citations; structured reports.
- **Use apps and the browser:** navigate websites and work across supported Android apps through permitted integrations, APIs, intents and approved automation.
- **Complete tasks:** plan multi-step work, coordinate specialist capabilities, track progress, recover from supported failures and verify outcomes.
- **Handle forms:** understand supported web/PDF/DOCX/spreadsheet forms, fill from user-approved information, validate fields and request approval before consequential submission.
- **Understand camera and media:** capture user-authorized photos/video, OCR, read documents, analyse images and supported video/audio content.
- **Explain visually:** create diagrams, charts, tables, maps, timelines, examples, animations and narrated visual presentations.
- **Export presentations and video:** provide eligible visual explanations as editable PowerPoint (.pptx) or Matroska video (.mkv), including requested narration/captions where supported.
- **Create and manage files:** generate supported documents, spreadsheets, presentations and media; organize, search, open, share and download files.
- **Remember useful context:** maintain user-controlled session, task, project and long-term memory, with review, correction, export and deletion controls.
- **Support productivity:** supported calendars, reminders, email drafting, tutoring, learning progress and reusable workflows.
- **Shop safely:** discover and compare products, prepare orders for review and require explicit approval before checkout.
- **Check device status:** run user-requested diagnostics using information the platform makes available.
- **Protect user control:** permission controls, app integration revocation, task pause/resume/takeover and a prominent Emergency Stop.
- **Manage accounts:** supported sign-in, recovery, subscriptions, entitlements, access keys and account/device controls.

## Important boundaries

- App access is limited to supported integrations and permissions; it is not unrestricted control of every app.
- The assistant must not bypass authentication, CAPTCHA, access controls or platform restrictions.
- Purchases, payments, consequential submissions, external messages and other high-impact actions require the appropriate user approval.
- Payment secrets such as PIN, CVV and OTP must be entered directly into the trusted payment interface, not collected by the assistant.
- Emergency Stop halts controllable operations and requests cancellation of active work, but cannot necessarily undo an action already completed externally.
- Capability availability depends on implementation, device support, permissions, provider availability and service status.

## Project records

- [Master Product Capability Specification](HEY_ASSISTANT_MASTER_DEVELOPMENT_PROMPT.txt) — detailed behaviour, capabilities, safeguards and output requirements.
- [Repository Audit](docs/REPOSITORY_AUDIT.md) — observed repository baseline and limitations.
- [Feature Availability Register](docs/FEATURE_AVAILABILITY.md) — implementation status and evidence tracking.

## Repository visibility and security

The repository was observed as **public** during the 30 December 2026 audit. Do not commit secrets, credentials or private user data. Repository visibility must only be changed by an authorized owner.
