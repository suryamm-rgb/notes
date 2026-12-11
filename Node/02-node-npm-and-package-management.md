# npm and Package Management

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What npm Is](#1-what-npm-is)
2. [package.json Fields](#2-packagejson-fields)
3. [Installing and Removing Packages](#3-installing-and-removing-packages)
4. [Semantic Versioning and Ranges](#4-semantic-versioning-and-ranges)
5. [dependencies vs devDependencies and Friends](#5-dependencies-vs-devdependencies-and-friends)
6. [npm Scripts](#6-npm-scripts)
7. [npx and Running Package Binaries](#7-npx-and-running-package-binaries)
8. [Lockfiles](#8-lockfiles)
9. [npm ci and Reproducible Installs](#9-npm-ci-and-reproducible-installs)
10. [How node_modules Is Laid Out](#10-how-node_modules-is-laid-out)
11. [Updating and Inspecting Dependencies](#11-updating-and-inspecting-dependencies)
12. [Workspaces and Monorepos](#12-workspaces-and-monorepos)
13. [Security and npm audit](#13-security-and-npm-audit)
14. [Configuration with npmrc](#14-configuration-with-npmrc)
15. [Publishing a Package](#15-publishing-a-package)
16. [pnpm and Yarn Compared](#16-pnpm-and-yarn-compared)
17. [Common Pitfalls](#17-common-pitfalls)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. What npm Is

**npm** has three meanings:

1. The **registry**: a public database of packages at registry.npmjs.org.
2. The **command-line tool** (`npm`) that installs and manages packages. It ships with Node.js.
3. The **company/service** behind them (owned by GitHub/Microsoft).

A **package** is a folder with a `package.json`. A **dependency** is a package your project needs. Installing a package downloads it (and its own dependencies) into `node_modules/`.

```bash
npm --version
npm help install
npm init -y
npm install lodash
```

```js
const _ = require('lodash');
console.log(_.chunk([1, 2, 3, 4], 2)); // [ [ 1, 2 ], [ 3, 4 ] ]
```

### 1.1 Why a package manager at all

- Reuse well-tested code instead of writing everything.
- Pin and share exact versions with a team.
- Resolve a tree of dependencies automatically.
- Provide runnable tools (linters, bundlers, test runners).
- Provide a standard way to publish and consume libraries.

### 1.2 The moving parts

| Piece | Role |
| --- | --- |
| `package.json` | Declares your project and its dependency ranges |
| `package-lock.json` | Records the exact resolved tree |
| `node_modules/` | The installed packages (never commit it) |
| Registry | Where tarballs are downloaded from |
| Cache (`~/.npm/_cacache`) | Local store to avoid re-downloading |

---

## 2. package.json Fields

### 2.1 A realistic example

```json
{
  "name": "@acme/orders-api",
  "version": "1.4.2",
  "description": "Orders service",
  "private": true,
  "type": "module",
  "main": "./src/index.js",
  "exports": "./src/index.js",
  "bin": { "orders": "./bin/cli.js" },
  "files": ["src", "bin"],
  "scripts": {
    "start": "node src/index.js",
    "dev": "node --watch src/index.js",
    "test": "node --test",
    "lint": "eslint ."
  },
  "engines": { "node": ">=20" },
  "dependencies": { "express": "^4.19.2" },
  "devDependencies": { "eslint": "^9.0.0" },
  "keywords": ["orders", "api"],
  "license": "MIT",
  "repository": { "type": "git", "url": "git+https://github.com/acme/orders.git" },
  "author": "Ada <ada@example.com>"
}
```

### 2.2 Identity fields

| Field | Notes |
| --- | --- |
| `name` | Lowercase, no spaces, URL-safe, up to 214 chars. Scoped names look like `@scope/name`. Required for publishing |
| `version` | Semver `MAJOR.MINOR.PATCH`. Required for publishing |
| `description` | Shown in search results |
| `keywords` | Array for search |
| `license` | SPDX identifier (`MIT`, `Apache-2.0`, `ISC`) or `UNLICENSED` |
| `author`, `contributors` | People |
| `homepage`, `bugs`, `repository` | Links |
| `funding` | Sponsorship URL |

### 2.3 Entry point fields

| Field | Notes |
| --- | --- |
| `main` | Legacy CommonJS entry (default `index.js`) |
| `exports` | Modern, encapsulated, conditional entry points (see `01-node-modules.md`) |
| `imports` | Private `#alias` mapping |
| `type` | `module` or `commonjs` |
| `types` | TypeScript declaration entry |
| `bin` | Executables to link into `node_modules/.bin` (or global bin when installed globally) |
| `man` | Man pages |

`bin` can be a string or an object:

```json
{ "bin": "./cli.js" }
{ "bin": { "mytool": "./cli.js", "mytool-admin": "./admin.js" } }
```

The file must start with `#!/usr/bin/env node`.

### 2.4 Publishing control

| Field | Notes |
| --- | --- |
| `private` | `true` blocks `npm publish`. Use for apps |
| `files` | Allowlist of files included in the tarball (always includes `package.json`, `README`, `LICENSE`) |
| `publishConfig` | Registry, access (`public` for scoped), tag |
| `.npmignore` | Denylist (if `files` is absent) |

### 2.5 Environment fields

| Field | Notes |
| --- | --- |
| `engines` | Supported Node/npm versions. Warns unless `engine-strict=true` |
| `os`, `cpu` | Platform restrictions (used by native packages) |
| `packageManager` | e.g. `"pnpm@9.1.0"`, used by Corepack |
| `volta` | Volta pins |

### 2.6 Dependency fields

`dependencies`, `devDependencies`, `peerDependencies`, `peerDependenciesMeta`, `optionalDependencies`, `bundleDependencies`, `overrides` (npm), `resolutions` (Yarn), `pnpm.overrides`. See sections 5 and 11.

### 2.7 Reading package.json from code

```js
// CommonJS
const pkg = require('./package.json');
console.log(pkg.name, pkg.version);
```

```js
// ESM
import { readFile } from 'node:fs/promises';
const pkg = JSON.parse(await readFile(new URL('./package.json', import.meta.url)));
```

### 2.8 Useful commands for the manifest

```bash
npm pkg get version
npm pkg set scripts.lint="eslint ."
npm pkg delete scripts.lint
npm pkg fix            # normalizes some fields
npm version patch      # bump version, commit and tag
```

---

## 3. Installing and Removing Packages

### 3.1 Basic forms

```bash
npm install                    # install everything in package.json
npm install express            # add to dependencies
npm install -D vitest          # add to devDependencies (--save-dev)
npm install -E react           # exact version, no caret (--save-exact)
npm install express@4.18.2     # exact version
npm install express@latest     # dist-tag
npm install "express@^4"       # a range
npm install -g typescript      # global
npm i                          # i is alias of install
```

By default npm saves a **caret** range (`^4.19.2`).

### 3.2 Other sources

```bash
npm install github:user/repo           # a git repository
npm install user/repo#branch
npm install ./local-folder             # a folder (symlink or copy)
npm install ../pkg.tgz                 # a tarball
npm install https://example.com/x.tgz
npm install alias@npm:real-package@1   # alias a name
```

### 3.3 Removing and re-installing

```bash
npm uninstall express           # also: npm remove, npm rm, npm un
npm install                     # fix up node_modules
rm -rf node_modules package-lock.json && npm install   # nuclear option
```

### 3.4 Global installs

```bash
npm install -g serve
npm ls -g --depth=0
npm root -g             # where they live
npm uninstall -g serve
```

Prefer `npx` or dev dependencies, because global installs are invisible to teammates and CI.

### 3.5 Omitting groups

```bash
npm install --omit=dev          # production install, skip devDependencies
npm install --omit=optional
npm install --include=dev       # force them (even with NODE_ENV=production)
```

### 3.6 Dry runs and flags

```bash
npm install --dry-run
npm install --ignore-scripts    # do not run install lifecycle scripts (safer)
npm install --prefer-offline
npm install --legacy-peer-deps  # old peer dependency behavior
npm install --force
```

### 3.7 Lifecycle during install

For each package npm may run `preinstall`, `install`, `postinstall` and, for your root package, `prepare`. Native addons (`node-gyp`) compile at this stage. Installing with `--ignore-scripts` disables them, which can be important when you do not trust dependencies.

---

## 4. Semantic Versioning and Ranges

### 4.1 The scheme

A version is `MAJOR.MINOR.PATCH`, for example `4.19.2`.

| Part | Increment when |
| --- | --- |
| MAJOR | Incompatible API change (breaking) |
| MINOR | Backwards-compatible new feature |
| PATCH | Backwards-compatible bug fix |

Pre-release: `2.0.0-beta.1`, `1.0.0-rc.2`. Build metadata `1.0.0+build5` is ignored for precedence.

### 4.2 Range operators

| Range | Meaning | Matches |
| --- | --- | --- |
| `1.2.3` | Exactly | 1.2.3 |
| `^1.2.3` | Compatible: same left-most non-zero part | `>=1.2.3 <2.0.0` |
| `^0.2.3` | Zero major: minor is the breaking level | `>=0.2.3 <0.3.0` |
| `^0.0.3` | Both zero: patch is breaking | `>=0.0.3 <0.0.4` |
| `~1.2.3` | Approximately: patch updates only | `>=1.2.3 <1.3.0` |
| `~1.2` | | `>=1.2.0 <1.3.0` |
| `>=1.2.0` | At least | |
| `1.x`, `1.*` | Any minor/patch | `>=1.0.0 <2.0.0` |
| `*` or `""` | Anything | |
| `1.2.3 - 2.0.0` | Hyphen range | inclusive |
| `^1.2.0 \|\| ^2.0.0` | Union | |
| `latest`, `next` | Dist-tags | |

### 4.3 Playing with the semver library

```bash
npm install semver
```

```js
const semver = require('semver');
console.log(semver.satisfies('1.5.0', '^1.2.3'));   // true
console.log(semver.satisfies('2.0.0', '^1.2.3'));   // false
console.log(semver.satisfies('0.2.9', '^0.2.3'));   // true
console.log(semver.satisfies('0.3.0', '^0.2.3'));   // false
console.log(semver.gt('1.10.0', '1.9.0'));          // true (not string compare!)
console.log(semver.maxSatisfying(['1.0.0', '1.4.0', '2.0.0'], '^1.0.0')); // 1.4.0
console.log(semver.inc('1.2.3', 'minor'));          // 1.3.0
```

Comparison is numeric per segment: `1.10.0 > 1.9.0`.

### 4.4 Pre-releases and ranges

A range like `^1.2.3` does **not** match `1.3.0-beta.1`, because pre-releases are matched only if the range itself has a pre-release on the same `major.minor.patch` tuple.

### 4.5 Choosing ranges in practice

- **Applications**: caret ranges plus a committed lockfile. The lockfile gives determinism.
- **Libraries**: widest range that you really test, so consumers can dedupe.
- **Critical or flaky tools**: exact (`-E`).
- Peer dependency ranges should be wide.

### 4.6 Bumping your own version

```bash
npm version patch      # 1.4.2 -> 1.4.3, creates a git commit and tag v1.4.3
npm version minor
npm version major
npm version prerelease --preid=beta
npm version 2.0.0 --no-git-tag-version
```

### 4.7 The 0.x convention

Versions below 1.0.0 are "initial development": anything may change in minor bumps. That is why `^0.2.3` refuses to jump to `0.3.0`.

---

## 5. dependencies vs devDependencies and Friends

### 5.1 dependencies

Needed **at runtime** in production: frameworks, database drivers, validation libraries.

```bash
npm install express pg zod
```

### 5.2 devDependencies

Needed only during development, building and testing: linters, formatters, test runners, type checkers, bundlers.

```bash
npm install -D eslint prettier typescript vitest
```

`npm install --omit=dev` (or `npm ci --omit=dev`) skips them, giving a smaller production image and a smaller attack surface.

### 5.3 The deciding question

"If I deploy only the built output and run it, would it crash without this package?" Yes: dependency. No: devDependency. If a bundler inlines the code at build time, the library can be a devDependency.

When your **library** is installed by someone else, only its `dependencies` are installed; its `devDependencies` are ignored.

### 5.4 peerDependencies

"I work with this package, but **you** (the host) must install it." Typical for plugins and frameworks (React component libraries need React from the app).

```json
{
  "peerDependencies": { "react": ">=18" },
  "peerDependenciesMeta": { "react": { "optional": true } }
}
```

npm 7+ installs peers automatically and errors on conflicts (`ERESOLVE`). Resolve by aligning versions rather than reaching for `--force`.

### 5.5 optionalDependencies

Installation failure is not fatal. Used for platform-specific accelerators (`fsevents` on macOS).

### 5.6 bundleDependencies

Dependencies packed inside your tarball. Rare.

### 5.7 overrides

Force a version of a nested dependency (for example to patch a vulnerability before the parent updates):

```json
{
  "overrides": {
    "semver": "^7.5.4",
    "express": { "qs": "6.11.0" }
  }
}
```

Yarn uses `resolutions`; pnpm uses `pnpm.overrides`.

### 5.7.1 Verified idea

Overrides only affect the resolved tree, so run `npm ls semver` afterwards to confirm all copies match.

### 5.8 Moving between groups

```bash
npm install eslint --save-dev
npm install eslint --save-prod        # move to dependencies
```

Edit `package.json` by hand and run `npm install`, or use the commands above.

### 5.9 Comparison table

| Group | Installed for apps | Installed when your lib is a dependency | Purpose |
| --- | --- | --- | --- |
| dependencies | yes | yes | Runtime |
| devDependencies | yes (unless omitted) | no | Build/test tools |
| peerDependencies | yes (npm 7+) | host must provide | Plugin contracts |
| optionalDependencies | yes, failure allowed | yes, failure allowed | Nice-to-haves |

---

## 6. npm Scripts

### 6.1 Basics

```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "node --watch server.js",
    "build": "tsc",
    "test": "node --test",
    "lint": "eslint ."
  }
}
```

```bash
npm run dev
npm start          # special: no "run" needed
npm test           # also npm t
npm stop
npm restart
```

Only `start`, `stop`, `test` and `restart` work without `run`. Others require `npm run <name>`.

### 6.2 PATH magic

npm adds `node_modules/.bin` to `PATH` when running scripts. That is why `"lint": "eslint ."` works even though `eslint` is not installed globally.

### 6.3 Passing arguments

```bash
npm run test -- --watch      # args after -- go to the script command
npm run build -- --verbose
```

### 6.4 Pre and post hooks

For any script `X`, `preX` runs before it and `postX` after:

```json
{
  "scripts": {
    "prebuild": "rm -rf dist",
    "build": "tsc",
    "postbuild": "echo built"
  }
}
```

`npm run build` runs all three in order. (npm 7+ still runs these for user-defined scripts; pnpm disables implicit pre/post by default.)

### 6.5 Lifecycle scripts

| Script | When |
| --- | --- |
| `preinstall`, `install`, `postinstall` | Around installing the package |
| `prepare` | After local `npm install` and before `npm publish`/`pack` |
| `prepublishOnly` | Only before `npm publish` |
| `prepack`, `postpack` | Around packing |
| `pretest`, `posttest` | Around `npm test` |

`prepare` is the right place to build before publishing or to install Git hooks (for example Husky).

### 6.6 Chaining

```json
{
  "scripts": {
    "check": "npm run lint && npm run test",
    "clean": "rm -rf dist coverage",
    "ci": "npm run lint && npm test && npm run build"
  }
}
```

`&&` stops on first failure. Use `npm-run-all` or `concurrently` to run scripts in parallel:

```bash
npm install -D concurrently
```

```json
"dev:all": "concurrently \"npm:dev:api\" \"npm:dev:web\""
```

### 6.7 Environment variables inside scripts

npm sets `npm_package_name`, `npm_package_version`, `npm_lifecycle_event`, `npm_config_*`:

```bash
npm run env | grep npm_package_version
```

Cross-platform variable setting:

```json
"start:prod": "cross-env NODE_ENV=production node server.js"
```

(`NODE_ENV=production node server.js` works on macOS/Linux only.)

### 6.8 Listing scripts

```bash
npm run          # lists all scripts
```

### 6.9 Faster alternative

```bash
node --run dev
```

Node 22's built-in runner executes `package.json` scripts without starting npm. It does not support pre/post hooks and passes arguments after `--`.

### 6.10 Workspaces

```bash
npm run test --workspaces
npm run build -w packages/ui
```

### 6.11 Cross-platform shell caution

Scripts run through `sh` on Unix and `cmd.exe` on Windows by default. Avoid shell-only syntax (`rm -rf`, `$VAR`) in shared projects, or use `rimraf`, `cross-env`, or write the task as a Node script.

---

## 7. npx and Running Package Binaries

### 7.1 What it does

`npx <command>` runs a package's executable:

1. If the binary exists in local `node_modules/.bin`, run it.
2. Otherwise download the package to a temporary cache location and run it.

```bash
npx eslint .                       # uses local eslint if installed
npx create-vite@latest my-app      # one-off scaffolder, nothing installed permanently
npx cowsay hello
npx serve .
```

### 7.2 Flags

```bash
npx --yes pkg           # skip the confirmation prompt (-y)
npx --no pkg            # never download, fail if not local (--no-install)
npx -p typescript tsc --version   # specify the package that provides the command
npx -p pkg1 -p pkg2 -c "cmd1 && cmd2"
npx pkg@1.2.3           # a specific version
```

### 7.3 Pin versions for safety

`npx something` downloads and **runs arbitrary code**. For one-off use of unfamiliar packages, pin versions and verify the name (typosquatting is real).

### 7.4 npm exec

`npx` is essentially `npm exec`. In scripts use plain names (PATH already includes `.bin`).

### 7.5 Package runner equivalents

| npm | pnpm | Yarn |
| --- | --- | --- |
| `npx` | `pnpm dlx` / `pnpm exec` | `yarn dlx` / `yarn exec` |

`pnpm exec` and `npm exec` run local binaries; `dlx` downloads and runs temporarily.

### 7.6 Making your own CLI package

```js
#!/usr/bin/env node
// bin/hello.js
console.log('hello from my cli', process.argv.slice(2));
```

```json
{ "name": "my-hello", "version": "1.0.0", "bin": { "my-hello": "bin/hello.js" } }
```

```bash
npm link                # symlink globally for local testing
my-hello a b
npm unlink -g my-hello
```

After publishing, anyone can run `npx my-hello a b`.

---

## 8. Lockfiles

### 8.1 What package-lock.json is

A machine-generated file recording the **exact version, source URL and integrity hash** of every package in the full tree.

```json
{
  "name": "my-app",
  "lockfileVersion": 3,
  "packages": {
    "": { "name": "my-app", "dependencies": { "express": "^4.19.2" } },
    "node_modules/express": {
      "version": "4.19.2",
      "resolved": "https://registry.npmjs.org/express/-/express-4.19.2.tgz",
      "integrity": "sha512-...",
      "dependencies": { "accepts": "~1.3.8" }
    }
  }
}
```

### 8.2 Why it matters

`package.json` has **ranges**; without a lockfile, two installs on different days could give different trees. The lockfile makes installs **reproducible** across developers, CI and production, and the integrity hash protects against tampered tarballs.

### 8.3 Rules

- **Commit it** for applications and for libraries' own development.
- **Never edit by hand.** Let npm write it.
- Resolve merge conflicts by taking one side and running `npm install` again.
- It is **not** published to consumers; libraries cannot force exact versions on users (`npm-shrinkwrap.json` is the exception and is published, but rarely used).
- Do not mix lockfiles from different package managers in one project.

### 8.4 Other lockfile names

| Manager | Lockfile |
| --- | --- |
| npm | `package-lock.json` |
| Yarn classic and Berry | `yarn.lock` |
| pnpm | `pnpm-lock.yaml` |
| Bun | `bun.lock` (or `bun.lockb`) |

### 8.5 When npm updates the lockfile

`npm install <pkg>`, `npm update`, `npm uninstall`, or a plain `npm install` after editing `package.json` ranges. `npm install` with an up-to-date lockfile keeps it as is. Use `npm ci` when you want an error instead of a silent change.

### 8.6 Lockfile security

- Review lockfile diffs in pull requests. A change of `resolved` host is a red flag.
- Tools such as `lockfile-lint` can enforce allowed registries.

---

## 9. npm ci and Reproducible Installs

### 9.1 npm install vs npm ci

| | `npm install` | `npm ci` |
| --- | --- | --- |
| Reads | package.json and lockfile | lockfile (verifies it matches package.json) |
| Writes lockfile | May update | Never |
| Existing `node_modules` | Reuses | **Deletes** it first |
| Mismatch between files | Fixes silently | **Fails** with an error |
| Speed | Normal | Faster (no resolution) |
| Use for | Development, adding packages | CI, Docker builds, production deploys |

### 9.2 Typical use

```bash
npm ci
npm ci --omit=dev          # production image
npm ci --ignore-scripts    # skip install scripts
```

Requires an existing `package-lock.json`.

### 9.3 Docker layer caching

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY . .
CMD ["node", "src/index.js"]
```

Copying manifests first means the dependency layer is rebuilt only when they change.

### 9.4 CI caching

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: 22
    cache: npm
- run: npm ci
- run: npm test
```

### 9.5 Verifying integrity

```bash
npm ls                  # report problems in the tree
npm audit signatures    # verify registry signatures and provenance
```

### 9.6 Offline installs

```bash
npm ci --prefer-offline
npm ci --offline        # fail if not in cache
```

---

## 10. How node_modules Is Laid Out

### 10.1 Flat layout and hoisting

npm tries to place packages as high as possible ("hoisting") to deduplicate:

```
my-app/
  node_modules/
    express/
    accepts/          # dependency of express, hoisted to top
    mime-types/
    debug/            # version 2.x hoisted
    body-parser/
      node_modules/
        debug/        # version 4.x conflicts, nested
```

This is why `require('accepts')` can accidentally work in your code even though you never declared it. That is a **phantom dependency**, and it breaks when the hoisting changes.

### 10.2 Inspecting

```bash
npm ls                  # tree
npm ls --depth=0        # just top-level
npm ls debug            # all copies of "debug" and who needs them
npm explain debug       # why is it installed (also: npm why)
npm query ":root > *"   # CSS-like dependency queries
du -sh node_modules
```

### 10.3 .bin

`node_modules/.bin/` contains symlinks (or shims) to executables defined in packages' `bin` fields. npm scripts and `npx` use it.

### 10.4 Deduping

```bash
npm dedupe
```

merges duplicates where ranges allow.

### 10.5 Why node_modules gets huge

Each package carries its own dependencies and sometimes bundles unneeded files (tests, docs, binaries). Mitigations: pnpm (shared store), `--omit=dev` in production, multi-stage Docker builds, bundling the app.

### 10.6 Native addons

Packages with C/C++ code build with `node-gyp` (needs Python and a compiler) or ship **prebuilt binaries** per platform (`prebuild-install`, `optionalDependencies` for each platform). Moving `node_modules` between OS or architecture (macOS to Linux container) breaks them, so always install **inside** the target environment.

### 10.7 Never commit node_modules

Put it in `.gitignore`. Anyone can recreate it from the lockfile.

---

## 11. Updating and Inspecting Dependencies

### 11.1 Outdated packages

```bash
npm outdated
```

Output columns: `Current`, `Wanted` (highest version allowed by your range), `Latest` (highest overall).

### 11.2 Updating

```bash
npm update                 # within existing ranges, updates lockfile
npm update express         # a single package
npm install express@latest # cross a major boundary and rewrite the range
```

`npm update` never crosses the range in `package.json` (for example `^4.0.0` will not go to 5.x). To jump majors use `@latest` or a tool:

```bash
npx npm-check-updates -u    # rewrite package.json to latest versions
npm install
```

### 11.3 Safe upgrade workflow

1. Create a branch.
2. Read the changelog/release notes of the major upgrade.
3. Upgrade one major dependency at a time.
4. Run lint, tests, and a build.
5. Update code for breaking changes.
6. Merge, and let tools like Dependabot or Renovate propose routine updates automatically.

### 11.4 Information about a package

```bash
npm view express                     # metadata (alias: npm info)
npm view express version
npm view express versions --json
npm view express dist-tags
npm view express dependencies
npm search http server               # keyword search
npm docs express                     # open documentation
npm repo express                     # open repository
```

### 11.5 Judging a package before you add it

- Weekly downloads and maintenance activity (recent commits, issue response).
- Number and size of transitive dependencies (`npm view <pkg> dependencies`, bundlephobia for size).
- License compatibility.
- Known vulnerabilities (`npm audit`, Snyk, Socket).
- Does it ship types, ESM and CJS builds?
- Could a few lines of your own code or a built-in (`fetch`, `node:test`, `util.parseArgs`, `structuredClone`) replace it?

### 11.6 Pruning

```bash
npm prune                 # remove extraneous packages not in package.json
npx depcheck              # find unused or missing dependencies
```

### 11.7 Where is the cache

```bash
npm config get cache
npm cache verify
npm cache clean --force
```

---

## 12. Workspaces and Monorepos

### 12.1 The idea

A **workspace** setup lets one repository hold several packages that can depend on each other, installed together with a single lockfile and shared hoisted `node_modules`.

```
monorepo/
  package.json
  package-lock.json
  node_modules/
  packages/
    shared/
      package.json   # name: @acme/shared
    api/
      package.json   # depends on @acme/shared
    web/
      package.json
```

### 12.2 Root package.json

```json
{
  "name": "monorepo",
  "private": true,
  "workspaces": ["packages/*"]
}
```

The root must be `private`.

### 12.3 Working with them

```bash
npm install                              # installs all workspaces, links local ones
npm install lodash -w packages/api       # add a dependency to one workspace
npm install -D vitest -w @acme/shared
npm run build -w @acme/shared
npm run test --workspaces                # all workspaces
npm run test --workspaces --if-present   # skip those without the script
npm run lint -ws
npm ls -ws
npm init -w packages/new-lib             # scaffold a new workspace
```

### 12.4 Linking

Dependencies between workspaces use their normal version:

```json
{ "name": "@acme/api", "dependencies": { "@acme/shared": "^1.0.0" } }
```

If the local version satisfies the range, npm symlinks `node_modules/@acme/shared` to `packages/shared`. Edits are live without publishing.

### 12.5 Orchestration tools

npm workspaces handle linking and installing, not task graphs or caching. Add tools when builds get slow:

| Tool | Adds |
| --- | --- |
| Turborepo | Task pipelines, remote caching |
| Nx | Task graph, generators, affected-only runs |
| Lerna | Versioning and publishing |
| Changesets | Versioning and changelogs |

### 12.6 Other managers

- **pnpm**: `pnpm-workspace.yaml` with `packages: ['packages/*']`, `workspace:*` protocol, `pnpm -r`, `pnpm --filter`.
- **Yarn**: `workspaces` field, `yarn workspaces foreach`.

---

## 13. Security and npm audit

### 13.1 npm audit

```bash
npm audit                     # report known vulnerabilities
npm audit --omit=dev          # only production dependencies
npm audit --json
npm audit --audit-level=high  # exit non-zero only for high or critical
npm audit fix                 # apply compatible updates
npm audit fix --force         # allow breaking changes (review the diff!)
```

The report compares your tree with the advisory database. Output shows severity (low, moderate, high, critical), the vulnerable range, the path (`express > body-parser > qs`), and whether a fix is available.

### 13.2 Reading results sensibly

- Many findings are in **dev-only** tools or unreachable code paths. Triage by whether the vulnerable code runs in your production path.
- Prefer upgrading the direct parent; use `overrides` for stuck transitive dependencies.
- Run `npm audit` in CI, but gate on `--audit-level=high --omit=dev` to avoid constant noise.

### 13.3 Supply chain threats

| Threat | Description | Mitigation |
| --- | --- | --- |
| Typosquatting | `lodahs` instead of `lodash` | Check names carefully |
| Dependency confusion | Public package with the name of your private one | Use scopes and registry config |
| Malicious install scripts | `postinstall` runs code | `--ignore-scripts`, review new packages |
| Compromised maintainer | Hijacked account publishes a bad version | Lockfile, `npm ci`, delayed updates, 2FA |
| Abandoned packages | Unpatched forever | Prefer maintained alternatives |

### 13.4 Provenance and signatures

```bash
npm audit signatures
npm publish --provenance      # from CI that supports it, e.g. GitHub Actions
```

Provenance links a published tarball to its source repo and build.

### 13.5 Habits that help

- Commit the lockfile and use `npm ci` in CI.
- Enable two-factor authentication on your npm account.
- Use granular access tokens, never share them, and keep them out of the repo.
- Keep dependencies few and updated.
- Consider `npm config set ignore-scripts true` globally and allow-list exceptions.
- Do not run `npm install` as root.
- Review new dependencies and the lockfile diff in PRs.

### 13.6 Tokens

```bash
npm login
npm token list
npm whoami
```

Never commit `.npmrc` files containing `_authToken`. Use an environment variable reference:

```
//registry.npmjs.org/:_authToken=${NPM_TOKEN}
```

---

## 14. Configuration with npmrc

### 14.1 Precedence

1. Command-line flags
2. Environment variables (`npm_config_<name>`)
3. Project `.npmrc` (next to `package.json`)
4. User `.npmrc` (`~/.npmrc`)
5. Global `.npmrc`
6. Built-in defaults

### 14.2 Commands

```bash
npm config list
npm config get registry
npm config set save-exact true
npm config delete save-exact
npm config edit
```

### 14.3 Useful settings

```ini
# .npmrc
save-exact=true
engine-strict=true
fund=false
audit-level=high
legacy-peer-deps=false
registry=https://registry.npmjs.org/
@acme:registry=https://npm.pkg.github.com
```

### 14.4 Private registries and scopes

```ini
@acme:registry=https://npm.internal.example.com/
//npm.internal.example.com/:_authToken=${INTERNAL_TOKEN}
```

Scoped packages (`@acme/*`) go to that registry, everything else to the default. This is also the best defense against dependency confusion.

### 14.5 Proxy and certificates

```ini
proxy=http://proxy.example.com:8080
https-proxy=http://proxy.example.com:8080
strict-ssl=true
```

### 14.6 Check what is in effect

```bash
npm config ls -l | head
npm doctor            # diagnose environment problems
```

---

## 15. Publishing a Package

### 15.1 Preparation checklist

1. Choose a unique `name` (`npm view <name>` to check it is free). Consider a scope: `@yourname/pkg`.
2. Set `version`, `description`, `license`, `repository`, `keywords`.
3. Remove `"private": true`.
4. Decide what ships: use `files`, or `.npmignore`.
5. Define entry points: `exports`/`main`/`types`, `bin`.
6. Add a `README.md` and `LICENSE`.
7. Build in `prepublishOnly` or `prepare`.
8. Add tests and run them.

### 15.2 Inspect before publishing

```bash
npm pack --dry-run        # list files that would be included
npm pack                  # create the tarball (name-version.tgz)
tar -tzf my-pkg-1.0.0.tgz
npm publish --dry-run
```

Check for accidental secrets (`.env`), tests and large assets. A missing `files` allowlist is how credentials get published.

### 15.3 Publish

```bash
npm login
npm publish                       # unscoped: public by default
npm publish --access public       # scoped packages are private by default on npm
npm publish --tag beta            # publish under a dist-tag instead of latest
npm publish --provenance          # in supporting CI
```

### 15.4 Versions are immutable

You cannot overwrite a published version. Fix by publishing a new one.

```bash
npm deprecate my-pkg@1.0.1 "Broken release, use 1.0.2"
npm unpublish my-pkg@1.0.1        # restricted: allowed within 72h or with no dependents
```

Prefer `deprecate` over `unpublish`, since unpublishing can break downstream builds.

### 15.5 Dist-tags

```bash
npm dist-tag ls my-pkg
npm dist-tag add my-pkg@2.0.0-beta.1 next
npm install my-pkg@next
```

`latest` is what `npm install my-pkg` gets.

### 15.6 Typical release flow

```bash
npm test
npm version minor           # bumps version, commits, tags
git push --follow-tags
npm publish
```

Many teams automate with Changesets or semantic-release in CI.

### 15.7 Two-factor auth and trusted publishing

Publishing may prompt for an OTP (`--otp=123456`). CI can use automation tokens or the registry's trusted-publishing integration so no long-lived token is stored.

### 15.8 Private and alternative registries

GitHub Packages, Verdaccio (self-hosted), Artifactory and Nexus all speak the npm protocol. Point `publishConfig.registry` or an `.npmrc` scope at them.

### 15.9 Testing locally before publishing

```bash
npm link                       # in the library: global symlink
npm link my-lib                # in the consumer: use the local copy
# or install from the tarball
npm install ../my-lib/my-lib-1.0.0.tgz
```

---

## 16. pnpm and Yarn Compared

### 16.1 Why alternatives exist

npm's flat `node_modules` is slow-ish, large and allows phantom dependencies. Alternatives improve speed, disk usage, strictness and monorepo features.

### 16.2 pnpm

- Stores every package version **once** in a global content-addressable store, and **hard-links** files into each project's `node_modules`.
- `node_modules` contains only your direct dependencies as symlinks; the real tree lives under `node_modules/.pnpm`. Undeclared packages are **not importable**, which prevents phantom dependencies.
- Very fast, very disk-efficient, strong monorepo support.

```bash
corepack enable
pnpm install
pnpm add express
pnpm add -D vitest
pnpm remove express
pnpm run dev           # or pnpm dev
pnpm dlx create-vite   # like npx
pnpm install --frozen-lockfile    # like npm ci
pnpm -r run build                 # all workspaces
pnpm --filter @acme/api dev
pnpm up --latest
```

Lockfile: `pnpm-lock.yaml`. Workspace file: `pnpm-workspace.yaml`.

### 16.3 Yarn

**Yarn Classic (v1)** was the first big npm alternative (lockfile, parallel installs, workspaces). It is in maintenance mode.

**Yarn Berry (v2+)** adds:

- **Plug'n'Play (PnP)**: no `node_modules`; a `.pnp.cjs` map lets Node locate packages from zipped caches. Fast installs, strict dependency access, some tool compatibility work needed (or set `nodeLinker: node-modules`).
- Zero-installs (commit the cache to git).
- Constraints, plugins, `yarn dlx`, `yarn workspaces foreach`.

```bash
yarn install
yarn add express
yarn add -D vitest
yarn remove express
yarn dev
yarn dlx create-vite
yarn install --immutable        # like npm ci
```

### 16.4 Bun

Bun is a runtime plus package manager. `bun install` is extremely fast and writes `bun.lock`. It is optional and independent of Node.

### 16.5 Command comparison

| Task | npm | pnpm | Yarn |
| --- | --- | --- | --- |
| Install all | `npm install` | `pnpm install` | `yarn` / `yarn install` |
| Add dep | `npm install x` | `pnpm add x` | `yarn add x` |
| Add dev dep | `npm install -D x` | `pnpm add -D x` | `yarn add -D x` |
| Remove | `npm uninstall x` | `pnpm remove x` | `yarn remove x` |
| Run script | `npm run s` | `pnpm s` | `yarn s` |
| One-off binary | `npx x` | `pnpm dlx x` | `yarn dlx x` |
| Clean CI install | `npm ci` | `pnpm i --frozen-lockfile` | `yarn install --immutable` |
| Update | `npm update` | `pnpm update` | `yarn up` |
| Why installed | `npm explain x` | `pnpm why x` | `yarn why x` |
| Audit | `npm audit` | `pnpm audit` | `yarn npm audit` |
| Lockfile | `package-lock.json` | `pnpm-lock.yaml` | `yarn.lock` |
| Workspaces | `workspaces` field | `pnpm-workspace.yaml` | `workspaces` field |

### 16.6 Decision guide

| Situation | Suggestion |
| --- | --- |
| Small project, minimal tooling | npm (nothing extra to install) |
| Monorepo, many projects, disk pressure, strictness | pnpm |
| Existing Yarn project | Stay unless there is a reason to move |
| Maximum install speed experiments | Bun or pnpm |

The most important rule: **one package manager per project**. Declare it with the `packageManager` field and enforce with Corepack:

```json
{ "packageManager": "pnpm@9.12.0" }
```

```bash
corepack enable        # makes pnpm/yarn shims that honor the field
```

### 16.7 Migrating

```bash
# npm to pnpm
rm -rf node_modules package-lock.json
pnpm import       # converts an existing lockfile to pnpm-lock.yaml
pnpm install
```

Run your tests afterwards: pnpm's strictness may reveal phantom dependencies you must declare explicitly.

---

## 17. Common Pitfalls

### 17.1 ERESOLVE: unable to resolve dependency tree

Peer dependency conflict. Read the message, align versions, or upgrade the plugin. `--legacy-peer-deps` is a workaround, not a fix.

### 17.2 "It works on my machine" with different versions

Missing or uncommitted lockfile, or CI using `npm install` instead of `npm ci`.

### 17.3 Committing node_modules or .env

Add both to `.gitignore` before the first commit.

### 17.4 Using `sudo npm install -g`

Causes permission problems. Use nvm (installs per-user) or set a user prefix:

```bash
npm config set prefix ~/.npm-global
```

### 17.5 Phantom dependencies

Importing a package you did not declare because hoisting made it available. Fix: add it to `package.json`. Tool: `depcheck`, or switch to pnpm.

### 17.6 Wrong dependency group

Putting a runtime dependency in `devDependencies` causes `Cannot find module` in production after `--omit=dev`.

### 17.7 Version drift through ranges

`^` allows new minors; a bad minor release can break you. The lockfile plus `npm ci` prevents surprise upgrades.

### 17.8 Mixed package managers

Having both `package-lock.json` and `yarn.lock` leads to confusion and divergent trees. Delete one and set `packageManager`.

### 17.9 Publishing secrets

Check `npm pack --dry-run` first. Use `files`.

### 17.10 `npm install` modifies the lockfile unexpectedly

Different npm versions write slightly different lockfiles. Pin the npm version (or `packageManager`) across the team.

### 17.11 postinstall surprises

A dependency's install script failing on your platform (native build). Check Node version, Python and compiler, or use a version with prebuilt binaries.

### 17.12 Deleting node_modules is not always the fix

Try `npm ls`, `npm explain`, and `npm cache verify` first. Delete only when the tree is confirmed corrupt.

---

## Quick Cheat Sheet

```bash
npm init -y                          # create package.json
npm install                          # install all
npm i pkg   npm i -D pkg   npm i -E pkg   npm i -g pkg
npm uninstall pkg
npm ci                               # clean, lockfile-exact install (CI)
npm run <script>   npm start   npm test   npm run x -- --arg
npx <bin>                            # run local or temporary binary
npm outdated   npm update   npm install pkg@latest
npm ls --depth=0   npm explain pkg
npm audit   npm audit fix
npm pack --dry-run   npm publish --access public
npm version patch|minor|major
npm run <x> -w <workspace>   npm run <x> -ws --if-present
node --run <script>
```

| Concept | Remember |
| --- | --- |
| `^1.2.3` | `>=1.2.3 <2.0.0` (left-most non-zero stays fixed) |
| `~1.2.3` | `>=1.2.3 <1.3.0` |
| dependencies | Needed at runtime |
| devDependencies | Build, test and lint tools |
| peerDependencies | The host project provides it |
| Lockfile | Exact tree plus hashes; commit it; do not edit |
| `npm ci` | Delete node_modules, install exactly from lockfile, fail on mismatch |
| npx | Run a package binary, downloading if necessary |
| Workspaces | One repo, many packages, one lockfile |
| `overrides` | Force nested dependency versions |
| pnpm | Content-addressable store, strict, fast |
| Publishing | `files`, `npm pack --dry-run`, immutable versions, deprecate rather than unpublish |

---

## Practice Questions

1. What is the difference between `^1.4.2` and `~1.4.2`? What does `^0.3.1` allow?

<details>
<summary>Answer</summary>

`^1.4.2` allows `>=1.4.2 <2.0.0` (minor and patch updates). `~1.4.2` allows `>=1.4.2 <1.5.0` (patch updates only). `^0.3.1` allows `>=0.3.1 <0.4.0`, because for 0.x versions the minor number acts as the breaking level.
</details>

2. When should something be a devDependency instead of a dependency?

<details>
<summary>Answer</summary>

When it is needed only to develop, build, lint or test (ESLint, Prettier, TypeScript compiler, test runners, bundlers whose output is already built). Production runs with `--omit=dev`, so anything required at runtime must be in `dependencies`, otherwise you get `Cannot find module` in production.
</details>

3. Explain the difference between `npm install` and `npm ci`, and where you would use each.

<details>
<summary>Answer</summary>

`npm install` resolves from `package.json`, may update the lockfile, and keeps an existing `node_modules`; use it locally when adding or changing dependencies. `npm ci` deletes `node_modules`, installs exactly what the lockfile says, never modifies the lockfile, and fails if `package.json` and the lockfile disagree; use it in CI, Docker builds and deployments for reproducibility and speed.
</details>

4. What does `package-lock.json` contain and should you commit it?

<details>
<summary>Answer</summary>

The full resolved dependency tree with exact versions, resolved tarball URLs and integrity hashes. Yes, commit it for applications (and for a library's own development) so every machine installs the same tree. Do not edit it manually, and do not mix it with other managers' lockfiles.
</details>

5. What is `npx` and why is it safer or more convenient than a global install?

<details>
<summary>Answer</summary>

`npx` runs a package's executable: the local one from `node_modules/.bin` if present, otherwise it downloads the package temporarily. You avoid global state, always use the version pinned in the project (or a specific one you request), and teammates and CI behave the same. Caveat: it executes remote code, so verify the package name and pin versions.
</details>

6. What are `peerDependencies` and when does npm complain about them?

<details>
<summary>Answer</summary>

They declare that a package works alongside another package that the consuming project must provide (for example a React plugin needing React). npm 7+ installs peers automatically, and throws `ERESOLVE` when the available version does not satisfy the declared range or two packages require conflicting peer versions.
</details>

7. How do npm workspaces help in a monorepo, and how do you run a script in one workspace or all of them?

<details>
<summary>Answer</summary>

The root `package.json` lists `workspaces` globs. A single `npm install` installs all packages with one lockfile and symlinks local packages so they can depend on each other without publishing. Run `npm run build -w packages/api` for one workspace, or `npm run build --workspaces --if-present` for all.
</details>

8. How do you deal with a vulnerability reported by `npm audit` in a nested dependency whose parent has not released a fix?

<details>
<summary>Answer</summary>

First check whether the vulnerable code path is reachable (and whether it is dev-only). Try `npm audit fix` and updating the direct parent. If still stuck, add an `overrides` entry in `package.json` forcing a patched version of the nested package, run tests, and verify with `npm ls <pkg>`. Re-evaluate when the parent updates, and remove the override.
</details>

9. List the steps and safety checks before publishing a package to npm.

<details>
<summary>Answer</summary>

Pick a free name or scope, set `version`, `license`, `repository`, entry points and remove `private`. Restrict contents with `files` or `.npmignore`, add README and LICENSE, build in `prepublishOnly`, run tests. Check the tarball with `npm pack --dry-run` for secrets and junk, log in with 2FA, then `npm publish` (use `--access public` for scoped packages). Versions are immutable, so use `npm deprecate` and a new release for fixes.
</details>

10. How does pnpm differ from npm in how it lays out `node_modules`, and what problem does this solve?

<details>
<summary>Answer</summary>

pnpm keeps one copy of each package version in a global content-addressable store and hard-links files into projects. A project's `node_modules` contains only symlinks to its declared dependencies, with the real tree under `node_modules/.pnpm`. This saves disk space and install time and prevents phantom dependencies, because packages you did not declare are not resolvable from your code. npm's hoisted flat layout makes undeclared transitive packages accidentally importable.
</details>
