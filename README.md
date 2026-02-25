# Project Manager (Raycast extension)

Raycast frontend for the [pm CLI](https://github.com/shanberg/project-manager). Configure paths, create projects, list, archive, and add session notes from Raycast.

**Requires:** The **pm** CLI must be installed (see [project-manager](https://github.com/shanberg/project-manager)). This extension is not in the Raycast Store; run it in dev mode.

## Local dev setup

1. **GitHub token for npm:** The extension depends on [`@shanberg/project-schema`](https://github.com/users/shanberg/packages/npm/package/project-schema) from GitHub Packages. Ensure `.npmrc` has `@shanberg:registry=https://npm.pkg.github.com` and add auth (e.g. `//npm.pkg.github.com/:_authToken=YOUR_GITHUB_TOKEN`). See [GitHub Packages](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-npm-registry).

2. **Install the pm CLI** on this machine (required at runtime):
   - **Homebrew:** `brew tap shanberg/s && brew install shanberg/s/project-manager`
   - **Or from source:** clone [project-manager](https://github.com/shanberg/project-manager) and `npm link`

3. **Install and run the extension:**
   ```bash
   cd project-manager-raycast
   npm install
   npm run dev
   ```
   Leave `npm run dev` running so Raycast loads the extension in dev mode.

4. **Raycast:** Open Preferences → Extensions → Project Manager. Set **Active Projects Path** and **Archive Path**. Leave **pm CLI Path** empty to use `pm` from PATH.

**After updates:** `git pull && npm install && npm run dev` (restart the dev process to pick up changes).
