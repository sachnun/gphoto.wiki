# Installation

`gphoto` needs [Bun](https://bun.sh) 1.1 or newer. It is not published on npm: the `gphoto` package in the npm registry is an unrelated project, so install from GitHub.

## Global install

```bash
bun install -g github:sachnun/gphoto
```

Pin a release with a tag:

```bash
bun install -g github:sachnun/gphoto#v0.1.0
```

## Run without installing

```bash
bunx -p github:sachnun/gphoto gphoto --help
bunx -p github:sachnun/gphoto gphoto login
```

## From source

```bash
git clone https://github.com/sachnun/gphoto
cd gphoto
bun install
bun run dev --help
```

`bun run dev` maps to `bun run src/main.ts`, so any command works: `bun run dev ls --videos`.

## After installing

```bash
gphoto --version   # prints the package version
gphoto --help      # lists every command
gphoto login       # see Login and accounts
```

If `gphoto` is not found, add Bun's global bin directory to `PATH`:

```bash
export PATH="$HOME/.bun/bin:$PATH"
```

## Updating

```bash
bun install -g github:sachnun/gphoto
```

Reinstalling from the same source replaces the previous version. Your credentials in `~/.config/gphoto/config.json` are kept.
