HEY ASSISTANT — FEATURE AVAILABILITY REGISTER
Repository: ghrg355-ai/A1
Audit date: 2026-12-30

CURRENT STATUS
No Android application or backend implementation has been verified in A1. All capabilities below are NOT_STARTED. They are requirements, not currently available features.

STATUS LEGEND
NOT_STARTED — no implementation found
IN_PROGRESS — implementation underway
IMPLEMENTED_UNVERIFIED — code exists, acceptance evidence missing
TESTED — specified tests passed in stated environment
DEVICE_VERIFIED — tested on identified physical devices
ACCEPTED — phase acceptance criteria reviewed and passed
BLOCKED — documented blocker
DEFERRED — intentionally postponed

A. ANDROID FOUNDATION
[NOT_STARTED] Native Kotlin Android application.
[NOT_STARTED] Jetpack Compose UI, navigation and design system.
[NOT_STARTED] Themes, accessibility, responsive layouts and settings.
[NOT_STARTED] Gradle wrapper, build variants, signing and release setup.

B. VOICE AND INTERACTION
[NOT_STARTED] Live voice session and realtime transport.
[NOT_STARTED] Speech recognition, TTS, VAD and turn detection.
[NOT_STARTED] Interrupt/barge-in, pause/resume and reconnect.
[NOT_STARTED] Voice/language selection, Voice Off and transcript controls.
[NOT_STARTED] Main Assistant text interface and session history.
[NOT_STARTED] Floating orb, overlay permission flow and Focus Mode.
[NOT_STARTED] Session continuity between app, overlay and workspace.

C. AI INTELLIGENCE
[NOT_STARTED] AI provider/model integration, routing and fallback.
[NOT_STARTED] Main Assistant coordinator.
[NOT_STARTED] Agent registry, specialist agents and orchestration.
[NOT_STARTED] Tool gateway and scoped permissions.
[NOT_STARTED] Decision engine and task planner.
[NOT_STARTED] Approval gateway, cancellation, retry and recovery.

D. MEMORY AND PERSONAL VAULT
[NOT_STARTED] Short-term/session and working memory.
[NOT_STARTED] Long-term, episodic and semantic memory.
[NOT_STARTED] Procedural, project and task memory.
[NOT_STARTED] Retrieval, freshness and conflict resolution.
[NOT_STARTED] Review, correction, export, disable and deletion.
[NOT_STARTED] Encrypted personal information vault and scoped access grants.

E. RESEARCH
[NOT_STARTED] Research planning and query decomposition.
[NOT_STARTED] Web, academic, GitHub and document source adapters.
[NOT_STARTED] Source provenance and retrieval dates.
[NOT_STARTED] Claim/evidence extraction and cross-source verification.
[NOT_STARTED] Contradiction detection, citation validation and research history.

F. BROWSER AND FORMS
[NOT_STARTED] Isolated browser sessions and tab management.
[NOT_STARTED] Navigation, click, scroll, extraction and screenshots.
[NOT_STARTED] Form field detection and semantic mapping.
[NOT_STARTED] User-approved profile/document autofill.
[NOT_STARTED] Dropdown, checkbox, radio and upload handling.
[NOT_STARTED] Validation, missing-data and ambiguity handling.
[NOT_STARTED] Submission preview, explicit approval and confirmation history.
[NOT_STARTED] OAuth integrations and revocation UI.

G. CAMERA, IMAGE AND VIDEO
[NOT_STARTED] CameraX capture/recording and permission lifecycle.
[NOT_STARTED] OCR, handwriting where supported and document layout extraction.
[NOT_STARTED] Image understanding and visual question answering.
[NOT_STARTED] Video frame/scene extraction and timeline.
[NOT_STARTED] Video OCR, transcription and supported audio analysis.
[NOT_STARTED] Camera-to-research workflow.

H. VISUAL TEACHING
[NOT_STARTED] Diagram and flowchart renderer.
[NOT_STARTED] Chart, table, map and timeline rendering.
[NOT_STARTED] Evidence-linked visual content.
[NOT_STARTED] Synchronized narration, captions and segment timestamps.
[NOT_STARTED] Video-like scene presentation and interactive workspace.

