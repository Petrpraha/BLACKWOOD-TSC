# Architecture

![Component diagram for the TSC laboratory workbench](diagrams/components.svg)

The FastAPI application serves a browser portal and dispatches heavier operations through background jobs. Inputs are explicitly supplied files, text and synthetic fixtures. The module registry distinguishes tested functions, optional tools and blocked operations.

Vector drawing analysis produces file exports and a simulated toolpath. Firmware diagnostics operates on input logs and static metadata. Reverse Lab integrates local static-analysis tools when installed. SDR and storage modules operate on uploaded captures or disk-image fixtures. Knowledge functions combine local SQLite FTS5 retrieval with optional llama.cpp generation. An optional Knowledge Factory integration sits outside the base portal. The portfolio capture used an isolated copy with a separate writable workspace.
