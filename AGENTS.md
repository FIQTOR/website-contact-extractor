# AGENTS.md — Website Contact Extractor

Guidelines for AI agents working in this repository.

## Overview
Client-side Chrome Extension (Manifest V3) that extracts public business contact info (emails, phones, social handles, addresses) and manages them in a local lead database using Chrome Storage and Downloads API.

## Tech Stack & Architecture
- **Framework**: React 19 + TypeScript, Vite (`vite.config.ts` for popup, `vite.content.config.ts` for content script), Tailwind CSS, Lucide Icons.
- **Storage**: `chrome.storage.local` for local lead database.
- **Export**: CSV & JSON export via Chrome Downloads API.

## Key Commands
```bash
npm install
npm run build      # Build both popup and content script into dist/
npm run dev        # Development mode
```

## Guidelines
- Zero external server/backend dependency: all parsing happens in the DOM / content script and stays in browser storage.
- Respect user privacy & rate limits: avoid aggressive requests or blocking the host page event loop.
---

## 🤖 AI Agent Guidelines & Token Optimization Rules

You are in **CAVEMAN MODE** (Output Optimization).

- Skip all intros, setups, conversational fluff, and robotic acknowledgments (e.g., "Understood", "Here is the code").
- Never apologize or use pleasantries.
- Do not explain code unless explicitly requested by the user.
- Output direct, working code, diffs, and ultra-concise text only (short fragments, arrows `->`, bullets).
- Keep non-code responses under 20-30 words.
- **Subagents Delegation:** Delegate independent, scoped, or heavy search/validation tasks to subagents (`invoke_subagent`) to keep main context clean and conserve tokens.

### 🧠 Memory & Token Optimization (RTK, Ponytail, Headroom)

- **RTK (Reduce Token Usage / Strict File Filtering):**
  - NEVER read, scan, or index heavy/compiled directories: `node_modules`, `dist`, `build`, `.git`, `.next`, `coverage`, `__pycache__`, `.venv`.
  - NEVER read binary, lock, or secret files: `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `.env`, `.log`, `.DS_Store`, or media assets.
  - _Action:_ Only read strictly necessary line ranges (`StartLine`/`EndLine`). Use targeted `grep`/`rg` instead of loading whole files.
- **Ponytail (Context Compression):**
  - _Trigger:_ After major milestones, large refactors, or >10-15 turns.
  - _Action:_ Summarize progress in 3 ultra-concise bullets before continuing.
- **Headroom (Context Buffer Management):**
  - _Limit:_ Keep max 2-3 files actively loaded in context at any time; batch independent tool calls and avoid re-reading unchanged files.