I. DOCUMENTS AND FILES
[NOT_STARTED] PDF, DOCX, PPTX, XLSX and CSV generation/validation.
[NOT_STARTED] Image, audio and video generation pipelines.
[NOT_STARTED] Object storage and file metadata.
[NOT_STARTED] File library search, versioning, sharing and deletion.
[NOT_STARTED] Android SAF/MediaStore device saving and verification.
[NOT_STARTED] Floating research file panel.

J. PERSONAL PRODUCTIVITY
[NOT_STARTED] Calendar integration, scheduling and reminders.
[NOT_STARTED] Email search, summarize, draft and approved sending.
[NOT_STARTED] AI tutor and learning progress.
[NOT_STARTED] Reusable workflow builder.
[NOT_STARTED] Multilingual translation and voice workflows.
[NOT_STARTED] Proactive monitoring and notifications (decision pending).

K. SHOPPING AND DIAGNOSTICS
[NOT_STARTED] Product discovery and comparison.
[NOT_STARTED] Approved checkout and order verification.
[NOT_STARTED] Device capability profile and permitted diagnostics.

L. PLATFORM AND OPERATIONS
[NOT_STARTED] Backend services, API contracts and database migrations.
[NOT_STARTED] Authentication, recovery and device sessions.
[NOT_STARTED] Subscription, entitlement and access-key services.
[NOT_STARTED] Admin panel and role-based access control.
[NOT_STARTED] Audit, metrics, logs and alerts.
[NOT_STARTED] Backups, retention and disaster recovery.
[NOT_STARTED] CI, automated tests, dependency/licence/security scanning.
[NOT_STARTED] Physical-device, performance, accessibility and release testing.

OPEN DECISIONS
- AI providers/models and data-processing region.
- Local/on-device AI versus server or hybrid execution.
- Offline feature scope.
- Supported languages and voice modes.
- Proactive monitoring and notification policy.
- Subscription plans, quotas and billing.
- Hosting, storage region and retention.
- Initial integrations and OAuth scopes.
- Minimum Android version and device support matrix.
- Admin roles and recovery ownership.
- iOS release commitment versus future compatibility.

NEXT ACTION
Define MVP and architecture decisions, then implement a secure Android foundation and one complete, tested vertical slice before expanding the feature set.


M. RECOVERED REQUIREMENTS FROM EARLIER CONVERSATIONS
[NOT_STARTED] Voice OFF preserves typing, camera, gallery, PDF/document input, research, visuals and file generation.
[NOT_STARTED] Long-running task controls: Pause, Resume, Stop/Cancel and Take Over, with distinct semantics.
[NOT_STARTED] Browser/task preview and explicit user handoff/return-control workflow.
[NOT_STARTED] Supported-app automation policy that does not depend on AccessibilityService as a universal controller.
[NOT_STARTED] Secure checkout handoff: explicit final order approval; user enters PIN/CVV/OTP directly in trusted payment UI; assistant never collects or stores these secrets.
[NOT_STARTED] Combined multimodal task inputs (voice/text plus camera, gallery, video, PDF and supported files).
[NOT_STARTED] Focus Mode continuity with originating app, task ID, browser/task state and visual/narration position.
[NOT_STARTED] Background execution policy separating backend jobs from Android device-bound work, with required notifications and checkpoint recovery.
[NOT_STARTED] Account-linked entitlement restoration, multi-device policy, access-key revocation/expiry and reinstall continuity.
[NOT_STARTED] Independently verified save status for Hey Assistant library and Android device destination.


N. MULTI-APPLICATION ACCESS, EMERGENCY STOP AND VISUAL EXPORT
[NOT_STARTED] Multi-application integration registry with per-app capabilities, permissions, authentication and limitations.
[NOT_STARTED] User-approved access to supported Android applications using official APIs, intents, connectors and permitted automation.
[NOT_STARTED] Per-integration enable/disable/revoke controls and safe manual takeover for unsupported apps.
[NOT_STARTED] Cross-application task continuity, checkpoints, action history and verification.
[NOT_STARTED] Prominent Emergency Stop independent of voice/model interpretation.
[NOT_STARTED] Emergency Stop halts local capture/playback, blocks new actions, cancels queued work and signals active agents/tools.
[NOT_STARTED] Offline emergency-stop handling with honest remote-cancellation-pending status.
[NOT_STARTED] No automatic resume after emergency stop; explicit user restart required.
[NOT_STARTED] Emergency-stop summary and audit trail.
[NOT_STARTED] Visual explanation export to editable PPTX.
[NOT_STARTED] Visual explanation export to MKV video with requested narration/caption tracks.
[NOT_STARTED] Export pipeline, format/stream validation, progress, cancellation and file-library metadata.
[NOT_STARTED] PPTX/MKV export tests including interruption, low storage, corrupted output and playback validation.



