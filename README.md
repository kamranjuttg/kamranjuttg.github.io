# Contributor Compass

Live preview: https://kamranjuttg.github.io/

A lightweight, static onboarding guide for contributors to [TensorPass AI Connect](https://github.com/tensorpass/aiconnect).

## What's Included

- **Static onboarding steps:** Four-step contributor path covering orienting in the repo, finding an unclaimed issue, aligning with the `/claim` workflow, and shipping a focused pull request.
- **Session-persistent PR checklist:** Five-item pre-PR checklist with progress tracking and a **Reset checklist** control.
- **Official source links:** Direct links to the repository README, `CONTRIBUTING.md`, open issues, Web Components example, docs, and security policy.
- **Inline AI Connect chat:** Embeds `<aiconnect-chat>` using the official npm `@tensorpass/aiconnect-elements` `0.1.27` bundle loaded locally from `package/dist/aiconnect-elements.js`. The bundled `package/` directory includes its `LICENSE` and `NOTICE` files.
- **Graceful fallback:** Displays a visible notice and links to official docs if the chat script fails to load or JavaScript is disabled.

## Local Preview

Serve the directory over HTTP rather than opening `index.html` via `file://` by running `python -m http.server 8000`, then open `http://127.0.0.1:8000/index.html`.

## Deployment & Configuration

- The public GitHub Pages deployment configures a public `site-key` attribute on `<aiconnect-chat>` for the free-answer flow.
- No MCP server, private credentials, or API secrets are embedded in the repository.

## Smoke-Tested Behavior

- Checklist persistence (same-tab refresh) and **Reset checklist**
- Keyboard focus visibility and navigation
- CONTRIBUTING source link
- Narrow viewport layout

## Current Status & Limitations

- **Live AI unverified:** In testing on Chrome and Edge, the `aiconnect-chat` widget loaded from the same-origin `package/dist/` bundle, but sample prompts failed to reach TensorPass. No successful AI response has been verified yet.
- **No live repository access:** `mcp` is intentionally omitted because no MCP server is connected. The chat cannot inspect live GitHub issues, pull requests, or active `/claim` assignments.
- **External dependency & sign-in:** Live chat responses depend on external TensorPass connectivity and may require AI Wallet or OpenRouter sign-in depending on the flow used. Always verify answers against the official sources.

## Privacy

- **Checklist:** Stored only in your browser tab via `sessionStorage` and never transmitted.
- **Chat:** Do not enter API keys, passwords, private code, or unpublished security reports into the chat. Report security vulnerabilities privately to `security@tensorpass.app` per the official security policy.
