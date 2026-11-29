# AGENTS.md

## Browser usage

- Use the AI tool’s built-in local browser (Codex or Zcode) first for browser work. Use Chrome only if that browser does not work and after obtaining Steve’s explicit authorization.

## Parallelization & Subagents
- NEVER spawn more than 2 agents in parallel; launch additional agents only after earlier ones complete.

## Secrets Management (macOS Keychain)
- Store all secrets in the macOS login keychain (`security add-generic-password -a steve -s <SERVICE> -w`); NEVER commit real values or key files (`.jks`, `.p12`, `.p8`, `.env`).
- Read secrets via `~/Desarrollo/boveda.sh get <SERVICE>`.
- Mirror rotated secrets into the macOS Passwords app (iCloud) keeping the same service name.