O. REQUIREMENT-BASED FORMS, JOB DISCOVERY AND CREDIBILITY CHECKS
[NOT_STARTED] Identify the correct form/application from the user's natural-language requirement.
[NOT_STARTED] Find official form destinations and distinguish official portals from third-party intermediaries and lookalike sites.
[NOT_STARTED] Fill supported forms in browsers and supported Android applications using user-authorized profile/document information.
[NOT_STARTED] Map form fields, handle supported controls/uploads, validate entries and flag missing or ambiguous information without inventing data.
[NOT_STARTED] Review screen and explicit approval before consequential form submission; verify actual portal confirmation.
[NOT_STARTED] Search current job vacancies and recruitment notices against user-stated role, location, qualification and other criteria.
[NOT_STARTED] Prioritize official employer/recruitment sources and show eligibility, deadlines, pay details where published, and official application links.
[NOT_STARTED] Distinguish active, expired, upcoming, withdrawn and unconfirmed job notices.
[NOT_STARTED] Identify recruitment scam warning signs and explain evidence without unsupported accusations.
[NOT_STARTED] User-configured job alerts with explicit opt-in and controls for categories, locations, frequency and quiet hours.
[NOT_STARTED] Research internet claims and assess them as well-supported, likely true, partly true, misleading, unverified, disputed, contradicted or outdated.
[NOT_STARTED] Cross-check primary and independent sources, dates, context and contradictory evidence; provide citations and explain uncertainty.
[NOT_STARTED] Adapt research output to the user's requested format, audience and depth.



P. USER-DIRECTED DEVICE CONTROL, SECURITY CHECKS AND CLEANUP
[NOT_STARTED] Device capability map by Android version, manufacturer, permissions, APIs and policy limitations.
[NOT_STARTED] Voice/text control of supported device functions and settings through official Android mechanisms.
[NOT_STARTED] Safe handoff to system settings when Android requires user confirmation or permission grant.
[NOT_STARTED] User-triggered device health and security inspection using permitted platform signals and trusted security integrations.
[NOT_STARTED] Malware assessment distinguishes confirmed detection, provider warning, suspicious indicator, heuristic suspicion and no issue detected.
[NOT_STARTED] Scan coverage and inaccessible areas disclosed; no unsupported claim that device is virus-free.
[NOT_STARTED] Storage analysis and cleanup candidate identification within Android scoped-storage and app sandbox rules.
[NOT_STARTED] Cleanup preview showing targets, location, size, reason and reversibility where available.
[NOT_STARTED] Safe cleanup of Hey Assistant cache/temp files and user-approved files through supported Android interfaces.
[NOT_STARTED] Explicit approval before deleting user files, uninstalling apps or changing security-sensitive settings.
[NOT_STARTED] Post-action verification, partial-failure reporting and Emergency Stop handling.
[NOT_STARTED] No root requirement, lock-screen bypass, silent permission grant, cross-app sandbox access or silent system-file deletion.



Q. DOCUMENT DETAIL VERIFICATION AND FORM CONSISTENCY
[NOT_STARTED] Mandatory document verification checkpoint before using extracted document details in forms or other documents.
[NOT_STARTED] Identify document type, purpose, readability, completeness and relevance to the requested task.
[NOT_STARTED] Extract task-relevant fields and label source, OCR confidence and verification status.
[NOT_STARTED] Cross-check names, dates, addresses, qualifications, marks, identifiers and other relevant details across supplied documents and user-confirmed information.
[NOT_STARTED] Detect and clearly report mismatches, missing pages, unreadable fields, expired documents and inconsistent values.
[NOT_STARTED] Use issuing-authority verification routes where available; distinguish visual/OCR checks from proof of authenticity.
[NOT_STARTED] Field-by-field user review and confirmation before document-derived details are entered into consequential forms.
[NOT_STARTED] Verify form fields and attachments match the confirmed source documents and official requirements.
[NOT_STARTED] Explicit user approval before declarations, submission, payment or external sharing.
[NOT_STARTED] Document creation/editing/conversion checks for text, numbers, tables, formulas, page order, layout and missing content.
[NOT_STARTED] Preserve unmodified originals, summarize edits and prevent fabricated credentials, signatures, seals or official endorsements.
[NOT_STARTED] Privacy minimization, sensitive identifier masking where practical, and authorized retention/deletion controls.
[NOT_STARTED] Pause on unreadable, incomplete or conflicting evidence instead of guessing; clearly report automated-check limitations.



