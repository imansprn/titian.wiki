# FAQ

## Does Titian support multiple projects?

Yes. Add each with `./bin/titian add`. They share one gateway and installation but have separate URLs, credentials, root configuration, and processes. See [Managing Projects](Managing-Projects).

## Can one project expose several folders?

Yes. Supply multiple absolute paths to `add` or `update`. They share one connection. The first path is the default terminal working directory.

## Do I need a separate installation for Desktop and other projects?

No. They use the same Titian installation and management commands. A migrated Desktop connection may retain the legacy root `/mcp` endpoint.

## Why are both 8000 and 8300 present?

8300 is the shared gateway. A migrated installation may use 8000 for one project's auth proxy. Project ports are internal implementation details; the client uses the public HTTPS URL. See [Architecture and Ports](Architecture-and-Ports).

## Can every project use the same public port?

Yes. The shared HTTPS endpoint normally uses port 443, with routing by project path. Separate local auth and bridge processes still need distinct listening ports.

## Can I use my own reverse proxy?

Yes. Preserve paths and forward public HTTPS to `127.0.0.1:8300`. Configure Titian with the same public origin. Do not publish the bridge directly, bypassing the auth proxy.

## Is the consent PIN a bearer token or client secret?

No. Enter it only on the project's consent page for a connection you initiated. The client registers and obtains its own OAuth tokens.

## Why does local doctor pass while the client is unavailable?

Local checks do not prove public reachability. Run `doctor example --public` and inspect DNS, HTTPS, Funnel, and machine connectivity. Public TLS failure happens before OAuth. See [Troubleshooting](Troubleshooting).

## Does each MCP expose project metadata?

Yes. Use `titian_project_info` or `titian://project/metadata` after authentication. Both return the slug, configured roots, and capability labels.

## Are capabilities detected automatically or enforced?

No. They are configured descriptive labels. They neither detect frameworks nor guarantee command availability or impose permissions.

## Are projects securely sandboxed from one another?

No. Separate credentials and processes do not create OS isolation. Terminal tools retain the service account's permissions. Titian is intended for a single owner; consult [SECURITY.md](https://github.com/imansprn/titian/blob/main/SECURITY.md).

## Does remove delete my application?

No. It stops project services and archives Titian state while preserving source folders. Remove the client connection separately. Re-adding the slug creates fresh credentials.

## Does disable preserve credentials?

Yes. Use disable/enable when temporarily stopping a connection. Removal and re-creation have different credential behavior.

## Can the Mac sleep or go offline?

Remote access depends on the Mac and network being available. Keep it awake and online during use.

## Is Linux supported?

The service manager currently uses macOS launchd. Protocol tests run on Linux, but that is not a supported Linux service installation workflow.

## Can I move the Titian folder?

Not as a simple move while services run. Installed service configuration contains paths. Follow the [migration guide](https://github.com/imansprn/titian/blob/main/docs/migration.md).

## Should I commit .titian or copy my entire .git directory publicly?

No. Machine state, credentials, logs, backups, and development snapshots can contain secrets. Publish intended source branches or clean source archives only.

## What is mcp-project?

It may remain as a compatibility symlink to `titian` after migration. It is not a separate product or installation.
