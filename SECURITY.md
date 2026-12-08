# Security policy

## Reporting a vulnerability

Email **support@agent-ready.dev** with the details: the affected version, what
an attacker can do, and the steps to reproduce it. Please don't open a public
issue for a vulnerability you haven't reported yet.

Every good-faith report is read and investigated. Valid reports are credited on
request. Agent Ready does not run a paid bug bounty programme.

The same address covers the hosted service at agent-ready.dev, which publishes
its contact details at <https://agent-ready.dev/.well-known/security.txt>.

## Supported versions

Only the latest release on npm (`agent-ready-mcp`) receives fixes. Update with
`npx agent-ready-mcp@latest`, or bump the version pinned in your MCP client
config.

## Dependencies

The published package is a single bundled file (`dist/mcp-server.mjs`) built
from the versions in `package-lock.json`. It runs over stdio only and opens no
network listener. A dependency advisory affects users only if the vulnerable
code is in that bundle and reachable from the stdio server. Development-only
packages (the test and build toolchain) are never published.
