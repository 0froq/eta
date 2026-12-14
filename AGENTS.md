# eta

Read the design before writing code: `docs/artideck/specs/2026-12-15-harness-design.md`.

- The pointer names the full design artifact and how to read it with `adeck`.
- Start at M0 and work down the milestone table. Each milestone has a command you run to prove it.
- Go module `github.com/0froq/eta`. Pure Go, no Node or Python runtime dependency.
- v1 has no extension host. Leave the `ExtensionHost` interface empty rather than filling it.
- Session files are pi 1.9.1 format, written under `~/.eta/sessions/`.
