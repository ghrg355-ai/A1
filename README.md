# Hey Assistant — A1

A1 is the product and engineering repository for **Hey Assistant**, an Android-first, voice-first, multimodal personal AI assistant.

## Current status — 30 December 2026

**Documentation and planning stage.** The repository audit found no Android application source, backend implementation, database schema, CI workflow or automated test suite. Features described in the master prompt are planned requirements, not currently available functionality.

## Start here

1. [Master Product Requirements and Development Prompt](HEY_ASSISTANT_MASTER_DEVELOPMENT_PROMPT.txt)
2. [Repository Audit Report](docs/REPOSITORY_AUDIT.md)
3. [Feature Availability Register](docs/FEATURE_AVAILABILITY.md)

## Product direction

Hey Assistant is intended to combine voice and text interaction, a central assistant with controlled specialist agents, memory and decision-making, research and evidence verification, authorized browser and form workflows, camera and video intelligence, visual explanations with synchronized narration, professional file generation, personal productivity, integrations and device diagnostics.

## Development policy

- Inspect existing code and research multiple relevant repositories before implementing a subsystem.
- Check source licences, maintenance, security and compatibility.
- Keep requirements, implementation, tests and acceptance status separate.
- Never claim a feature is available without implementation and test evidence.
- Never commit credentials or private user data.
- Follow Android and app-store restrictions.
- Require explicit approval for consequential external actions.

## Repository visibility

The repository was observed as **public** during the 30 December 2026 audit. Do not place secrets or private data here. Change visibility only through an owner-authorized GitHub settings action.

## Status vocabulary

NOT_STARTED, IN_PROGRESS, IMPLEMENTED_UNVERIFIED, TESTED, DEVICE_VERIFIED, ACCEPTED, BLOCKED, DEFERRED.

This repository is not yet a release-ready application. The next milestone is requirements confirmation, architecture decisions, Android project foundation and a tested end-to-end MVP slice.
