# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in Liber UI (the web application, API routes, CLI, or npm packages), please **do not open a public issue**.

Report it privately via GitHub Security Advisories:

- https://github.com/Ericjason2/Liber-UI/security/advisories/new

Please include:

- A description of the vulnerability and potential impact
- Steps or a proof-of-concept to reproduce the issue
- The affected package, route, or file path

## Security Expectations

- All SVG assets in `content/` are checked by `npm run validate` to reject `<script>`, `<foreignObject>`, inline `on*` event handlers, and external URLs.
- `@liber-ui/cli` enforces workspace-confined file writes (`process.cwd()`) and supports `--dry-run` before modifying local files.
