# Project: Holographic

> **WORK HERE** — Project context only.

## Overview
Browser-based holographic illusion using asymmetric off-axis projection (Three.js) with real-time face tracking.

## Project-Specific Notes
- Stack: Vanilla JS, Three.js (r128), TensorFlow.js / MediaPipe Face Mesh
- No build tools — single `index.html` served via local HTTP server
- Port: `8000` (python) or default `npx serve`
- Current state: Gemini API tracking (to be replaced with local TFJS)
- Key technique: Off-axis projection via `camera.setViewOffset()` + head position smoothing
- Target: 30-60 FPS local face tracking, zero network latency
