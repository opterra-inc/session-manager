# Phase 1: Foundation -- Sandbox & IPC Surface - Validation

Extracted from 01-RESEARCH.md Validation Architecture section.

## Test Framework

| Property | Value |
|----------|-------|
| Framework | Manual code review (security audit -- no automated test suite applicable) |
| Config file | N/A |
| Quick run command | `grep -rn 'ipcMain.handle\|ipcMain.on' src/main/` |
| Full suite command | N/A -- manual verification against IPC inventory table |

## Phase Requirements -> Test Map

| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| IPC-01 | All IPC channels enumerated and tiered | manual | Cross-reference preload (104) against handler files | N/A |
| IPC-02 | Sandbox impact documented | manual | Verify `sandbox: false` at src/main/index.ts:36 | N/A |
| IPC-03 | Sender verification assessed | manual | `grep -rn 'event.sender' src/main/ipc-handlers/` confirms no identity checks | N/A |

## Sampling Rate

- **Per task:** Verify each tier assignment against handler source code
- **Phase gate:** All 104 channels accounted for in inventory table; sandbox analysis complete
