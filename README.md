# template-audit

`template-audit` is a small, **strictly read-only** security auditor for Unraid-style Docker XML templates (`my-<container>.xml` files that describe how a container is created), written in [Rattle](https://github.com/anthropics/rattle) with a **formally verified** core.

It reads every `*.xml` file in a template directory and flags risky container settings, such as privileged mode, Docker socket mounts, sensitive host paths mounted read-write, dangerous Linux capabilities, host networking, and unpinned image tags. It never modifies any template or file, never starts, stops, or touches containers, and never reads or prints `<Config Type="Variable">` values, so environment variables and secrets stay private.

## What it checks

| Finding | Severity | Risk bit |
| --- | --- | --- |
| `<Privileged>true</Privileged>` or `--privileged` in `<ExtraParams>` | CRITICAL | bit 0 (1) |
| Docker socket (`docker.sock`) mounted read-write | CRITICAL | bit 1 (2) |
| Sensitive host path (`/`, `/etc`, `/boot`, `/root`, `/var/run`) mounted read-write | HIGH | bit 2 (4) |
| Dangerous capability `--cap-add=ALL` or `--cap-add=SYS_ADMIN` | HIGH | bit 3 (8) |
| Host network mode (`<Network>host</Network>`) | WARN | bit 4 (16) |
| Docker socket mounted read-only | WARN | bit 5 (32) |
| Unpinned image tag (no tag, or `:latest`, and no `@sha256:` digest) | WARN | bit 6 (64) |

`--cap-add=NET_ADMIN` is reported as an informational note and does not raise the severity. Mounts are read from `<Config Type="Path">` entries and from `-v` / `--volume` / `--mount` arguments in `<ExtraParams>`.

Each template gets a 7-bit risk code (0-127) and one of four severities: `CRITICAL`, `HIGH`, `WARN`, or `PASS`. The report lists templates grouped by severity, then a summary and a final verdict:

- `Verdict: ALL PASS`
- `Verdict: WARNINGS ONLY`
- `Verdict: HIGH FINDINGS`
- `Verdict: CRITICAL FINDINGS`

Exit codes:

- `0`: audit passed the threshold.
- `1`: findings exceeded the threshold (any HIGH or CRITICAL by default, or any non-PASS finding with `--fail-on-warn`).
- `2`: usage or I/O error.

## Formal verification

The decision logic lives in `core/` (`template_audit_core`), a plain-Rattle library marked `#![total]` (guaranteed panic-free and terminating) with AnTT `requires`/`ensures` contracts that the Rattle compiler checks at build time with zero axioms:

| Function | What is proved |
| --- | --- |
| `evaluate_template_risk` | Maps the 7 boolean risk flags to the exact 7-bit bitmask spec `specs.template_risk`; `result <= 127`; and `result == 0` **if and only if** all 7 flags are false. |
| `severity_level` | Maps a risk bitmask to `0 = PASS`, `1 = WARN`, `2 = HIGH`, `3 = CRITICAL`; `result <= 3` and `result == 0` iff the code is `0`. |
| `is_clean` | Result equals `specs.is_clean` and is true iff `evaluate_template_risk(...) == 0`. |
| `classify_mount_sensitivity` | Panic-free host mount classifier: `0 = normal`, `1 = docker.sock`, `2 = sensitive host path`; `result <= 2`. |
| `classify_cap_danger` | Panic-free Linux capability classifier: `0 = normal`, `1 = elevated (NET_ADMIN)`, `2 = dangerous (ALL, SYS_ADMIN)`; `result <= 2`. |

Specifications are in `core/specs/Lib.antt`, with the proof modules in `core/proofs/Lib.antt` and `proofs/Lib.antt`. The CLI (`src/main.rt`, Rattle's Rust dialect) only does XML parsing, file I/O, and formatting, and calls these verified functions.

## Layout

```
template-audit/
├── MODULE.bazel          # depends on a local Rattle checkout via local_path_override
├── BUILD.bazel           # rattle_binary "template_audit" (o3 = True)
├── .bazelrc, .bazelversion
├── core/                 # template_audit_core: plain Rattle + AnTT specs and proofs
│   ├── src/lib.rt
│   ├── specs/Lib.antt
│   └── proofs/Lib.antt
├── src/main.rt           # CLI (Rust dialect)
└── proofs/Lib.antt       # binary-level proof module
```

Expected layout when building (the default `local_path_override` points at `../rattle/rattle`):

```
parent/
├── rattle/              # git clone https://github.com/anthropics/rattle parent/rattle
│   └── rattle/          # the Rattle Bazel module (bootstrap it per its README)
└── template-audit/      # this repository
```

If your Rattle checkout lives elsewhere, edit `path` in `local_path_override` in `MODULE.bazel` (and the `try-import` in `.bazelrc`) to point at it. Follow the Rattle repository's own instructions for bootstrapping the compiler and installing Bazel (pinned here to Bazel 9.3.1).

## Building

From this directory, with `bazel` on your `PATH`:

```bash
bazel build //:template_audit
```

The build only succeeds if every contract and proof is discharged, so a successful build is the verification. The resulting binary is at `bazel-bin/template_audit` (copy it anywhere, e.g. `/usr/local/bin/template-audit`). Alternatively, run the build inside a container that has the Rattle toolchain and Bazel installed, mounting the parent directory.

## Usage

```bash
# Audit the XML templates in ./templates
template-audit

# Point --templates-dir at your own Docker XML template directory
template-audit --templates-dir /path/to/your/templates

# Audit a single template, by container Name or file name
template-audit --templates-dir /path/to/your/templates --only my-webapp

# Print only counts and the verdict, and fail on any warning too
template-audit --summary-only --fail-on-warn

template-audit --help
```

### Options

| Flag | Default | Meaning |
| --- | --- | --- |
| `--templates-dir PATH` | `./templates` | Directory of Docker XML templates; point it at the directory where your templates are stored |
| `--only NAME` | (none) | Audit only the template whose container `Name` or file name (without `.xml`) matches |
| `--summary-only` | off | Print only counts and the overall verdict |
| `--strict` | on | Exit 1 if any HIGH or CRITICAL findings exist (default behavior) |
| `--fail-on-warn` | off | Exit 1 if any non-PASS (WARN, HIGH, or CRITICAL) findings exist |
| `-h`, `--help` | | Show help |

## License

MIT. See [LICENSE](LICENSE).
