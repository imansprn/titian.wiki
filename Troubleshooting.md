# Troubleshooting

Start with the project slug shown by `list`. Commands below use `example` as a placeholder and run from the Titian root.

```sh
./bin/titian list
./bin/titian status example
./bin/titian doctor example
./bin/titian doctor example --public
```

## Find the failing layer

| Observation | Check next |
|---|---|
| Local auth or bridge check fails | Project services, runtime, and `.titian/logs/` |
| Local routing fails | Gateway status and project registration |
| Local checks pass, public HTTPS fails | DNS, proxy/Funnel, connectivity, Mac sleep |
| HTTPS works, authorization fails | Project URL, project PIN, and client OAuth flow |
| Authorization works, tools fail | Project bridge/runtime, filesystem access, tool error |
| Only one project fails | That project's configuration and services |
| Every project fails remotely | Shared gateway, public proxy, or machine connectivity |

## Client says “unavailable”

1. Verify the full URL from `list`, including the project prefix and `/mcp`.
2. Ensure the project is enabled and the Mac is awake.
3. Run local and public doctor checks separately.
4. If public HTTPS passes, retry the connection in the client and inspect the specific OAuth or tool error.

A successful localhost check does not establish internet reachability. A browser on the same tailnet can also take a different route from a remote client.

## Local checks pass but public TLS fails

```sh
tailscale status
tailscale funnel status
tailscale netcheck
./bin/titian doctor example --public
```

Confirm Funnel points to gateway port 8300. Public doctor checks use public DNS addresses to help avoid a misleading success through private tailnet routing.

An error such as `SSL_ERROR_SYSCALL` during the TLS handshake occurs before MCP authentication. It is evidence of a transport failure, not evidence that the consent PIN is wrong. Possible causes include the public forwarding path, relay reachability, and local connectivity; the message alone does not identify one exact cause.

If the forwarding configuration is correct but stale, an operator can refresh the Funnel mapping during a suitable interruption window:

```sh
tailscale funnel --https=443 off
tailscale funnel --bg 8300
./bin/titian doctor example --public
```

**This briefly interrupts public access to every project using the gateway.** Do not use it for unrelated OAuth errors. Allow propagation and recheck. If one advertised relay address works and another fails, recovery is partial; an occasional successful connection is not proof of stability. Collect sanitized diagnostics and investigate the Tailscale/network path if the failure persists.

## Gateway or project service is down

```sh
./bin/titian status
./bin/titian restart example
./bin/titian doctor example
```

For a gateway failure, use `./bin/titian restart gateway`. For first setup only, start it using `init --origin YOUR_HTTPS_ORIGIN --start-gateway`. A disabled project should be restored with `enable example`.

Inspect `.titian/logs/` for startup errors. Check that the configured Node executable and repository path still exist. Avoid starting duplicate processes manually on the same ports.

## Runtime missing or dependencies changed

For a missing first runtime:

```sh
npm ci
./bin/titian runtime install
```

For an existing runtime after an update:

```sh
npm ci
./bin/titian runtime check
./bin/titian runtime update
```

`install` intentionally refuses to overwrite an installed runtime. `update` restarts active project services, interrupting in-flight work.

## OAuth approval or token exchange fails

- Use the PIN under the selected project's state directory.
- Initiate a fresh connection from the client; do not reuse an old authorization URL or code.
- Confirm the client supports OAuth dynamic registration and PKCE S256.
- Do not manually substitute the PIN for a client secret or access token.
- After deliberate credential revocation, reconnect the client.

If HTTPS discovery itself fails, resolve the public transport problem first. Do not delete OAuth state as a general troubleshooting step.

## Tools fail after a restart

Retry the request or reconnect/reinitialize the client. A server restart can interrupt in-flight requests. Inspect bridge logs if failures continue; transport/session behavior can vary with the installed version.

## Wrong roots, missing files, or build command fails

Call `titian_project_info` and compare its roots with the intended folders. Update the full root list if necessary. The first root is the default terminal directory. Check OS permissions and locally installed project dependencies. A `build` capability label does not define or install a build command.

## CLI missing, moved installation, or interrupted operation

- `titian: command not found`: run `./bin/titian` from the repository root, or fix your PATH/symlink.
- Repository moved: follow the [migration guide](https://github.com/imansprn/titian/blob/main/docs/migration.md); launchd may still reference the old path.
- Interrupted lifecycle operation: run `./bin/titian recover`, then `status` and `doctor`.

## Report a useful issue

Include the Titian commit (`git rev-parse --short HEAD`), macOS and Node versions, failing command, expected/actual result, whether one or all projects fail, and sanitized local/public doctor output. Include only relevant redacted log lines. Remove tokens, PINs, authorization headers, OAuth codes/state, private hostnames, and private paths. Report security vulnerabilities privately.
