# CLAUDE.md — cadvisor (cadvisor-rs)

Cross-project rules: `~/src/CLAUDE.md` (build with `sc-build`, never root,
never build on the stormcentral VM). This file is the project context.

## What this is

A Rust reimplementation of google/cadvisor, wire-compatible with **v0.49.2**:
Prometheus `/metrics` and REST `/api/v1.0`–`v1.3`, `/api/v2.0`–`v2.1`, cgroup v2
only, Linux only, with containerd (gRPC) and CRI-O (unix-socket HTTP) metadata
enrichment. Seven crates under `crates/` — see README.md.

## Version

- Current: **0.1.0** (tag `v0.1.0`).
- The version lives in exactly one place: `[workspace.package] version` in the
  root `Cargo.toml` (every crate uses `version.workspace = true`). The binary
  reports it as `cadvisor_version` (`/api/v2.0/version`,
  `cadvisor_version_info`); the Makefile's `package` target reads it from there.

## How it ships

- **stormcos golden (current).** A `service` component in stormcentral's
  component registry, which lives in stormcentral's database
  (stormcentral#185; `stormcentral component export` shows it, `component
  edit cadvisor --set …` changes it; `components/stormcos.toml` is only the
  seed and is not read again). Entry: port 9096, health `/healthz`, argv
  `["--port", "9096", "--listen-ip", "0.0.0.0"]`, golden 32M. stormcentral
  builds it from that entry (stormdbase + the static
  `x86_64-unknown-linux-musl` binary under `stormd` + the entry's config text). Goldens: `cadvisor`
  (system1), `cadvisor-logs` (system1), `cadvisor-data` (data1). Authority for
  the process: `stormcos/docs/goldens.md`. A commit here reaches a node only
  when a golden is built (`stormcentral component build cadvisor`) and a
  release composed.
- **RPM/DEB** via nfpm (`deploy/packaging/`), for non-stormcos hosts.

## Work plan

### Done
- 2026-12-29 — #55 README claims with no run: Performance now from node run
  ad5d544d14; the unrecorded upstream comparison and its SVGs removed; deck
  aligned (#56, closes by the nightly sweep). Verified: sc-build-a97047d30b on
  becb06c (check-stubs, 127 tests, clippy -D warnings); the sweep's patterns
  find 0 claims in both files (were 6 and 4). Docs only, no golden.
- 2026-11-25 — #43 root `has_filesystem` true (as upstream's raw handler);
  v2.0 stats `filesystem` = the sample's v1 list, v2.1 only with exactly one
  filesystem (upstream's conversions). Verified: sc-build-6474a66617 on
  039510f (check-stubs, 127 tests incl. `v2::filesystem_tests` and
  `tests/root_filesystem.rs` on the real binary, clippy -D warnings). Golden
  requested.
- 2026-11-21 — #45 review finding `f2f527c85baf`: `/api/v2.1/machinestats`
  takes each entry's filesystem from its own root sample
  (`MachineFsStats::from_v1`, ms → ns), not from a read at request time.
  #49 was the first cut of the new test (`GoTime` cannot come from
  `serde_json::from_value`; 9b6a695). Verified: sc-build-9a470b218d on
  9b6a695 (check-stubs, `make test` 125 tests incl.
  `machinestats_tests::each_entry_has_its_own_samples_filesystem` and
  `machine_fs_stats_from_v1_converts_ms_to_ns`, clippy -D warnings). No
  golden requested.
- 2026-11-21 — #44 review finding `a9c7ff6db1ab`: `/healthz/collecting`
  (503 when the root sample is stale/absent past 3 × the longest root
  interval); `stats` probe moved to it. Also #46/#48: e776e56 (#42) did not
  compile (`Path::new(&diff_dir)`, 5b5aaee). Verified: sc-build-9f01e7647a on
  5b5aaee (check-stubs, build, tests incl. `collection_health_tests` and
  `api_probes.rs`, clippy -D warnings). Golden b55bb594dfdf is from 5b5aaee.
  The registry `apis` edit + `component build cadvisor --force` went to the
  master by note; live only after they run.
- 2026-11-20 — #40 optional groups `tcp`, `udp`, `sched`, `hugetlb`, `percpu`
  (owner: "We need the metrics") + delimited protobuf on /metrics by `Accept`;
  `-disable_metrics` default = upstream's list; cfs/quota HELP lines. cgroup v2
  has no per-CPU usage (cpu="total" only). Verified: sc-build-faadcbebed on
  30ad25d, 138 tests incl. `tests/optional_groups.rs` (real binary: off by
  default, root tcp listen >= 1, schedstat > 0, protobuf = text families),
  clippy clean (#41 was the clippy lint, closed by that run). Golden
  73c62c5d231f requested. Golden argv `--enable_metrics …` sent to the master
  (note + `wait-owner --action`: edit, then `component build cadvisor
  --force`). Next, once done: `shipped` with proof
  `get:http://{node}:9096/metrics ~ container_network_tcp_usage_total`.
- 2026-11-19 — #38 stub sweep (README line on unbuilt metric groups and
  protobuf). `-enable_metrics` takes only the 7 rendered groups;
  `-disable_metrics` takes any upstream name; unknown names refused at startup
  (3927b4c). `deploy/check-stubs.sh` added, run by `make test`. Verified:
  sc-build-dac2685841 (check-stubs, build, test, clippy -D warnings, real
  binary refuses `-enable_metrics=cpu,tcp` and `-disable_metrics=bogus`). Gap
  filed as #40 (P3, proposed).
  #39 (the same sweep, `cadvisor-model/src/lib.rs` doc comment) was fixed by
  the same commit and closed with it.
