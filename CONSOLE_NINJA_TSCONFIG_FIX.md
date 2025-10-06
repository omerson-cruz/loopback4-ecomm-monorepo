# Console Ninja & TypeScript Configuration Fix

## Problem Summary

When attempting to run the LoopBack 4 application with Console Ninja and direct TypeScript execution, several errors occurred that prevented the application from starting.

## Issues Encountered

### 1. Missing `tsconfig.json` Files

**Error:**
```
Cannot read file '/home/omersonc/sbox/lb4/lb4-ecomm-sample/packages/shopping/tsconfig.json'
```

**Cause:**
- The `strong-globalize` package (a LoopBack dependency) scans for `tsconfig.json` files during initialization
- Only `tsconfig.build.json` existed in the package directories
- Missing `tsconfig.json` in both `packages/shopping/` and `packages/recommender/`

**Solution:**
Created `tsconfig.json` files in both package directories:

```json
{
  "$schema": "http://json.schemastore.org/tsconfig",
  "extends": "@loopback/build/config/tsconfig.common.json",
  "compilerOptions": {
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src"]
}
```

### 2. Missing Compiled JavaScript Files

**Error:**
```
Error: Cannot find module '/home/omersonc/sbox/lb4/lb4-ecomm-sample/packages/shopping/dist/index.js'
```

**Cause:**
- The application was never compiled from TypeScript to JavaScript
- The `dist/` folder was empty or didn't contain `index.js`
- Node.js cannot run TypeScript directly - it needs compiled JavaScript

**Solution:**
Run the build process:
```bash
npm run build
```

### 3. TypeScript Direct Execution Failures

**Attempted with `tsx`:**
```
Error: The definition of model property ShoppingCartItem.productId is missing `type` field
```

**Attempted with `ts-node`:**
```
ResolutionError: The key 'repositories.ProductRepository' is not bound to any value
```

**Cause:**
LoopBack 4 is designed to run from compiled JavaScript, not directly from TypeScript source:

1. **Decorator Metadata**: LoopBack relies on TypeScript's `emitDecoratorMetadata` feature for type inference. Tools like `tsx` don't fully support this.

2. **Project Root Issue**: In [application.ts:83](packages/shopping/src/application.ts#L83), `projectRoot` is set to `__dirname`, which resolves to `src/` when running TypeScript directly, breaking the boot process.

3. **File Extension Mismatch**: Boot options in [application.ts:89](packages/shopping/src/application.ts#L89) specify `.controller.js` extensions, not `.ts`.

4. **Architecture Design**: The LoopBack 4 bootstrapper expects compiled output in the `dist/` directory.

## Final Solution

### Development Workflow

Use the watch-and-rebuild script for development:

```bash
npm run start:app:dev
```

This script (defined in root `package.json`):
- Watches `packages/shopping/src` for TypeScript changes
- Automatically rebuilds on file changes
- Runs the compiled JavaScript from `dist/index.js`
- Includes dotenv support for environment variables

### Alternative: Build + Watch in Separate Terminals

**Terminal 1 - Build Watch:**
```bash
cd packages/shopping
npm run build:watch
```

**Terminal 2 - Run Application:**
```bash
npm run start:app
```

### Production Build

For production deployment:
```bash
npm run build    # Build all packages
npm start        # Start both shopping app and recommender service
```

## Key Takeaways

1. **LoopBack 4 requires compilation** - It's not designed for direct TypeScript execution
2. **Build first, then run** - Always ensure `npm run build` has completed successfully
3. **Use the provided scripts** - The monorepo has proper npm scripts configured for development
4. **tsconfig.json is required** - Some dependencies scan for this file even if `tsconfig.build.json` is used for compilation

## Console Ninja Integration with Multiple Services

### Running Both Services in Development Mode

Added new npm scripts to support running both the shopping app and recommender service with Console Ninja:

```json
{
  "start:app:dev": "console-ninja nodemon --watch packages/shopping/src --ext ts --exec \"npm run build --prefix packages/shopping && node -r dotenv/config packages/shopping/dist/index.js\"",
  "start:recommender:dev": "console-ninja nodemon --watch packages/recommender/src --ext ts --exec \"npm run build --prefix packages/recommender && node packages/recommender/dist/index.js\"",
  "start:dev": "concurrently --kill-others \"npm run start:app:dev\" \"npm run start:recommender:dev\""
}
```

**Usage:**

Run both services with auto-reload and Console Ninja monitoring:
```bash
npm run start:dev
```

Run individual services:
```bash
npm run start:app:dev        # Shopping app only
npm run start:recommender:dev # Recommender service only
```

### Console Ninja with Concurrently - Important Notes

**❌ This doesn't work:**
```json
"start:dev": "console-ninja concurrently --kill-others \"npm run start:app:dev\" \"npm run start:recommender:dev\""
```

**Error encountered:**
```
/bin/sh: 1: run: not found
/bin/sh: 1: start:app:dev: not found
```

**Why it fails:**
When you prefix `concurrently` with `console-ninja`, it incorrectly parses the quoted arguments as separate shell commands instead of arguments to `concurrently`.

**✅ Correct approach:**
Prefix each individual service command with `console-ninja`, not the `concurrently` wrapper. This allows Console Ninja to monitor each spawned process independently.

### How It Works

1. **`start:app:dev`** and **`start:recommender:dev`** each have `console-ninja` prefixed to their `nodemon` commands
2. **`start:dev`** uses `concurrently` (without `console-ninja` prefix) to run both services
3. Console Ninja attaches to each individual process when it starts
4. Both services get live inline console output in VS Code
5. File watching triggers automatic rebuilds on TypeScript changes

## Files Modified

- Created: `packages/shopping/tsconfig.json`
- Created: `packages/recommender/tsconfig.json`
- Modified: `package.json` (added `start:app:dev`, `start:recommender:dev`, and `start:dev` scripts)

## Related Documentation

- [LoopBack 4 Boot Process](https://loopback.io/doc/en/lb4/Booting-an-Application.html)
- [TypeScript Decorator Metadata](https://www.typescriptlang.org/docs/handbook/decorators.html#metadata)
- [LoopBack 4 Error Codes](https://loopback.io/doc/en/lb4/Error-codes.html#cannot_infer_property_type)
- [Console Ninja Documentation](https://github.com/wallabyjs/console-ninja)
