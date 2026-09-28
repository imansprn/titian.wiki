# Architecture and Ports

```text
Remote MCP client
       |
 Public HTTPS :443
       |
 HTTPS proxy / Tailscale Funnel
       |
 Titian gateway 127.0.0.1:8300
       |-- /projects/app-a/* -> OAuth proxy A -> MCP bridge A -> Desktop Commander A
       `-- /projects/app-b/* -> OAuth proxy B -> MCP bridge B -> Desktop Commander B
```

## Which port does the client use?

| Layer | Port | Purpose |
|---|---|---|
| Public HTTPS | Usually 443 | Client-facing secure connection |
| Shared gateway | 8300 | Routes project URLs to the correct OAuth proxy |
| Project auth proxy | Assigned per project | OAuth endpoints and authenticated request validation |
| Project bridge | Assigned per project | Translates HTTP MCP to the project's Desktop Commander process |

All Titian services listen on loopback. Only the gateway should be forwarded by the public HTTPS proxy. Consult your local configuration and service status for assigned ports; do not assume every installation uses the same project ports.

Port 8000 may belong to a migrated Desktop auth proxy. It is not an additional public gateway. Multiple services cannot bind the same address and port, but multiple projects share one public HTTPS port through path routing.

## Desktop versus other projects

Desktop Commander is the underlying tool runtime for every project. A project called Desktop follows the same managed architecture. A migrated legacy connection may retain `/mcp` through `rootRoute: true`, preserving its issuer and credentials. Newly added projects use `/projects/<slug>/mcp`.

Migrating an unrestricted Desktop connection preserves that access; assigning a project name does not introduce filesystem isolation.

## Files and services

| Location | Role |
|---|---|
| `bin/titian` | Public CLI |
| `src/gateway/` | Shared routing |
| `src/auth/` | OAuth authentication |
| `src/bridge/` | MCP HTTP and stdio bridge |
| `src/manager/` | Registry, runtime, and launchd management |
| `.titian/` | Private machine state, generated runtime, credentials, and logs |

macOS launchd runs the gateway and each project's auth/bridge services. Source code is installed once at the repository root. `.titian/` is private state, not another source project.

See the maintained [architecture document](https://github.com/imansprn/titian/blob/main/docs/architecture.md) for implementation details.
