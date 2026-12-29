# tool4d-lsp-stdio

`tool4d-lsp-stdio` is a stdio bridge between a Language Server Protocol
client and **tool4d**, the headless 4D runtime. It exposes 4D compile
validation and code intelligence (hover, completion, goto-definition,
document symbols) to editors and coding agents.

## Subcommands

- `validate` / `check-syntax` — compile-check `.4dm` files or a whole
  project and report diagnostics
- `hover`, `completion`, `goto-definition`, `document-symbols` — one-shot
  LSP queries
- `mcp` — persistent MCP server (or `--foreground` stdio mode) that keeps
  a tool4d LSP session alive for repeated calls
- `install-components` — stage `dependencies.json` components for
  tool4d

Run `tool4d-lsp-stdio --help` for the full interface.

## Requirements

The binary itself is self-contained, but every subcommand needs a
**tool4d** binary to drive. Discovery order: `--tool` /
`TOOL4D_PATH`, `PATH`, the 4D Analyzer VS Code extension storage, then
conventional install locations. Pin the build with `--tool` when the
project targets a specific 4D release.

## Releases

GitHub Releases ship prebuilt archives per platform:

| Platform | Asset |
|---|---|
| macOS arm64 / x64 | `tool4d-lsp-stdio-macos-{arm64,x64}.tar.xz` (Developer ID signed and notarized) |
| Windows arm64 / x64 | `tool4d-lsp-stdio-windows-{arm64,x64}.tar.xz` (Authenticode signed) |
| Linux arm64 / x64 | `tool4d-lsp-stdio-linux-{arm64,x64}.tar.xz` (unsigned) |

Each release includes `SHA256SUMS`. Archives contain the executable at
the root (`tool4d-lsp-stdio`, or `tool4d-lsp-stdio.exe` on Windows).

## Building

```sh
cargo build --release --locked
cargo test --locked
```

## License

MIT — see [LICENSE](LICENSE).