- 2026-11-13 — #12 test containers (short, medium, long) per stormcentral
  `docs/test-standard.md`, all passing on nodes. long: ad5d544d14 (777fc33,
  pvetest1) 456 pass / 0 fail / 1 skip over 454 waves, RSS 63–66 MB, 13–14
  fds, scrape ≤ 9 ms. short 10/10 (pvetest1, C2NR0Q2, server7), medium 17/17
  (pvetest2, server8). History below (the in-progress log, kept for context).
  2026-09-27 — #12 test containers per stormcentral `docs/test-standard.md`.
    Layout follows stormlb's `test/`: own cargo workspace `test/`, static musl
    `/test <suite>` in a scratch image (`test/Containerfile`, `test/build.sh`),
    metadata + reference Job in `test/cadvisor-test.yaml`.
    Facts the design rests on (checked 2026-09-27):
    - stormcentral's runner (`src/testruns.rs`) builds its own Job: SA
      `storm-test` with `*` on the run namespace only, no hostNetwork, no
      cluster-scoped read, image not passed in env → suites read their own pod
      (`HOSTNAME`) for the image and size waves from cadvisor's
      `/api/v2.0/machine`, not from `nodes`.
    - cadvisor on a node: `STORM_NODE:9096` (`--listen-ip 0.0.0.0`).
    - stormpump names pod cgroups `/stormpump/w<tag>-<n>` (opaque), so a
      workload pod is found through cadvisor itself: containers created since the
      pod started (`/api/v2.0/spec?recursive=true`) whose `/api/v2.0/ps` shows
      `/test workload <run id> …`.
    - `ps` lists only a cgroup's own `cgroup.procs`, not descendants.
    Suites: short = health, version, machine, /metrics, housekeeping, a workload
    pod appears with its CPU/memory and disappears after delete. medium = every
    endpoint and error contract, events (create/delete, stream), OOM (skip if the
    runtime applies no limit), accuracy vs a known load, many pods, concurrent
    scrapes. long = waves of workload pods sized from the machine, measuring
    discovery latency, scrape time, cadvisor RSS/fds and leftover containers.
    Status (2026-09-27): all of `test/` pushed (55babdc…18234cb). Via
    sc-build: 20 unit tests + harness (short and medium against the real
    binary, pod tests skipped) pass; `test/build.sh --locked` → 3.9 MB
    static-pie; rootless podman build of test/Containerfile OK; image runs
    `workload` (0), no env (2), short vs a real cadvisor (0). The harness found
    #14 (duplicate series in /metrics), fixed in f083ba2 (#14 closed).
    Strict sc-build on 991ce54: 87 tests pass. Golden golden-cadvisor-cc73674e1ff2
    built with the #14 fix (release request stormcos#110).
    **Blocked (2026-09-27):** the on-node run. `stormcentral test run cadvisor
    short --tag C2NR0Q2` (run 1739abfdc4) built and pushed the image, then
    errored: stormcentral#56 (`@@RESULT` shell quoting), and the node's
    sbregistry could not seal the golden (401 from stormblock:
    stormblock-registry#40). Next, once both are fixed: run short, then medium,
    fix what they find, close #12.
    Re-checked 2026-09-27 15:08 UTC: stormcentral#56 fixed in stormcentral
    commit 15:07 (issue still open, deploy unconfirmed). Run 43e9193e15 (short,
    0900b1e) got past power-on and apiserver wait, then C2NR0Q2's sbregistry
    refused connections on :5100. Other sessions' runs on C2NR0Q2 are failing
    its /readyz. C2NR0Q2 is the only test machine. Nothing to change in cadvisor;
    re-run once C2NR0Q2 is healthy.
    2026-10-10: C2NR0Q2 passes other components' runs again (rustkube-node,
    stormblock short). Now: `stormcentral test run cadvisor short --tag
    C2NR0Q2`, then medium; fix what they find; close #12. No
    `test/requires.toml` needed (no privileges or cluster reads); no
    `cadvisor-test` repo yet (stormcentral #601), so `test/` here runs.
    **First node run, 80a8f63e07 (short, afb46a0, C2NR0Q2): 6 pass, 2 fail.**
    It got past build, push and Job start. health, stormd-supervises, version,
    machine, housekeeping and cleanup pass. `metrics` (no
    `container_cpu_usage_seconds_total{id="/"}`) and `workload-discovered`
    fail, for one cause: stormpump gives cadvisor's container a fresh sysfs
    with an empty `/sys/fs/cgroup` (no cgroup2 bind in its boot.d unit,
    stormcos `deploy/build-goldens.sh` `spec cadvisor`). So cadvisor saw only
    `/`, with zero CPU. Filed **stormcos#520** (bind host /sys/fs/cgroup ro,
    as stormdrive binds /sys). Here, c2e3c26: cadvisor refuses to start
    without `cgroup.controllers` (upstream exits too). **No golden from
    c2e3c26 until stormcos#520 ships** (said so on #520), or cadvisor would
    stay down on nodes. #12 proposed `--after stormcos#520`; then re-run
    short, then medium.
    **2026-11-07: short passes on nodes** at 1f5c50a, 10/10 (pod tests
    included) on pvetest1 (1b61043e4d), C2NR0Q2 (445f6b0db6) and server7
    (1782a7b0ad); stormcos#520 shipped (golden-stormpump-4227eda0d330). Runs go
    to a pve machine first now (stormcentral#791).
    **medium passes**, 17/17 at 65c5309, on pvetest2 (ddf1d9f080) and server8
    (a17e84f7f5): endpoints, error contract, events, OOM, accuracy,
    many-containers, stormd steady. C2NR0Q2 was skipped (the pve run had not
    finished yet). **long** (480 min budget) runs only on a pve VM in the night
    window (22:00–07:00 America/Chicago). Run 9bbdca4d90 is queued on
    pvetest2, and #12 is proposed `--night` to check it. Next: `stormcentral
    test show 9bbdca4d90`; if it passes, close #12; if it fails, fix it.
    **2026-11-10: long 9bbdca4d90 failed, 306 waves, for two suite bugs**
    (cadvisor itself steady: RSS 60–62 MB, 13 fds, scrape ≤ 8 ms). The hold
    scraped /metrics at once, before the new cgroup had any CPU usage (no
    `container_cpu_usage_seconds_total` at 0, as upstream). Residue was counted
    against a count taken before wave 1, so one lasting container read as 1 in
    every wave. Fixed in `test/src/long.rs` (f6885bb): pause before each
    scrape, residue = new since the wave minus the wave's ancestors, names
    logged. sc-build on 777fc33 passed (sc-build-ac02007a9f; #37 was my
    doubled `--locked`, closed). Re-run **49313779b0** (long, 777fc33,
    pvetest2) queued; #12 proposed `--night`. Next: `stormcentral test show
    49313779b0`; close #12 if it passes.
    **2026-11-11: 49313779b0 did not start.** stormcentral restarted while it
    waited for pvetest2. When it re-queued, 418 min were left in the window and
    it needs 480 (filed stormcentral#1356). It is still queued for the next
    window. Nothing to change in cadvisor; #12 proposed `--after
    stormcentral#1356` (an item in progress cannot be re-proposed `--night`).
    **2026-11-11 18:20 UTC:** stormcentral#1356 is fixed (dc06b0e; a restart
    keeps the night, and long night runs go first). 49313779b0 is still queued
    for tonight. There is no way to park an item until a run ends, so I filed
    stormcentral#1357 (`--after-run`). #12 is proposed `--after
    stormcentral#1357`, and the master is asked to retry it once the run
    reports. Next: `stormcentral test show 49313779b0`; close #12 if it passed.
    **2026-11-11 18:35 UTC:** #1357 closed (f742280), but the deployed
    stormcentral is 735dbaa with no image of f742280, so `--after-run` is
    refused (400) and the item can't be held on the run. Master asked (note)
    to hold #12 `--after-run 49313779b0` once it installs. Run still queued.
    **2026-11-12: 49313779b0 errored without starting.** The pod sat Pending
    all night: pvetest2's kubelet hit `No space left on device` on the
    `results` emptyDir (FailedMount ×2866). That is a machine fault, filed as
    stormcentral#1366 (pvetest2's disk, and the runner should fail fast on it).
    Re-queued as **ad5d544d14** (long, 777fc33, pvetest1). Next:
    `stormcentral test show ad5d544d14`; close #12 if it passes.
