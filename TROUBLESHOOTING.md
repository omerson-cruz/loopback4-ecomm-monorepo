# Troubleshooting Guide

This document contains solutions to common issues encountered when working with this LoopBack 4 monorepo.

## Build Issues

### Error: Cannot find module 'dist/index.js'

**Symptoms:**
```
Error: Cannot find module '/path/to/packages/shopping/dist/index.js'
Please verify that the package.json has a valid "main" entry
```

**Cause:**
TypeScript's incremental compilation cache (`.tsbuildinfo` file) can become out of sync when the `dist` folder is deleted manually. TypeScript thinks the build is up-to-date even though compiled files are missing.

**Solution:**
Run the clean command before building:
```bash
npm run clean
npm run build
```

Or from a specific package:
```bash
cd packages/shopping
npm run clean && npm run build
```

The `clean` script removes both `dist*` folders and `*.tsbuildinfo` files, forcing a fresh compilation.

---

## Development Workflow

### Using tsx vs node for Development

**tsx (recommended for development):**
- Runs TypeScript files directly without compilation
- Supports watch mode for automatic reloading
- No need for `dist` folder

**node (production-like):**
- Requires compiled JavaScript in `dist/` folder
- Must run `npm run build` before starting
- Faster startup, but requires rebuild on changes

---

## Environment Configuration

### Loading Environment Variables

**With node:**
```bash
node -r dotenv/config your-script.js
```

**With tsx:**
Option 1 (recommended):
```bash
tsx --env-file=.env your-file.ts
```

Option 2:
```bash
tsx -r dotenv/config your-file.ts
```

Option 3 - Import in code:
```typescript
import 'dotenv/config'
```

---
