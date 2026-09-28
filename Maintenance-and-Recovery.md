# Maintenance and Recovery

## Update a clean source checkout

Review local modifications before updating. Do not overwrite work in progress.

```sh
git status --short
git pull --ff-only
npm ci
./bin/titian runtime check
./bin/titian runtime update
./bin/titian doctor
./bin/titian doctor --public
```

If the checkout is dirty or pull cannot fast-forward, resolve that situation before proceeding. Runtime check validates a temporary build. Runtime update replaces the active runtime, restarts active project services, and retains the previous runtime for rollback. Schedule interruption-sensitive work accordingly.

Do not confuse first-time `runtime install` with `runtime update`.

## Logs and interrupted operations

```sh
./bin/titian status
./bin/titian rotate-logs
./bin/titian recover
```

Logs live under `.titian/logs/` by default. `recover` handles interrupted manager transactions; follow it with status and doctor checks. Review relevant logs privately before reporting a sanitized issue.

## Private state and backups

The default state directory is `.titian/`. It contains manager settings, project registry, instances, credentials, logs, launch agent copies, generated runtime, and archives. Back it up privately, separately from source, and protect backups as credentials. For a consistent backup, avoid concurrent lifecycle changes and coordinate service downtime where necessary.

`TITIAN_DATA_DIR` selects an alternate state directory. Use an absolute path and set it consistently when invoking the CLI. Generated services retain the configured location. The CLI reads environment variables; it does not automatically load a dotenv file. `MCP_NODE_BIN` can select the Node executable.

Changing directories or restoring state to another machine may require service-path and origin migration. Do not start a second copy with duplicate configuration unintentionally. Follow the [migration guide](https://github.com/imansprn/titian/blob/main/docs/migration.md).

## Development checks

```sh
npm test
npm run test:manager
npm run test:dependencies
npm audit
```

Unit and dependency checks use temporary state. Live checks below have side effects on the installed environment:

```sh
python3 tests/verify_live.py
python3 tests/test_lifecycle.py
```

Live verification creates test OAuth clients. Lifecycle testing temporarily adds and removes a project. Run these deliberately, not as an assumed read-only production diagnostic.

## Security maintenance

Review [SECURITY.md](https://github.com/imansprn/titian/blob/main/SECURITY.md) when upgrading old installations or revoking access. Updating vulnerable code alone may not revoke previously issued credentials. Follow the documented rotation requirements and reconnect affected clients.
