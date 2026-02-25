# Project Manager (Raycast extension)

Raycast frontend for the [pm CLI](https://github.com/shanberg/project-manager). Configure paths, create projects, list, archive, and add session notes from Raycast.

**Requires:** The **pm** CLI must be installed (see [project-manager](https://github.com/shanberg/project-manager)). This extension is not in the Raycast Store; run it in dev mode.

## Local dev setup

1. **Clone both repos as siblings** (same parent directory), e.g.:
   ```bash
   cd ~/dev
   git clone https://github.com/shanberg/project-manager.git
   git clone https://github.com/shanberg/project-manager-raycast.git
   ```

2. **Install the pm CLI** on this machine:
   - **Homebrew:** `brew tap shanberg/s && brew install shanberg/s/project-manager`
   - **Or from source:** `cd project-manager && npm link` (use this when developing the CLI)

3. **GitHub token for npm:** The extension depends on `@shanberg/project-manager` (sibling). That package depends on `@shanberg/project-schema` from GitHub Packages. Add a `.npmrc` with auth, or ensure `@shanberg:registry=https://npm.pkg.github.com` and a token (see [GitHub Packages](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-npm-registry)).

4. **Install and run the extension:**
   ```bash
   cd project-manager-raycast
   npm install
   npm run dev
   ```
   Leave `npm run dev` running so Raycast loads the extension in dev mode.

5. **Raycast:** Open Preferences → Extensions → Project Manager. Set **Active Projects Path** and **Archive Path**. Leave **pm CLI Path** empty to use `pm` from PATH.

**After updates:** `git pull && npm install && npm run dev` (restart the dev process to pick up changes).
