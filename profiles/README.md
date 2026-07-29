# Profiles

The application creates default JSON profiles on first launch:

- `Default-Raw-Random-Read` — raw/block 4k random read (`rdpct=100`, `seekpct=random`, `iorate=max`)
- `Default-Filesystem-Random-Read` — filesystem read workload (`format=no`)
- `Default-Filesystem-Format` — create/populate test files (`format=yes`, default file size `12g`)
- `Default-Distributed-WP` — acceptance Workload Profile: 100% random, 32k, 70% read / 30% write
  (`rdpct=70`), 16 threads on one shared test file per target (`fileio=(random,shared)`,
  `files=1`, `size=5g` — raise to `1.25t` for the full test), 5 min warmup + 30 min measured
  (`elapsed=2100`, `warmup=300`), `format=restart` (creates missing test files on first run,
  reuses them afterwards)

Retired built-in profiles (`Default-4K-Random-Read`, `Default-70-30-Random-Mix`) are removed on startup if still present.

Filesystem profiles always use fixed defaults (hidden in the Profile editor): one test file per target (`files=1`), non-shared FSD (`shared=no`), and multi-thread-safe random I/O (`fileio=(random,shared)`). **Bypass OS cache (direct I/O)** is enabled by default (`fsd.bypassOsCache=yes`); each generated `fsd=` line then gets `openflags=directio` on Windows and `openflags=o_direct` on Linux slaves.

Raw/block profiles use the same pattern on the SD tab: `storage.bypassOsCache=yes` by default and `run.iorate=max` (hidden). SD Threads (`storage.threads` / `sd=,threads=`) is optional and visible in the Profile editor like other SD fields; WD Threads remains on the WD tab. Opening or saving a profile normalizes the fixed defaults automatically.

Use **Explore** in the target picker (Master/Slave Browse dialog or Local Host tab) to navigate into folders and pick existing test paths or files — Refresh alone only lists drive roots and mount points.

User-created profiles are also stored in this directory.
