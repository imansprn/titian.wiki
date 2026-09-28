# Managing Projects

Run these commands from the Titian repository root. Replace example paths with existing absolute directories.

## Separate projects

```sh
./bin/titian add "Website" /path/to/website --slug website
./bin/titian add "Mobile" /path/to/mobile --slug mobile
./bin/titian list
```

Each project has independent OAuth state and processes, with URLs ending in `/projects/website/mcp` and `/projects/mobile/mcp`. The gateway and installation are shared.

## One project with multiple roots

```sh
./bin/titian add "Example" /path/to/backend /path/to/mobile \
  --slug example --capabilities mobile backend git test build
```

Both folders belong to one connection and share its credentials. The first root is the default terminal working directory. Folder configuration does not isolate terminal commands from the rest of the OS account.

## Update

```sh
./bin/titian update example /path/to/backend /path/to/new-mobile
./bin/titian update example --name "Example application"
./bin/titian update example --capabilities mobile backend git test build
```

Supplying roots replaces the configured root list. Omitting roots leaves them unchanged. Updates restart affected services while preserving project credentials and URL.

To clear capability labels:

```sh
./bin/titian update example --capabilities
```

Labels describe intended work; they do not install tools or grant permissions. See [Authentication and Metadata](Authentication-and-Metadata).

## Preview and lifecycle

```sh
./bin/titian add "Preview" /path/to/project --slug preview --dry-run
./bin/titian update example /path/to/new-root --dry-run
./bin/titian status example
./bin/titian restart example
./bin/titian disable example
./bin/titian enable example
./bin/titian remove example --dry-run
```

Disable a connection to stop its services while retaining its configuration and credentials. Enable it to resume.

When ready to remove the registration:

```sh
./bin/titian remove example
```

Removal stops services and archives state; it does **not** delete application source folders. Remove the connection separately in the client. Re-adding the same slug creates fresh credentials, so clients must reconnect.

Use the CLI instead of manually editing the registry: it coordinates routes, services, and recovery state.
