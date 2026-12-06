# BLACKWOOD TSC

A local technical-service workbench for inspecting files and laboratory data. Its browser portal brings together vector drawing preparation, firmware log diagnostics, knowledge retrieval, local AI and offline analysis tools.

**Captured build: TSC v0.9.0-tech-intel (Night Shift 009 lineage) with C002-R1 localization changes.** This portfolio repository contains documentation, diagrams and screenshots. The application source, internal datasets and executable runtime are separate.

## See it running

[View the complete screenshot gallery](SCREENSHOTS.md) for all 13 original deployment captures and the separate C002-R1 development set.

![PDF2CNC — toolpath simulation](screenshots/deployment/12-pdf2cnc-toolpath-simulation.webp)

## Features and scope

- **Verified** in recorded tests: vector PDF processing, preview and toolpath simulation, firmware log interpretation, file-based inspection and local knowledge search.
- **Verified in a lab**: static binary triage and selected Ghidra workflows, synthetic IQ analysis and protocol decoding, storage-image inspection and training dataset checks.
- **Limited or blocked**: hardware SMART access depends on privileges. Raster interpretation remains experimental. CNC actuation, radio transmission and GPU fine-tuning are outside the verified scope.

[Architecture](ARCHITECTURE.md) · [Test results](TEST-RESULTS.md) · [Requirements](HARDWARE-REQUIREMENTS.md) · [Limitations](LIMITATIONS.md) · [Publication review](PUBLICATION-REVIEW.md)

## Contributions

The human operator defined the separation between TSC and JCC and the boundaries for local testing. Google Antigravity developed the TSC research prototypes and recorded their original acceptance evidence. OpenAI Codex independently reran the documented verification suite during Mission 017 and prepared this portfolio package. Valentýna coordinated parts of the BLACKWOOD review workflow. Available records do not establish authorship of a TSC source module for that role.