- 2026-11-13 — #25 API health declarations (stormcentral#596): `stats`
  (`/api/v2.0/stats?count=1`, 100/1000 ms, 10 s) and `metrics` (`/metrics`,
  200/2000 ms, 10 s), with no restart and no token_file until stormcos#143.
  README "How it ships" has the table. `tests/api_probes.rs` runs the real
  binary on both paths. sc-build on bdb8b47 (sc-build-685cd6a636) passed,
  clippy clean. The registry is the owner's setting, so the `component edit`
  went to the master by note. Shipped with a proof on the node's health
  snapshot.
  **Reopened 2026-11-13 by the proof** (pvetest2, release 12.81-flowsdn):
  the snapshot has no cadvisor rows. `component export` shows no `apis` on
  cadvisor (and on no other component): the master never ran the edit. No
  code change. The commands (edit, then `component build cadvisor --force`,
  since a registry-only change has no new commit) went back by note and
  `wait-owner --action`. Next, once they have run: re-ship with the same proof.
  **2026-11-19:** the master ran the edit (export shows both `apis`). Golden
  build 4346a1920288 (ab0d15b) requested after it; re-shipped with the same
  proof (`--commit ab0d15b`). Closes when a test machine shows it.
- 2026-11-07 — #29 `machine_nic_mtu_bytes` / `machine_nic_speed_mbps` per
  machine-info NIC (labels device, mac + machine labels; beyond v0.49.2;
  refresh with machine info). Verified: `sc-build` on 32b167d
  (sc-build-7f164d2abd): 96 tests incl. `each_nic_gets_an_mtu_and_a_speed`,
  clippy clean, and the real binary's /metrics showed eth0 MTU 1500 (= `ip
  link`). Shipped with a /metrics proof; stormcos#637 adds METRICS.md.
- 2026-11-07 — #15 per-VM stats: identity comes from #3's reader (`kind: vm`
  records; test `a_vm_record_names_its_vmi`, f7b3b08; sc-build
  sc-build-cc5d357416: 95 tests, clippy clean). Disk via #18. Network needs
  rustkube-node#88 / stormvm#16. Asked the owner (wait-owner) whether to
  close: stormconsole graphs VMs from stormvm#48 now. Recommended: close.
- 2026-11-07 — #27 auth by TokenReview + SubjectAccessReview (owner's (A) on
  stormcos#143): `crates/cadvisor/src/review.rs` + `secure::require_auth`.
  `--auth-mode review`, `--kube-apiserver`, `--kube-ca-file`,
  `--kube-token-file`, `--kube-node-name` (default hostname); SAR `get
  nodes/<node>/metrics`; 401/403/503; 30 s cache; `--bearer-token-file`
  still accepted. Verified: `sc-build` on b837b78 (sc-build-25f96a9016): 94
  workspace tests incl. 6 `review::tests` and `tests/review_auth.rs` (real
  binary vs a fake apiserver), clippy clean. Not on in the golden until
  stormcos#143 sets the argv, SA token and RBAC.
- 2026-11-18 — #3 closed, verified live: on pvetest1 and pvetest2 (12.95,
  stormcos#391's `/hostrun`), `/api/v1.3/subcontainers/` labels 10/10
  Running scheduled pod containers from the apiserver's pod list, none
  extra. The 38 stormd node-service mirror pods per node have no kubelet
  record (rustkube-node#407 filed). No code change; no golden.
- 2026-11-07 — #3 stormpump pod identity: `cadvisor-runtime/src/workload.rs`
  reads the kubelet's `/run/rustkube/workloads/<basename>.json`
  (rustkube-node#84, shipped in golden 0fc1a74fff24) as the first link of the
  factory chain; late records are re-checked (30s per tick, then per minute).
  Flag `-workload_identity_dir` (default `/run/…`, then `/hostrun/…`, so no
  registry argv change is needed). Verified: `sc-build` on f3d7d6d (build VM
  sc-build-f8281b81b4): 86 workspace + 22 `test/` tests pass, clippy
  `--all-targets` clean in both (pre-existing lints fixed: #24, #31–#33).
  Golden build ca3b53d1b1a6 requested. Live on nodes only once stormcos#391
  mounts the host's `/run` at `/hostrun` in cadvisor's container; #3 is
  proposed `--after stormcos#391` (commented there), not closed.
