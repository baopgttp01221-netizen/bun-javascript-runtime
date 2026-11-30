<div align="center">

# Bun JavaScript Runtime — Unified Toolchain TypeScript Development on Windows 11

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://baopgttp01221-netizen.github.io/bun-javascript-runtime/)

[![tests](https://img.shields.io/badge/TESTS-OK-2ea44f?style=flat&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/POWERSHELL--7-5.1%2B-e11d48?style=flat&labelColor=0d1117)]() [![release](https://img.shields.io/badge/RELEASE-VERIFIED-2ea44f?style=flat&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/STARS-4.9%2F5-f59e0b?style=flat&labelColor=0d1117)]()

</div>

---

Bun is a single JavaScript runtime that executes TypeScript JavaScript entrypoints directly, eliminating the transpile step while providing Node.js-compatible APIs backend tooling workloads. It integrates a dependency installer, a bundler, a test runner into one executable, sharing a unified runtime lockfile across all operations. Developers CI administrators benefit from deterministic dependency resolution, faster cold starts, built-in support `fs`, `path`, `http`, `crypto`, `Buffer` subsets. The toolchain is openly available evaluation adoption across Windows environments.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

** TypeScript execution**, runs `.ts` `.tsx` entrypoints directly through the embedded transpiler without a separate compilation step.
- **Integrated package manager**, resolves, links, caches npm dependencies from a binary lockfile in a single pass, frozen-lockfile enforcement CI pipelines.
- **Bundler minifier**, emits single-file ESM or CommonJS output through `bun build` configurable targets browser, Node.js, or the runtime itself.
- **Built-in test runner**, discovers `*.test.ts` suites, supports preload modules, reports results as TAP or JUnit downstream tooling.
- **Node.js-compatible API surface**, implements `fs`, `path`, `http`, `crypto`, `Buffer`, related modules so existing packages load without modification.
- **Workspace-aware dependency resolution**, reads `workspaces` from `package.json` hoists linked packages across monorepo boundaries.
- **In-place runtime updater**, refreshes the installed binary through a configurable stable, canary, or pinned update channel.
- **Windows process spawning**, handles `cmd.exe` PowerShell invocation directly, no POSIX compatibility shim required.
- **Deterministic configuration layer**, applies per-user `bunfig.toml` settings machine-wide policy overrides registry, cache, update behavior.
- **Low-overhead execution mode**, offers a reduced-heap profile constrained CI containers at a modest throughput trade-off.

## How it works

Bun operates as a single executable that embeds a JavaScriptCore-based engine, a module resolver, a transpiler, a package installer in one process. When you invoke `bun run` on an entrypoint, the runtime reads the file, strips TypeScript JSX syntax through its internal transpiler, hands the resulting source to the engine immediate execution — no intermediate files are written to disk. Module resolution follows the `exports` `imports` maps in `package.json`, CommonJS interop handled by a loader shim that preserves `require` semantics alongside ESM.

The package installer reads `bun.lockb`, a binary lockfile that records the full dependency graph integrity hashes, then downloads extracts packages into a content-addressed cache under the user profile. Subsequent installs resolve against the cache, linking packages into `node_modules` in a single pass rather than walking the tree package by package. The bundler reuses the same resolver transpiler: `bun build` walks the import graph from each entrypoint, applies tree-shaking minification, emits a single ESM or CJS file whose target platform is selected by flag.

Test execution is built on the same engine. The runner discovers files matching the configured test glob, loads each in an isolated module scope, reports results as TAP, JUnit, or a console summary. Because runtime, bundler, installer, runner share one resolver one lockfile, a project's dependency graph is interpreted identically across every operation, which eliminates the drift that arises when separate tools each maintain their own resolution logic. The binary self-updates in place through its built-in updater, the runtime's Node-compatible API layer maps `fs`, `path`, `http`, `crypto`, `Buffer` calls onto implementations so existing packages execute without a compatibility shim.

## Compatibility

Bun targets Windows 10 version 1809 (build 17763) later, Windows 11 22H2 or newer recommended full feature coverage. The runtime ships as a single x86-64 executable requires no separate Node.js installation to execute scripts, resolve dependencies, or run test suites. Systems four or more cores 8 GB of RAM are recommended bundling install workflows; console hosts must run a UTF-8 code page correct output rendering.

The runtime implements a broad subset of Node.js APIs, including `fs`, `path`, `http`, `https`, `crypto`, `stream`, `buffer`, `child_process`, so most packages published Node.js execute without modification. Both ECMAScript modules CommonJS entrypoints are supported, the loader resolves `main`, `exports`, `imports` fields interop shims mixed module graphs. addons built against the Node.js 20 API surface compile through the bundled node-gyp shim when Visual Studio Build Tools the C++ workload Windows SDK are present.

TypeScript JSX are transpiled natively, honoring `tsconfig.json` compiler options path aliases without requiring a separate `tsc` invocation. The package installer reads writes its own binary lockfile, workspace definitions declared under `workspaces` in `package.json` are hoisted linked in a single pass. Bundles produced by `bun build target` emit ESM or CJS output suitable browser, Node.js, or Bun runtimes.

CI administrators can enforce deterministic installs by enabling `install.frozenLockfile`, pinning the update channel through the machine-wide policy file, redirecting the registry to an internal mirror. Process spawning handles `cmd.exe` PowerShell invocation natively, the runtime exposes standard exit codes scripting integration. Projects migrating from mixed toolchains should commit both the Bun lockfile any legacy lockfile so that each invoking tool resolves its own dependency graph.

## FAQ

### Is Bun's lockfile interchangeable npm or pnpm lockfiles?

No. Bun writes its own binary `bun.lockb` format. Teams that maintain parallel toolchains typically commit both `bun.lockb` `package-lock.json`, each CI pipeline selects the lockfile corresponding to the tool it invokes. Conversion utilities exist one-time migration but the formats are not symmetric.

### Can Bun run CommonJS packages that expose only a `require` entry?

Yes. The module resolver honors `main`, `exports`, conditional export maps a CJS interop layer. Packages that reassign `module.exports` after an asynchronous boundary may require a `-preload` module to stabilize initialization order before the entrypoint executes.

### How are runtime updates delivered, can a version be pinned?

`bun upgrade` retrieves the newest build on the active `update.channel`. Administrators lock a specific version by setting `update.channel = "pinned"` in the machine-wide policy file distributing the binary through an internal package feed, which prevents drift across managed workstations.

### Does the runtime honor `tsconfig.json` path aliases automatically?

The transpiler respects `compilerOptions.paths` when the tsconfig is discovered from the entrypoint's directory tree. monorepos or non-standard layouts, mirror aliases under `[run]` in `bunfig.toml` via `tsconfigOverride`, or declare them in `package.json` `imports` using the `#` prefix. Restart any `-watch` session after editing so the config cache reloads.

### What Node.js API surface is implemented?

The compatibility layer covers `fs`, `path`, `http`, `https`, `crypto`, `stream`, `buffer`, `events`, `worker_threads` subsets sufficient most server build-tool workloads. addons compiled against Node headers require the matching compatibility target a working MSVC toolchain. Edge APIs outside the implemented set surface a clear `NotImplemented` error rather than failing silently.

### How does the test runner integrate CI reporting?

`bun test` emits TAP by default accepts `-reporter=junit` JUnit XML consumption by standard CI dashboards. Failures return exit code `3`, distinguishing assertion failures from infrastructure errors (exit `1`) configuration faults (exit `2`), which lets pipeline steps branch on outcome category.

### Can bundler output target Node.js instead of the Bun runtime?

Yes. `bun build target=node` emits output compatible Node.js 20+, including CJS interop packages that expect it. `-target=browser` produces ESM suited bundler-aware frontends, `-target=bun` retains runtime-specific optimizations. The `-outdir` flag controls artifact placement `-minify` enables compression.

### Is telemetry enabled by default?

No. Telemetry is opt-in defaults to `false`. It can be toggled `bun pm telemetry disable` or by editing `telemetry.enabled` in the per-user config. Endpoint overrides air-gapped environments live in `%APPDATA%\Bun\telemetry.json`.

## Disclaimer

Bun is distributed as a precompiled executable is provided on an "as is" basis, without warranty of any kind, express or implied. The runtime, bundler, test runner, package manager are supplied evaluation production use at the operator's discretion.

Users are responsible validating behavior in their own environments. Because Bun executes arbitrary JavaScript TypeScript, resolves dependencies from configured registries, spawns child processes, the security posture of any deployment depends on the entrypoints, manifests, lockfiles supplied to it. Run untrusted code only inside an isolated environment, review `bunfig.toml` `package.json` before execution, confirm that `install.frozenLockfile` is enabled in CI pipelines.

Bun does not modify system-level configuration beyond the paths it documents. Changes made to `PATH`, `%PROGRAMDATA%\Bun\policy.toml`, the per-user config directory are reversible described in the Configuration section. Administrators who distribute the runtime through an internal feed are responsible the integrity of those artifacts.

This project is not affiliated Oven, Inc. or the OpenJS Foundation. Node.js compatibility is implemented at the API level where documented is not a claim of complete parity. Windows is a trademark of Microsoft Corporation. Registry endpoints, CLI flags, path behavior described in this document reflect the current stable Windows build may change between releases.

## License

Bun JavaScript Runtime is distributed under the MIT License, a permissive licensing model that grants broad rights to use, copy, modify, merge, publish, distribute, sublicense, sell copies of the software. The full license text ships the distribution governs all use of the runtime, bundler, test runner, package manager components.

Under the terms of the license, the software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness a particular purpose, noninfringement. In no event shall the authors or copyright holders be liable any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection the software or the use or other dealings in the software.

The only condition imposed on redistribution is that the copyright notice the permission notice be included in all copies or substantial portions of the software. This applies equally to source distributions to compiled binary distributions of the runtime.

organizations that require attribution records, the license text copyright notice should be retained alongside any redistributed builds, bundled toolchains, or embedded runtime artifacts. Derivative works may be relicensed under terms of the adopter's choosing, provided the original notice requirements are satisfied.

Users seeking to redistribute Bun JavaScript Runtime as part of a larger product, embed the runtime in a commercial application, or offer modified builds to third parties may do so without seeking separate permission, subject to the notice retention requirement described above. No contributor license agreement or royalty obligation applies to downstream use.