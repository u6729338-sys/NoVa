# SHADOW — Personal AI Intelligence System

> Android-first personal assistant project. The GitHub repository remains named `NoVa`; the product and application branding is **SHADOW**.

## Project status

SHADOW is being developed from the existing NOVA codebase. The goal is to preserve working functionality and evolve it incrementally rather than replace it with a new application.

**Current repository status:** source restoration and rebranding are in progress. A feature listed in this roadmap is not necessarily implemented.

## Product goals

- A personal assistant experience, not simply a browser-based chatbot.
- Android-first user experience, with a modular architecture that can support additional platforms later.
- Multiple configurable AI providers, with clear online/offline capability boundaries.
- Conversation history, useful long-term memory, notes, tasks, and reminders.
- Voice input and spoken responses.
- A floating assistant overlay, with permissions requested only when needed.
- Document ingestion and question answering over user-provided files.
- Optional screen or camera assistance, only after explicit user permission and clear user control.
- User approval before consequential actions such as spending money, publishing content, or changing the assistant's own configuration.

## Development principles

1. **Preserve before changing.** Inspect existing source and behavior before editing or removing anything.
2. **Small, reviewable changes.** Keep changes focused and document each meaningful change.
3. **No false feature claims.** Mark a capability complete only after implementation and a relevant test.
4. **Least privilege.** Request only the Android permissions needed for a feature, at the point they are needed.
5. **User control.** Make automation visible, interruptible, and subject to approval for consequential actions.
6. **Data compatibility.** Do not rename or discard existing storage keys, databases, preferences, or platform channels without a migration plan.
7. **Evidence-based testing.** Distinguish static inspection, automated tests, emulator tests, and real-device tests in reports.

## Planned architecture

This is a target structure, not a claim that all modules currently exist:

- **Presentation:** chat, conversation history, settings, assistant identity, and status indicators.
- **Assistant orchestration:** routes requests to the selected provider or local capability.
- **Provider adapters:** isolated integrations for remote and local AI providers.
- **Memory and personal data:** explicit storage, retrieval, export, and deletion controls.
- **Voice:** speech input and text-to-speech adapters.
- **Android integration:** overlay, notifications, background work, and permission handling.
- **Knowledge:** document import, indexing, and grounded retrieval.
- **Safety and approvals:** permission checks, action previews, confirmations, and audit history.

## Suggested milestones

### 0. Source recovery and baseline
- Restore the known working Flutter application source.
- Record the existing app identifier, storage keys, Android channels, dependencies, and backend contracts.
- Run existing tests and build before making behavioral changes.

### 1. SHADOW identity and compatibility
- Apply the approved SHADOW logo and application branding.
- Keep the repository name `NoVa`.
- Preserve existing application data and native integration contracts.
- Verify app launch, navigation, and existing features after rebranding.

### 2. Core assistant reliability
- Stabilize provider selection and error handling.
- Improve conversation persistence and memory controls.
- Verify voice input and spoken responses.
- Implement dependable reminders and notifications.

### 3. Android assistant experience
- Repair and test the floating overlay permission flow.
- Add clear overlay status and controls.
- Verify behavior across app restarts and device reboots where supported.

### 4. Knowledge and advanced assistance
- Add document ingestion and source-grounded answers.
- Develop optional screen/camera assistance with explicit consent.
- Add bounded automation with previews, approvals, and logs.

### 5. Optimization and release
- Measure startup time, memory use, battery impact, and network use.
- Test on supported Android versions and representative devices.
- Produce signed release artifacts only after release checks pass.

## Repository contribution checklist

Before merging a change:

- [ ] Identify the files and existing behavior affected.
- [ ] Preserve backward compatibility or document a migration.
- [ ] Add or update tests for changed behavior.
- [ ] Run formatting, static analysis, tests, and the Android build where available.
- [ ] Record commands run and their actual results.
- [ ] List anything not tested, especially real-device behavior.
- [ ] Update this document if project status or architecture materially changes.

## External project references

Jarvis and OpenJarvis may be evaluated as separate reference projects. Review their source, licenses, dependencies, and security implications before selectively adapting code. Do not merge entire projects or copy components blindly.

## Honest status labels

Use these labels in project reports:

- **Implemented:** code exists and the relevant behavior has been verified.
- **Partially implemented:** some behavior exists, with specific gaps listed.
- **Planned:** design or task exists, but implementation is not complete.
- **Not tested:** implementation may exist, but no relevant test has been run.
- **Blocked:** work cannot proceed until a named dependency or access issue is resolved.