R. EXPANDED PERSONAL ASSISTANT AND INTELLIGENCE CAPABILITIES
[NOT_STARTED] Personal Life Manager for tasks, schedules, appointments, reminders, deadlines and goals.
[NOT_STARTED] Context-Aware Assistance using relevant user-approved task and project context.
[NOT_STARTED] Personal Automation Builder for reusable, editable, permission-scoped workflows.
[NOT_STARTED] Personal Knowledge Centre for searchable, provenance-aware document, note and research collections.
[NOT_STARTED] Permission-scoped Screen Understanding for visible screen content and supported app assistance.
[NOT_STARTED] Optional Smart Notification Manager with app/category scopes, user controls and retention settings.
[NOT_STARTED] Advanced Device Health Centre using available battery, storage, connectivity, crash and performance signals.
[NOT_STARTED] Accessibility Assistance for supported voice navigation, screen reading, speech and magnification.
[NOT_STARTED] Multi-Agent Intelligence with central orchestration, isolated contexts, least privilege and audit trails.
[NOT_STARTED] Deep Research Mode with source comparison, evidence gaps, citations and structured outputs.
[NOT_STARTED] AI Development Assistant for authorized code creation, inspection, testing and controlled changes.
[NOT_STARTED] Knowledge Graph and Reasoning with evidence provenance and user correction controls.
[NOT_STARTED] Universal Document Assistant for supported creation, editing, comparison, organization and conversion.
[NOT_STARTED] Spreadsheet Intelligence for formulas, data analysis, validation and charts.
[NOT_STARTED] Learning Tutor with explanations, practice, evaluation and user-authorized progress tracking.
[NOT_STARTED] Exam Preparation using current/supplied syllabi, revision plans, mock tests and progress reports.
[NOT_STARTED] Translation Assistant for supported text, documents, images and conversations.
[NOT_STARTED] Smart Shopping Agent with product/seller comparisons and approval before checkout.
[NOT_STARTED] Travel and Booking Assistant with itinerary research and approval before booking, payment or cancellation.
[NOT_STARTED] Communication Manager for authorized email and supported messaging workflows.
[NOT_STARTED] Real-Time Local Assistant for local services, route planning and supported reservations.
[NOT_STARTED] AI Security Guardian for evidence-based suspicious link, phishing, download and app-risk assessment.
[NOT_STARTED] Permission Control Centre for connected apps, scopes, purpose, usage visibility and revocation.
[NOT_STARTED] Sensitive Information Protection with detection, masking and confirmation before external disclosure.
[NOT_STARTED] Action Approval Centre for scoped approvals of consequential actions.
[NOT_STARTED] Activity and Audit History for user-readable records of access, changes, approvals and outcomes.
[NOT_STARTED] Emergency Privacy Mode to stop controllable capture/automation, block new actions and report limits.
[NOT_STARTED] Backup and Recovery with encrypted authorized backups, integrity checks and user-controlled restore.
[NOT_STARTED] Offline Privacy Mode for supported local functions with transparent cloud/network status.
[NOT_STARTED] Visual AI Workspace for interactive research, documents, diagrams, charts, maps and media.
[NOT_STARTED] Dual AI Personalities with equivalent capabilities and policy-enforced separate/shared memory.
[NOT_STARTED] Live Camera Intelligence with explicit permission, visible capture status and retention controls.
[NOT_STARTED] Before-Action Simulation previewing steps, data access, effects, risks and reversibility.
[NOT_STARTED] Continuous Task Monitoring for explicitly authorized long-running tasks and user-controlled cancellation.
[NOT_STARTED] Central command orchestration across supported capabilities with checkpoints and outcome verification.
[NOT_STARTED] Global capability gating, transparent limitations, scoped consent, action-specific approvals and honest result reporting.