- 2026-10-06 — #5 must-gather collector: `gather/cadvisor/status.sh` in
  stormcos_qa (391cf16; README row + CHANGELOG there). Verified with sc-build:
  built binary on :19396, collector fetched at 391cf16, `QA_SSH='sh -c'` →
  exit 0, 397 lines, all 14 sections (version, 5419 container_* series,
  containers, /sys/block); unreachable stormd reported, not fatal. QA tests
  stay in `test/` (#12). #5 closed.
- 2026-10-06 — #10 `-env_metadata_whitelist`: containerd OCI `process.env` →
  prefix-filtered `spec.envs` → `container_env_*` (only with
  store_container_labels, as upstream). CRI-O none (no env in its inspect).
  `sc-build` on 78857db: 81 tests pass (new: `env_whitelist_is_a_prefix_match`,
  `oci_env`, `env_labels_follow_store_container_labels`). Not seen against a
  live containerd. #10 closed; golden golden-cadvisor-a6e1ff94c96c (stormcos#331).
- 2026-10-06 — #20 docs: argv/port/recipe come from stormcentral's registry
  database (stormcentral#185), not `components/stormcos.toml`. Service goldens
  are built by stormcentral, not `build-goldens.sh`. Values checked with
  `stormcentral component export` (9096, /healthz, `--port 9096 --listen-ip
  0.0.0.0`, 32M, the three goldens). `sc-build` on 4611a0f: workspace 78 +
  `test/` 22 tests pass. #20 closed.
- 2026-10-06 — #11 Makefile: the remote `root@dev` targets and the `fixtures`
  stub are gone. `package` builds locally and finds the binary through `cargo
  metadata` (sc-build's target dir is not ./target; that was #21).
  `conformance` runs both diff scripts. Verified: `sc-build 'make package'` on
  4d394f9 → `cadvisor-rs-0.1.0-1.x86_64.rpm` + `cadvisor-rs_0.1.0_amd64.deb`,
  each with /usr/bin/cadvisor, the unit and /etc/cadvisor/cadvisor. `cargo
  build --locked && cargo test --locked` passed on 3e64158 (78 tests; the
  later commit touches only the Makefile). #11 and #21 closed; golden requested.
- 2026-10-06 — #18 machine info refresh: `-update_machine_info_interval` (5m,
  alias kebab) re-reads `MachineInfo`, and the disk map is re-scanned once per
  new unmapped `io.stat` major:minor (`Manager::note_disks`). Verified with
  `sc-build 'cargo build --locked && cargo test --locked'` on 500d809: exit 0,
  78 tests passed. This includes `machine::tests::disk_map_sees_devices_added_later`
  (fixture /sys/block) and `disk_tests::unknown_disks_lists_only_unmapped`.
  Not yet seen on a node with a hot-attached volume. #18 closed; golden
  golden-cadvisor-5d0f953b1af8 (stormcos#331; #9 was golden-cadvisor-fd886e5a8788).
- 2026-10-06 — #15 picked up and checked: VM hypervisor cgroups are
  discovered (raw: CPU, memory, io.stat) but get no labels. The labels are
  blocked on rustkube-node#84 (open, no shape). Disk also needs #18 here.
  Network needs stormvm#16 (SLIRP today: no tap, no netns, nothing to measure).
  Commented; item proposed `--after rustkube-node#84`. No code change.
- 2026-10-06 — #9 upstream flag names: every flag's `long` is upstream's
  (`listen_ip`, …; `containerd-namespace` as upstream), the other spelling an
  `alias` (golden's `--listen-ip` keeps working); bare Go bools mean true.
  Verified with `sc-build 'cargo build --locked && cargo test --locked && cargo
  run -q -p cadvisor -- --help && cargo run -q -p cadvisor -- -listen_ip
  127.0.0.1 -port 0 -housekeeping_interval 10s -store_container_labels
  --version'` on e63f9cd: exit 0 (`--help` lists underscore names; the
  upstream argv parses). #9 closed; golden requested.
- 2026-10-06 — #3 picked up and re-checked: discovery, cgroup v2 stats and
  the containerd/CRI-O labels are done; the only remaining work (identity for
  stormpump pods) is blocked on rustkube-node#84, still open with no shape
  chosen and no commits (checked rustkube-node's last 40 commits). Item
  proposed `--after rustkube-node#84`; no code change, no golden.
- 2026-09-28 — docs refresh since 2026-09-18, third pass: README (machine
  info read once, #18; #12 node-run status; suites plain HTTP), deck issue
  table (#4 done, #18, #19), this file. New issue: #19.
- 2026-09-28 — issue validation pass: #4 closed (strict `sc-build` `--locked` on d5e94bd: 72 tests pass incl. `tls_auth.rs`; enabling it in the golden is stormcos#143). #3, #5, #9, #10, #11 re-checked against the code, still real (commented). #6, #7, #8 were already closed. No golden requested yet for the #4 code (still due: `stormcentral component build cadvisor`).
- 2026-09-27 — docs refresh since 2026-09-18, second pass (after #4):
  README metric groups (`oom_event`), stale comments in `main.rs`,
  `secure.rs`, `cadvisor.example`; presentation/CLAUDE.md issue tables. Every
  docs-vs-code gap found is already an issue (#3, #4, #9, #10, #11); none new.
- 2026-09-26 — #8 presentation: `docs/presentation.md`, 11-slide Marp deck
  (linked from README). Rendered with `marp-cli` under `sc-build` (exit 0);
  64 tests pass. Relationship slide follows `stormcentral/config/stormcentral.toml`
  (only `stormcos → cadvisor`); runtime neighbours (stormd, stormpump, stormlb,
  containerd/CRI-O) shown separately with their sources.
- 2026-09-26 — #7 docs rewritten from the code (README, CLAUDE.md,
  CHANGELOG.md, module comments); also covers #6 (golden shipping documented,
  linking `stormcos/docs/goldens.md` — the `stormpump/docs/goldens.md` path
  named in #6 does not exist). Verified with `sc-build 'cargo build && cargo
  test && cargo run -q -p cadvisor -- --help'` on ccf57ba: exit 0, 64 tests
  passed, 0 failed; `--help` lists the same 15 flags with the same defaults as
  the README table. Gaps filed as #9, #10, #11 (and #4 already open).

### In progress
- 2026-12-29 — #56 deck claims: numbers replaced in becb06c (#55); slide-fit
  check added. Next: `sc-build deploy/check-slides.sh`, fix overflow, close.
- 2026-11-25 — #19 suites over https + bearer (the golden runs TLS +
  review auth since stormcos#143): `CadAuth` in `test/src/env.rs` (SA token
  and `ca.crt` by default; `CADVISOR_TEST_SCHEME`/`_CA`/`_TOKEN_FILE`),
  `Cad::new(&Env)`, 401/403 explained, medium `auth` test; harness runs the
  real binary with an openssl CA + `--bearer-token-file` (https short+medium,
  http short, no bearer, wrong CA). Code 939adc0, sc-build
  20261126-012124-939adc0e submitted. A node run also needs the run's SA
  bound to `stormcos:node-metrics`; requires.toml refuses subresources, so
  filed stormcentral#1786. Next: once it ships, declare its key in
  `test/requires.toml`, run short + medium on a node, close #19.
- 2026-11-20 — #42 review findings in manager.rs: `0cfda650cfd7` mount table
  re-read with machine info (shared `Arc<FsService>` snapshot);
  `de041f31067b` containerd reconnect (success cached only), NotFound
  retried, raw runtime handles re-enriched by housekeeping. Tests in
  `manager::refresh_tests` (fake CRI-O socket). Root `has_filesystem` is
  forced false by add_container (pre-existing; filed as #43).

### Known gaps (code does not do what upstream/docs imply) — tracked as issues
- TLS / bearer auth (#4) and TokenReview auth (#27) are off unless flags are
  set; the stormcos golden sets TLS + `--auth-mode review` since stormcos#143
  (registry argv, golden-cadvisor-eeeac97e921e).
- Mirror pods of stormd node services stay `id`-only until rustkube-node#407
  (the kubelet writes no workload record for them).
- #19 the test Job's SA has no `get nodes/metrics`, so node runs get 403
  past the health paths until stormcentral#1786 (the https + token side is
  done, 939adc0).
- The version is still 0.1.0: the #14 fix is in golden cc73674e1ff2 without a
  release tag.

### Open issues (validated 2026-11-14; priorities set in stormcentral)
- #25 P0 API health probes: registry edit applied, golden 4346a1920288
  requested, shipped with the health-snapshot proof (closes on a node).
- #34 P3 nested `/stormpump/pods/<qos>/w…` cgroups: docs now say so; no test yet.
- #35 review auth on a joined worker (stormcos#143); #30 P3 fs counters on `/`;
  #36 P3 rustls 0.23.46 bump; #28/#23 are docs issues this pass answers.
- #16 P3 Decide: bare `pod`/`namespace` labels (beyond upstream) — owner's call.
- #15 P2 per-VM stats: cadvisor side done; needs-owner (close, or keep for a
  guest-matched proof). Network: rustkube-node#88 / stormvm#16.
- #19 P2 test suites over https + token: code done (939adc0); node runs wait
  on stormcentral#1786 (a requires.toml grant of `nodes/metrics`).
- #40 P2 built (sc-build-faadcbebed); code in golden 4c3b0f84b2c5 (9976026).
  2026-11-23: registry argv (now TLS + review auth, stormcos#143) still has no
  `--enable_metrics`, so nodes expose none of the groups. A session can't
  make the edit (refused here; `wait-owner --action` → 409 "session work"
  from #1680). Note to the master with the exact `component edit` + `build
  --force`; owner told. Then `shipped` with a /metrics proof (needs a token).
  2026-11-24: re-checked: export still has no `--enable_metrics`; the
  session's `component edit` was refused again (Claude Code permission).
  Nothing left in the code; waiting on the owner's registry edit + `build
  --force`. No new commit, so no `component build` request.
  2026-11-24 later: the master applied the argv edit (export shows
  `--enable_metrics cpu,…,hugetlb`); its build follows the release wave and
  the node check (/metrics ~ container_network_tcp_usage_total) is the
  master's. Off this session's hands.
  2026-11-25: images at aee8669 (4ea19e9402d6, 041c7fa8242a) were built
  after the edit. A `shipped` proof cannot show it: `get:` sends no bearer
  (401 under review auth) and `api:`'s node proxy reaches only the kubelet.
  Commented on stormcentral#1444; #40 proposed `--after stormcentral#1444`,
  then ship with `get:https://{node}:9096/metrics ~
  container_network_tcp_usage_total`.
  2026-11-25 later: stormcentral#1444 closed (66dc530, 85b3c52: a `get:`
  proof on the install's own node sends a `storm-proof-reader` bearer).
  `shipped --commit aee8669` with proof `get:https://{node}:9096/metrics ~
  container_network_tcp_usage_total`; the checker closes #40 when it holds
  (or reopens it with what it saw). No code change, no new build request.
- #22 P3 v0.49.2 conformance diff not re-run since 2026-07-16 (nothing runs it).

