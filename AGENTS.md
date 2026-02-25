# AGENTS.md

## Cursor Cloud specific instructions

This is a **pnpm monorepo** (uni-app cross-platform framework SDK). No external services, databases, or Docker are needed.

### Key commands

See `package.json` scripts for the full list. Summary:

- **Install**: `pnpm install --frozen-lockfile`
- **Lint**: `npm run lint`
- **Test**: `npm run test` (requires `uts` package to be built first — see below)
- **Build all**: `npm run build`
- **Build subsets**: `npm run build:h5`, `npm run build:app`, `npm run build:mp`
- **Build single package**: `node scripts/build.js <package-name>`

### Non-obvious caveats

1. **PATH must include `node_modules/.bin`**: The build scripts invoke tools like `tsc`, `rollup`, `vite` directly. Run `export PATH="/workspace/node_modules/.bin:$PATH"` before build/test commands, or use `npx`.

2. **`uts` package must be built before running tests**: `npm run test` calls `node scripts/test.js` which requires `packages/uts/dist`. Build it first: `node scripts/build.js uts` (with `node_modules/.bin` in PATH).

3. **Playground tests require full build**: The 7 failing test suites under `packages/playground/__tests__/` are snapshot/integration tests that depend on multiple packages being built. Run `npm run build` to produce all dist artifacts before these tests will pass. Core unit tests (167/174 suites) pass without a full build.

4. **UTS native binaries**: Platform-specific `.node` addons for UTS transpilation (Kotlin/Swift/ArkTS) are only available for certain OS/arch combinations. On linux-x64-glibc the `uts-linux-x64-gnu` package resolves but may warn about libc compatibility. This does not block most tests.

5. **SSR playground dev server**: `cd packages/playground/ssr && npm run dev:ssr` starts a Vite SSR dev server on port 5173. Requires H5 packages to be built first (`npm run build:h5`).

6. **`preinstall` enforces pnpm**: The root `package.json` has `npx only-allow pnpm`, so `npm install` or `yarn install` will fail.
