<p align="center">
  <img src="https://raw.githubusercontent.com/gothicframework/.github/main/profile/assets/gothic-hero.webp" alt="Gothic Framework" width="100%">
</p>

<h1 align="center">🦇 Gothic Framework</h1>

<p align="center">
  <strong>Full-stack Go for the modern web.</strong><br>
  Go · templ · TailwindCSS · htmx · WebAssembly
</p>

<p align="center">
  <a href="https://gothicframework.com"><img src="https://img.shields.io/badge/Docs-gothicframework.com-7c3aed?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Docs"></a>
  <a href="https://github.com/gothicframework/cli/releases"><img src="https://img.shields.io/github/v/release/gothicframework/cli?style=for-the-badge&label=cli&color=7c3aed" alt="CLI release"></a>
  <a href="https://github.com/gothicframework/core/releases"><img src="https://img.shields.io/github/v/release/gothicframework/core?style=for-the-badge&label=core&color=7c3aed" alt="core release"></a>
  <img src="https://img.shields.io/badge/license-MIT-7c3aed?style=for-the-badge" alt="MIT">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/templ-7c3aed?style=for-the-badge" alt="templ">
  <img src="https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="TailwindCSS">
  <img src="https://img.shields.io/badge/htmx-3b82f6?style=for-the-badge&logo=htmx&logoColor=white" alt="htmx">
  <img src="https://img.shields.io/badge/WebAssembly-654FF0?style=for-the-badge&logo=webassembly&logoColor=white" alt="WebAssembly">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/GCP-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="GCP">
  <img src="https://img.shields.io/badge/OpenTofu-FFDA18?style=for-the-badge&logo=opentofu&logoColor=black" alt="OpenTofu">
</p>

---

Gothic Framework is a full-stack Go framework for building fast, modern web applications with the **GOTTH** stack: **Go**, **templ**, **TailwindCSS**, and **htmx**. It brings Next.js-style ergonomics to Go: file-based routing, static and ISR caching, image optimization, a WebAssembly client runtime, and one-command deploys to AWS or GCP.

## <img src="https://raw.githubusercontent.com/gothicframework/.github/main/profile/assets/gopher-blue.png" height="32" alt="Gopher" align="middle"> Go on both sides

- **Server**: file-based routing, `RouteConfig` with `STATIC`, `ISR`, and `DYNAMIC`, a cache layer (CDN headers, in-memory, Redis, local files), and templ rendering.
- **Browser**: `ClientSideState` is Go compiled to WebAssembly. The static core holds topics, durable page state, and the client runtime, and installs htmx inside the same WASM binary.
- **One language**: typed data shared between server and client, generated JSON, and no JavaScript build step for state.

## ⚡ HTMX 4, in Go

The v4 line embeds **htmx-go 4.0.2**, a Go/WASM port of htmx compiled inside `core.wasm`. There is no separate htmx script. The port tracks upstream 4.0.2, with `hx-partial` multi-target swaps, request timeouts, trigger and swap parity, and the Topic-to-htmx bridge.

## 🛠️ Agent-friendly by design

`gothic hot-reload` serves the **gothic-dev MCP** at `/_gothicframework/mcp`. It gives an agent a 360 view of the running app:

- a managed browser, headless or headful, with viewport pinning;
- screenshots at several widths, zoom, baseline diff, and two-width compare;
- screencast takes with timeline marks;
- the server request trace and the dev bus (topics, durable state, control events, console errors);
- a bounded audit for web vitals, SEO, and axe accessibility;
- the build pipeline (templ, CSS, WASM, Go, sync, status);
- the bundled skill corpus, version-gated by the project pins.

## ☁️ Deploy with OpenTofu

`gothic deploy` builds the container and applies an OpenTofu stack. AWS and GCP are first-class targets:

- **AWS**: Lambda, CloudFront, S3, ECR.
- **GCP**: Cloud Run, Cloud CDN with a load balancer, Secret Manager, Artifact Registry.

Secrets stay out of the config and the state. `ENV` supports Secret Manager references, SSM, and raw values.

## 🧩 The engine

Gothic Framework is built from several components that work together as one full-stack Go engine. Each repository below is one part of that engine.

| Repository | What it is |
|---|---|
| 🧠 [core](https://github.com/gothicframework/core) | The runtime at the heart of the engine: it runs on the server and in the browser, with Go compiled to WebAssembly. |
| 🧩 [components](https://github.com/gothicframework/components) | The native UI components that bring the Next.js-like features to life, including optimized, SEO-friendly images. |
| 🔌 [middlewares](https://github.com/gothicframework/middlewares) | The glue between the runtime and your Go server: cache, assets, and the built-in routes. |
| ⚡ [cli](https://github.com/gothicframework/cli) | The `gothic` command: create, run, build, and deploy a Gothic app, with the dev MCP for agents. |
| 🌐 [htmx-go](https://github.com/gothicframework/htmx-go) | The Go/WASM port of htmx that powers client-server interactivity inside the core. |
| 🛠️ [vscode-plugin](https://github.com/gothicframework/vscode-plugin) | The editor extension that keeps templ and generated files comfortable in VS Code. |

## 🚀 Get started

```bash
go install github.com/gothicframework/cli/v4/cmd/gothic@latest
gothic init github.com/you/my-app
cd my-app
gothic hot-reload
```

Read the docs at [gothicframework.com](https://gothicframework.com).

---

<p align="center">
  Ideas, issues, and contributions are welcome in each repository.
</p>

<p align="center">
  🦇 Built with 🖤 by <a href="https://github.com/felipegenef">Felipe Gené</a> since October 25, 2024.<br>
  Gopher by <a href="https://go.dev/blog/gopher">Renée French</a>, <a href="https://creativecommons.org/licenses/by/3.0/">CC BY 3.0</a>. MIT licensed.
</p>
