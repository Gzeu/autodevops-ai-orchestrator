# CI audit — autodevops-ai-orchestrator

Last detected failure: test (20.x), test (18.x), test (18.x), test (20.x)

## Verification checklist
- `permissions: contents: read` in workflow
- `cache:` only when a lockfile is committed (npm / pnpm / yarn / pip / Cargo.lock)
- Build and test commands match the detected stack (JavaScript)
- No secrets in env; no dependency upgrade before CI is green

## Local reproduction
```
npm install
```
