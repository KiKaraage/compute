# compute

Reusable GitHub Actions compute workflows.

## `build-generic-blood`

Builds a `BLOOD_CPU=generic` (x86-64 SSE2 baseline) Blood compiler, `blood-dev` and a sealed
`std-store` from `anomalyco/blood` on a GitHub-hosted runner, for machines without AVX2.

Trigger it manually:

```sh
gh workflow run build-generic-blood.yml -R KiKaraage/compute -f blood_ref=dev -f cpu=generic
gh run watch -R KiKaraage/compute
```

Download the artifact:

```sh
gh run download -R KiKaraage/compute -n blood-generic -D /tmp/blood-generic
```

The artifact contains `stage/blood`, `stage/blood-dev`, `stage/std-store/`, `stage/info.txt` and
the licenses.
Install into `~/.local/blood` and run `~/.local/bin/blood-rebuild-generic` for later updates.
