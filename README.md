# verible-package

Prebuilt [Verible](https://github.com/chipsalliance/verible) binaries. This repo does not contain the Verible sources.

[chipsalliance/verible](https://github.com/chipsalliance/verible) already publishes a static Linux x86_64 tarball. The build workflow downloads that release, runs the tools on **ubuntu-24.04** and **ubuntu-26.04**, and attaches both named assets to one package release:

- `verible-ubuntu-26.04.tar.gz` — `ubuntu-26.04` / `ubuntu-latest` (while latest is 26.04)
- `verible-ubuntu-24.04.tar.gz` — `ubuntu-24.04`

Both assets are the same upstream static build. The two names exist so [`daxzio/setup-verible`](https://github.com/daxzio/setup-verible) can pick the file from the runner’s Ubuntu version, the same way as Yosys and Icarus.

The binaries are licensed the same way as [chipsalliance/verible](https://github.com/chipsalliance/verible) (Apache-2.0).

## Automatic weekly check

Workflow **Watch upstream Verible releases** runs Mondays 06:00 UTC. If the newest stable GitHub release on chipsalliance/verible is not yet a tag here, it dispatches **Build** for both Ubuntu images. Prereleases and drafts are ignored.

Manual check: Actions → Watch upstream Verible releases → Run workflow.

## Publish a version

Actions → Build → Run workflow. Set `tag` to an upstream tag such as `v0.0-4306-g230db676`.

- `targets` — check both images (`all`), or only `24.04` or `26.04`.

Asset URLs:

```text
https://github.com/daxzio/verible-package/releases/download/<tag>/verible-ubuntu-26.04.tar.gz
https://github.com/daxzio/verible-package/releases/download/<tag>/verible-ubuntu-24.04.tar.gz
```

Archive layout: `bin/verible-verilog-lint`, `bin/verible-verilog-format`, and the other upstream tools.
