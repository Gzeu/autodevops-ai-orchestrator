# CI audit — autodevops-ai-orchestrator

Last detected failure: test (18.x): The strategy configuration was canceled because "test._20_x" failed · test (20.x): ##[error]  2:8  error  'winston' is defined but never used  no-unused-vars

## Verification checklist
- `permissions: contents: read` in workflow
- `cache:` only when a lockfile is committed (npm / pnpm / yarn / pip / Cargo.lock)
- Build and test commands match the detected stack (JavaScript)
- No secrets in env; no dependency upgrade before CI is green

## Local reproduction
```
npm install
```
