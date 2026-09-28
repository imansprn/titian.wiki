# Authentication and Metadata

## OAuth connection flow

1. The client discovers OAuth settings for the selected project.
2. It registers dynamically and starts authorization with PKCE S256.
3. The owner approves the request using that project's consent PIN.
4. The client exchanges its authorization code for tokens and refreshes them when needed.

The consent PIN is not an access token, client ID, or client secret. Do not place it in a URL or use it as a bearer token. The `client_credentials` grant is not supported.

Use the complete project MCP URL. Different project URLs have separate OAuth state; approving one does not configure every other project.

## Identify the connected project

Authenticated clients can call the read-only `titian_project_info` tool or read the MCP resource `titian://project/metadata`:

```json
{
  "project": "example",
  "roots": ["/path/to/backend", "/path/to/mobile"],
  "capabilities": ["mobile", "backend", "git", "test", "build"]
}
```

The `project` field is the slug. Roots are configured directories. Capabilities are optional descriptive labels, defaulting to an empty array. Labels use lowercase letters, digits, and hyphens, with a maximum length of 64 characters per label.

Metadata is also included in initialization instructions. Resource visibility depends on the client; use the tool when its UI does not expose resources. Paths are returned through the authenticated MCP connection, not public OAuth discovery metadata.

## Protect credentials

State is stored under `.titian/instances/<slug>/` by default. Keep PINs, signing keys, tokens, state files, logs, and backups private. Do not reset credentials to troubleshoot a TLS or DNS failure: those failures occur before OAuth.

Revocation and security updates can invalidate client sessions. Follow [SECURITY.md](https://github.com/imansprn/titian/blob/main/SECURITY.md) for revocation and older-version upgrade requirements, then reconnect affected clients.
