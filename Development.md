# Development

## Requirements

- Bun 1.1 or newer
- TypeScript comes from the project dependencies; no global install needed

## Setup

```bash
git clone https://github.com/sachnun/gphoto
cd gphoto
bun install
```

## Scripts

| Script | Command | Purpose |
|---|---|---|
| `bun run dev` | `bun run src/main.ts` | Run the CLI from source |
| `bun test` | `bun test` | Run the test suite |
| `bun run test:watch` | `bun test --watch` | Re-run tests on change |
| `bun run test:coverage` | `bun test --coverage` | Coverage report |
| `bun run typecheck` | `tsc --noEmit` | Type check only |
| `bun run check` | `tsc --noEmit && bun test` | What CI should run |

```bash
bun run check
```

The suite has 223 tests across 15 files and finishes in well under a second. It never touches the network or a real account.

## Project layout

| Path | Contents |
|---|---|
| `src/main.ts` | Entry point; builds the command tree |
| `src/cli/` | CLI plumbing: command helper, runner, help renderer, API factory |
| `src/commands/` | One file per command group |
| `src/core/` | API client, auth, protobuf, upload engine, media parser, config |
| `src/lib/` | Terminal output and package metadata |
| `test/cli/` | Help rendering and dispatch tests |
| `test/commands/` | Command behaviour against a fake API |
| `test/core/` | Wire-format, parsing, hashing, HTTP, config tests |
| `test/fixtures/` | Fake API, sample library, auth constants |

## How the pieces fit

```
main.ts
  └─ runCli (src/cli/run.ts)
       ├─ renderHelp / renderVersion (src/cli/usage.ts)
       └─ citty runCommand
            └─ command run()
                 ├─ resolveAuthData (src/core/config.ts)
                 ├─ createApi (src/cli/api-factory.ts) → PhotosApi (src/core/api.ts)
                 └─ output helpers (src/lib/ui.ts)
```

`PhotosApi` speaks protobuf over HTTPS. Request bodies are built with `Writer` and `ProtoNode`, responses are decoded with `decodeFields` and `decodeNode`, and `parseSnapshot` turns the library state into plain `MediaItem` and `Album` objects.

## Testing without an account

Three seams make the tests hermetic:

| Seam | File | Use |
|---|---|---|
| `setApiFactory` | `src/cli/api-factory.ts` | Swap `PhotosApi` for `FakePhotosApi` |
| `GP_CONFIG_DIR` | `src/core/config.ts` | Point the config store at a temp directory |
| `globalThis.fetch` | `src/core/http.ts` | Stub HTTP with per-route responses |

A command test looks like this:

```ts
import { setApiFactory } from "../../src/cli/api-factory.ts";
import { FakePhotosApi } from "../fixtures/fake-api.ts";

const api = new FakePhotosApi();
setApiFactory(() => api as unknown as PhotosApi);
await runCommand(lsCommand, { rawArgs: ["--videos"] });
expect(api.callsTo("getLibraryState")).toHaveLength(1);
```

`FakePhotosApi` records every call and serves canned library state from `test/fixtures/library.ts`. Wire-level tests build protobuf responses with `Writer` and assert on the request body instead.

Always `resetApiFactory()` afterwards so one test cannot leak into the next.

## Adding a command

1. Create `src/commands/<name>.ts` and export a command built with `command()` from `src/cli/command.ts`.
2. Declare args with citty definitions. Use the shared flags from `src/cli/common.ts` (`jsonArg`, `yesArg`, `proxyArg`, `authDataArg`, `recursiveArg`).
3. Resolve credentials with `resolveAuthData(str(args.authData))` and build the client with `createApi(...)`.
4. Register the command in the `subCommands` map in `src/main.ts`, and add an example if it is worth showing in `--help`.
5. Add tests under `test/commands/` using `FakePhotosApi`.

Help text, usage lines, and flag alignment come from the arg definitions, so nothing needs to be written twice.

## Adding an API call

1. Add the RPC path to the `RPC` map in `src/core/api.ts`.
2. Build the body with `Writer` or a `ProtoNode` plus `encodeNode`.
3. Decode the response with `decodeFields`, `getBytes`, and `getString`, or with `decodeNode` for nested data.
4. Cover it in `test/core/api.test.ts` by stubbing `fetch` and asserting on the encoded request body.

`src/core/library-bodies.ts` holds the large static request bodies for the library RPCs. They are copied from captured app traffic and edited field by field.

## Style notes

- Source, tests, and docs are written in English.
- Commands never print ANSI escapes when stdout is not a TTY; use the helpers in `src/lib/ui.ts`.
- Human output goes to stdout, progress and diagnostics to stderr, so `--json` pipelines stay clean.
- `fail()` writes `error <message>` and exits 1; tests assert on that by spying on `process.exit`.

## Release

```bash
git tag v0.1.0
git push origin v0.1.0
```

Users pin it with `bun install -g github:sachnun/gphoto#v0.1.0`. The version printed by `--version` comes from `package.json`.