S. MULTI-CHAT, MESSAGING AND MEDIA APPLICATION MANAGEMENT
[NOT_STARTED] Unified workspace for multiple supported messaging, chat and collaboration applications.
[NOT_STARTED] Connected app/account registry with capability, permission, identity and synchronization visibility.
[NOT_STARTED] Unified conversation list with application/account identity clearly preserved.
[NOT_STARTED] Search, filter, pin, archive, mute, read/unread and organize conversations where supported.
[NOT_STARTED] Authorized message reading, summaries, translation, voice-message transcription and attachment previews.
[NOT_STARTED] Draft, edit and translate replies; confirm recipient/account before sending through supported integrations.
[NOT_STARTED] Supported scheduling, follow-up reminders and accurate pending/sent/failed status reporting.
[NOT_STARTED] Conversation summaries, action-item extraction and source-versus-inference distinction.
[NOT_STARTED] Per-app/account synchronization, permissions, retention, export, deletion and disconnect controls.
[NOT_STARTED] Unified searchable chat attachment manager for images, videos, audio, voice notes, documents and links.
[NOT_STARTED] Attachment preview, save, organize, rename, duplicate detection and user-approved removal.
[NOT_STARTED] Media processing for supported OCR, translation, transcription, compression, resizing, conversion and summarization.
[NOT_STARTED] Confirmed destination and recipient before sharing or forwarding selected chat media.
[NOT_STARTED] Suspicious attachment assessment without automatic execution or installation.
[NOT_STARTED] Media control centre for supported music, podcast, audiobook, video, gallery, camera and editing apps.
[NOT_STARTED] Android media-session controls and supported playback, queue, playlist and collection management.
[NOT_STARTED] Unified authorized local media library with search, tags, folders, metadata and natural-language discovery.
[NOT_STARTED] Media organization, duplicate detection, large-file discovery and previewed bulk operations.
[NOT_STARTED] Media creation and processing including slideshows, narrated videos, subtitles, captions and validated exports.
[NOT_STARTED] User-approved media backup, transfer and restore with integrity checks and duplicate handling.
[NOT_STARTED] Cross-chat and media workflows with provenance, scoped permissions, step verification and Emergency Stop.
[NOT_STARTED] Compatibility matrix and safeguards for account separation, encryption, disappearing media, DRM, copyright and unsupported app access.
[NOT_STARTED] No bypass of app locks, authentication, encryption, DRM, restricted downloads or protected private app data.



T. USER-REQUIREMENT-DRIVEN IMAGE GENERATION AND VISUAL CREATION
[NOT_STARTED] Generate original images from natural-language user requirements and intended purpose.
[NOT_STARTED] Interpret subject, audience, style, composition, mood, palette, aspect ratio, dimensions and output constraints.
[NOT_STARTED] Convert detailed prompts into reviewable image briefs and ask clarification only for essential ambiguity.
[NOT_STARTED] Generate requested variations for illustrations, mockups, posters, banners, thumbnails, social graphics, educational visuals and presentation artwork.
[NOT_STARTED] Reference-guided image generation using user-authorized images and instructions.
[NOT_STARTED] Supported image editing including background changes/removal, object edits, restoration, enhancement, expansion, crop, resize and style transformation.
[NOT_STARTED] Preserve originals and create separate edited outputs unless the user explicitly chooses otherwise.
[NOT_STARTED] Handle exact text, language, branding and layout requirements with review and correction where image rendering is imperfect.
[NOT_STARTED] Distinguish generated images, reference images and edited outputs; do not present synthetic images as documentary evidence.
[NOT_STARTED] Allow review, targeted revisions, variations, regeneration and version retention.
[NOT_STARTED] Export, save, organize, download, share and delete generated images with verified outcomes and appropriate permissions.
[NOT_STARTED] Disclose cloud processing and obtain authorization before sending user reference images to external generation services.
[NOT_STARTED] Validate requested subject, style, composition, dimensions, text-sensitive elements and output integrity; report limitations honestly.
[NOT_STARTED] Apply safety, copyright, trademark, publicity/personality-rights and anti-deception requirements.
