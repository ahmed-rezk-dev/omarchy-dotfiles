---
name: fix-llm-wiki-extension-load
description: Fix llm-wiki extension load failure caused by unmet dependencies
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-05T07:53:39.424Z
  updated: 2026-12-05T07:53:39.424Z
  sessions:
    - 01a2452f-95c4-75b2-b11c-b8f5ea3b5a99
  projects:
    - /tmp
---

# Fix llm-wiki Extension Load Failure

When omp shows: `Failed to load extension ~/.omp/plugins/node_modules/@zosmaai/pi-llm-wiki/dist/extensions/llm-wiki/index…`

## Diagnosis

Check if dependencies are installed:
```bash
cd ~/.omp/plugins/node_modules/@zosmaai/pi-llm-wiki
npm ls 2>&1 | grep "UNMET DEPENDENCY" | head -5
```

## Fix

Install missing dependencies with legacy peer deps to resolve conflicts:
```bash
cd ~/.omp/plugins/node_modules/@zosmaai/pi-llm-wiki
npm install --legacy-peer-deps
```

The `--legacy-peer-deps` flag is required because `@tobilu/qmd` expects `typescript@^5.9.3` but the plugin uses `typescript@^7.0.2`.

## Verify

```bash
cd ~/.omp/plugins/node_modules/@zosmaai/pi-llm-wiki
node -e "import('./dist/extensions/llm-wiki/index.js').then(() => console.log('OK')).catch(e => console.error(e.message))"
```

Should print `OK`. Restart omp to pick up the extension.
