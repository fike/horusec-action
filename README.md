# Horusec Action (Archived / Deprecated)

> [!WARNING]
> **This repository is archived and no longer maintained** (upstream Horusec is deprecated).
>
> Looking for a modern, zero-Docker alternative? Use **[Uirapia](https://github.com/fike/uirapia)** (`Apache-2.0`) — a single-binary Rust AppSec engine (`SAST`, `Secrets`, `Reachable SCA`, `IaC/MCP`, `SARIF 2.1.0`, `LSP` & `MCP`) that runs in milliseconds in GitHub Actions without Docker-in-Docker:
>
> ```yaml
> - name: Install & Run Uirapia SARIF Scan
>   run: |
>     curl -fsSL https://github.com/fike/uirapia/releases/latest/download/uirapia-v0.1.0-x86_64-unknown-linux-gnu.tar.gz | tar -xz
>     ./uirapia-v0.1.0-x86_64-unknown-linux-gnu/uirapia scan . --format sarif > uirapia.sarif
> ```
> *(Or install via Cargo with `cargo install uirapia` — see [github.com/fike/uirapia](https://github.com/fike/uirapia) and [crates.io/crates/uirapia](https://crates.io/crates/uirapia)).*

---

[Horusec](https://horusec.io/) is a [SAST](https://en.wikipedia.org/wiki/Static_application_security_testing) great DevSecOps tool to use for any pipeline. This is a proof of concept to embed in a Github Action.

## How to use

You can put arguments as cli (`--ignore="**/tmp/**"`), but the better way when use a configuration file. To generate the configuration file:

```bash
horusec generate
```

Below is an example with Horusec configuration. If you want to see how to use in the a real project, you can see [here](https://github.com/fike/fastapi-blog/blob/main/.github/workflows/sast.yml).

```yml
on: [push]

jobs:
  checking_code:
    runs-on: ubuntu-latest
    name: Horusec Scan
    steps:
      - name: Run Horusec
        id: run_horusec
        uses: fike/horusec-action@v0.1
        with:
          arguments: --config-file-path=horusec-config.json
```

The most common argument to pass is `--ignore` directories and target path. You can add any extra argument for Horusec supported but keep in mind that use in the argument line for your Action workflow.

Here is an example to ignore some directories and the target path is `"/"`.

```yml
on: [push]

jobs:
  checking_code:
    runs-on: ubuntu-latest
    name: Horusec Scan
    steps:
      - name: Run Horusec
        id: run_horusec
        uses: fike/horusec-action@v0.1
        with:
          arguments: -p="./" --ignore="**/.vscode/**, **/*.env, **/.mypy_cache/**, **/tests/**"
```

## Known Issue

Build Action based Docker purely isn't flexible to split arguments like it's possible when build using Javascript/Typescript.

This is a proof of concept to running Horusec as a Github Action.
