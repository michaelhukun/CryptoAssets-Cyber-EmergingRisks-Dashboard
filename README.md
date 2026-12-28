# CryptoAssets-Cyber-EmergingRisks-Dashboard

A single-page risk-monitoring dashboard tracking whether frontier AI and quantum computing threaten ECDSA-signed crypto assets.

## Scope

BTC, ETH, SOL, ADA, DOT, POL, TRX, BNB, XRP — all signed with ECDSA (secp256k1) or the closely related EdDSA (Ed25519).

## What it shows

- **Overview** — post-quantum readiness score per asset, asset detail cards, and a snapshot history of past readiness scores.
- **Spears** (attack progress), split into two risk factors:
  - Frontier-AI models on cryptography — a dated timeline of AI-assisted cryptanalysis claims, including the CIRG (Cryptography Incident Review Group, cirg.org) review of Anthropic's lattice-cryptanalysis papers.
  - Quantum computing on cryptography — qubit-count hardware progress, error-correction/noise-cancellation milestones, and how many qubits are needed to crack each curve.
- **Shields** (asset roadmaps) — each chain's published post-quantum migration roadmap and implementation stage, filterable by asset.

## Dashboard controls

- **Save dated snapshot** — records today's readiness scores, who saved them and when.
- **Request data refresh** — logs a timestamped request (the page is static/sandboxed and can't fetch live data itself; this flags that a refresh is wanted).
- **Add blockchain** — adds a new asset as a pending-research placeholder card immediately.
- **Remove** (on each asset card) — deletes a pending request outright, or hides a researched asset from the page (its research stays on file).

## Status

All figures are a curated research snapshot (last compiled 2026-12-28), not a live feed. Readiness scores are this analyst's own 0–100 relative estimate, not an official metric. See the page's own "Methodology, caveats & how to keep this current" section for full detail and sourcing.

## Deployment note

This file (`index.html`) is a plain, self-contained page with inline data and vanilla JS/D3 charts. It is built to run as a published artifact on claude.ai (using that platform's `db`/`user` capabilities for persistence — saved snapshots, pending requests, and removed assets). Opened as a plain local file or on a different static host, those capabilities resolve to unavailable and the page falls back to read-only mode (the controls will report that saving isn't available).
