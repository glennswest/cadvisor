# Changelog

## [Unreleased]

### 2026-12-29
- **chore:** #56: `deploy/check-slides.sh` and `deploy/slide-fit.mjs` (copied from stormcentral, #77) render the deck and fail if a slide overflows the 16:9 frame.
- **docs:** #55 (and the same table in the deck, #56): README claims name the run behind them. The 2026-07-16 side-by-side with upstream (memory, scrape, CPU, binary size) had no recorded run, so it is gone, with its two charts (`docs/perf-*.svg`). Performance now gives the `long` node run ad5d544d14's own numbers. The Linux / cgroup v2 requirement names its test and build; the statement about running on another OS is out, because no run covers it. Also removed: a README paragraph saying the suites talk plain HTTP (they use https and a bearer since 939adc0, #19).

### 2026-11-25
- **fix:** #19: the test suites reach cadvisor as the golden serves it since stormcos#143: https, the certificate verified against the Job's ServiceAccount `ca.crt` (the node CA), and the ServiceAccount token as the bearer. `CADVISOR_TEST_SCHEME`, `CADVISOR_TEST_CA` and `CADVISOR_TEST_TOKEN_FILE` (`none` for no bearer) override them, and a bad value is a could-not-run that names it. A `401` or `403` fails with the reason: no bearer, a bearer cadvisor refuses, or a ServiceAccount without `get nodes/metrics`. The event stream sends the bearer too. A TLS failure prints its cause. New medium test `auth`: with a bearer, an anonymous `/metrics` and REST call answer `401` and the health paths `200`. The harness runs the real binary with TLS and `--bearer-token-file`: short and medium over https, short over plain http, short with no bearer, and a certificate from another CA. A node run also needs the run's ServiceAccount bound to `stormcos:node-metrics`, which `test/requires.toml` cannot grant yet (stormcentral#1786). `test/cadvisor-test.yaml` shows the binding for a run by hand.

### 2026-11-24
- **fix:** #43: the root container `/` reports `has_filesystem: true` again on `/api/v1.x` and `/api/v2.0/spec`, as upstream's raw handler for the root cgroup. `add_container` overwrote `build_spec`'s `true` with "has a writable layer". With it, `/api/v2.0/stats` for `/` carries the root sample's partitions in `filesystem`, and v2.0 `filesystem` is now the sample's v1 list for every container with a filesystem (upstream's `DeprecatedStatsFromV1`; it was always empty). v2.1 `filesystem` follows upstream's `ContainerStatsFromV1`: present only for a container with exactly one filesystem (it was `{}` otherwise), with the root's inode usage from the sample. `/metrics` and v1 stats are unchanged. Tests: `filesystem_tests::one_filesystem_gets_the_section_and_more_leave_it_out`, `tests/root_filesystem.rs` (real binary).

### 2026-11-21
- **fix:** #45 `f2f527c85baf`: each `/api/v2.1/machinestats` entry's `filesystem` now comes from that root sample's own filesystem snapshot (durations ms → ns), as upstream's `MachineStatsFromV1`. Before, all ten entries carried the same values read at request time, so rates over the history were 0 then jumped. Tests: `machinestats_tests::each_entry_has_its_own_samples_filesystem`, `machine_fs_stats_from_v1_converts_ms_to_ns` (the first cut of the former failed on the build VM, #49).
- **fix:** build: `Path::new(&diff_dir)` in housekeeping's writable-layer refresh; e776e56 (#42) passed a `String` and did not compile (#46, #48).

### 2026-11-20
- **fix:** #44 `a9c7ff6db1ab`: new `/healthz/collecting` answers `503` once the root container's newest housekeeping sample is older than 3 × the longest root housekeeping interval (180 s by default), or there is none that long after start; `200` otherwise. The `stats` API health probe now points at it: `/api/v2.0/stats?count=1` and `/metrics` kept answering 200 with the last stored sample after housekeeping stopped. Tests: `collection_health_tests` (root reads made to fail → `stale`, then `ok`), `api_probes.rs` on the real binary. Registry `apis` edit sent to the master.
- **fix:** #42 `0cfda650cfd7`: the mount table is re-read with machine info every `-update_machine_info_interval`, so a filesystem mounted or unmounted after startup shows up in (or leaves) machine info, root filesystem stats, `/api/v2.0/storage` and `/api/v2.1/machinestats`.
- **fix:** #42 `de041f31067b`: a failed containerd connection is no longer kept for good (retried after 10 s); a containerd NotFound is retried like CRI-O's; a runtime container added without runtime metadata is retried by housekeeping until the runtime answers.
- **fix:** `families::family` moved above its test module (clippy `items_after_test_module`, #41).
- **feat:** optional metric groups `tcp`, `udp`, `sched` and `hugetlb` (#40; the owner asked for them in ironprom and the console). `container_network_{tcp,tcp6}_usage_total` by `tcp_state` and `container_network_{udp,udp6}_usage_total` by `udp_state` from `/proc/<pid>/net/*`; `container_cpu_schedstat_*` from `/proc/<pid>/schedstat` over the cgroup tree, keeping the time of exited processes; `container_hugetlb_*` by `pagesize` from `hugetlb.<size>.{current,events}`. Each is read only while its group is on. `-disable_metrics` now defaults to upstream v0.49.2's list, so they are off unless enabled, and a `-disable_metrics` list replaces the default, as upstream.
- **feat:** `percpu` is a group: on (the default) `cpu="total"` appears once usage is above 0; off, for every container from the first sample, as upstream. cgroup v2 has no per-CPU usage, so there is no `cpu="cpuNN"` series either way.
- **feat:** `/metrics` serves delimited `io.prometheus.client.MetricFamily` protobuf when `Accept` prefers it (Prometheus and ironprom ask for it first), with expfmt's `Content-Type`. Text is unchanged.
- **fix:** `container_cpu_cfs_periods_total`, `container_cpu_cfs_throttled_periods_total`, `container_cpu_cfs_throttled_seconds_total` and `container_spec_cpu_quota` were collected but never rendered (missing from the family table). They now appear for containers with a CPU quota, as upstream. A test fails if a pushed family is missing from the table.

### 2026-11-19
- **chore:** #25 re-shipped. The master applied the registry `apis` (`stats`, `metrics`) on 2026-11-20 UTC; `component export` shows both. Golden build 4346a1920288 (cadvisor@ab0d15b) is the first built with them, so its stormd config probes both APIs. Same proof as before: the node's API health snapshot lists cadvisor's `stats`. No code change.
- **fix:** metric-group flags no longer accept groups that render nothing (#38, stub sweep). `-enable_metrics` takes only the groups `/metrics` renders (`cpu`, `cpuLoad`, `memory`, `disk`, `diskIO`, `network`, `oom_event`). `-disable_metrics` takes any upstream v0.49.2 group name, because a group cadvisor-rs does not render is off already. A name upstream does not know is refused by both flags, as upstream refuses it. Both are checked at startup. Before this, `-enable_metrics=tcp` was accepted and emitted nothing. Tests: `metric_groups_disable_and_enable`, `metric_groups_refuse_unknown_and_unbuilt`.
- **docs:** The README line on unbuilt groups and protobuf is gone. The metric-group rules are under Flags; the presentation and the module docs are updated too (`cadvisor-model` doc: JSON only, `accelerators` always served empty; closes #39). The unbuilt groups and protobuf exposition are filed as a `gap` issue.
- **chore:** `deploy/check-stubs.sh` (copied from stormcentral, #1455) runs in `make test`; README lists it under sc-build.

### 2026-11-18
- **chore:** #3 verified live and closed. On pvetest1 and pvetest2 (release 12.95, stormcos#391's `/hostrun` mount), `/api/v1.3/subcontainers/` labels every Running scheduled pod container the apiserver lists (10 of 10 on each node, none extra) with `io.kubernetes.pod.{namespace,name}` and `io.kubernetes.container.name`, and `/metrics` carries `container_label_io_kubernetes_pod_name`. The 38 mirror pods of stormd node services per node get no kubelet record, so they stay `id`-only. That is filed as rustkube-node#407. README and the presentation are updated.

### 2026-11-14
- **docs:** refresh from the code since 2026-11-07: README `long` suite row (pause before each scrape, residue per wave) and the nested `/stormpump/pods/<qos>/w<tag>-<n>` cgroup path (#34), test status date, presentation issue table (#25, #34, #35), CLAUDE.md open issues. No docs promise anything the code lacks that is not already an issue.

### 2026-11-13
- **docs:** #25 reopened by its proof. The snapshot on pvetest2 (release 12.81-flowsdn) had no cadvisor `stats` row, because the registry entry still has no `apis`: the `component edit` was never run. README now gives the rebuild step too (`component build cadvisor --force`, since a registry-only change has no new commit). The two commands are back with the owner and master as an action card.
- **feat(ship):** API health declarations for stormd (#25, stormcentral#596): `stats` (`/api/v2.0/stats?count=1`, the root container's newest sample, read under the manager's locks) and `metrics` (`/metrics`). Both are cheap real reads, not `/healthz`. The registry is the owner's setting, so the `component edit … --set apis=…` command went to the master. Test: `tests/api_probes.rs` runs the real binary against both paths and checks a p50 under 100 ms.
- **docs:** README "How it ships": the API health probes table and the registry command.
- **chore(test):** #12 done: `long` passed at 777fc33 on pvetest1 (run ad5d544d14): 454 waves, 456 pass, 0 fail, 1 skip (`vm-waves`, stormvm's suite). cadvisor stayed steady throughout: RSS 63–66 MB, 13–14 fds, scrape ≤ 9 ms, discovery ≤ 1.5 s, drain ~503 ms, and `trend` found no slowdown or growing residue. README "Tests on a node", presentation issue table, CLAUDE.md.

### 2026-11-12
- **chore(test):** `long` (#12) re-run 49313779b0 never started. pvetest2's kubelet hit ENOSPC creating the pod's emptyDir, and the pod stayed Pending all night. Filed as stormcentral#1366 (machine fault, not cadvisor). Re-queued as ad5d544d14 on pvetest1.

### 2026-11-10
- **fix(test):** `long` (#12): the first night run (9bbdca4d90, pvetest2, 65c5309) failed all 306 waves for two suite bugs, not cadvisor ones. (1) The hold scraped `/metrics` the moment the wave's pods were found. A cgroup that has used no CPU yet has no `container_cpu_usage_seconds_total` (upstream emits none at usage 0), so the first scrape always missed one. Each of the six scrapes now comes after a 10 s pause. (2) Residue was counted against a container count taken once before wave 1, so one container that appeared and stayed read as "1 left over" in every wave. It is now the containers new since the wave began, minus ancestors of the wave's own containers (a QoS parent such as `/stormpump/pods/besteffort`). The first five are named in the wave's record (`residue_names`). Test: `residue_is_what_the_wave_left_not_its_parents`. The same run showed cadvisor steady across 306 waves: RSS 60–62 MB, 13 fds, discovery ≤ 17 ms, scrape ≤ 8 ms, drain ~503 ms.

### 2026-11-07
- **docs:** stale statements removed (#28, #23): dev is retired (builds are sc-build VMs), the ingress route is gone, stormcos#520 and rustkube-node#84 are closed, #15's blockers updated.
- **feat:** `machine_nic_mtu_bytes` and `machine_nic_speed_mbps` gauges, one per device in machine info's `network_devices`, labelled `device`, `mac` and the machine labels (#29, stormcos#637). Beyond v0.49.2. They refresh with machine info (`-update_machine_info_interval`), so a later MTU change shows. Test: `each_nic_gets_an_mtu_and_a_speed`.
- **docs:** README metrics section: the two NIC families.
- **test:** a VM's workload record (`kind: vm`, #15) gives the hypervisor's cgroup the VMI's namespace and name, its `vm-<uid>` id and the `kubevirt.io/*` labels, with no network off the pod network (`a_vm_record_names_its_vmi`).
- **docs:** README: how a VM is reported (#15).
- **feat:** bearer auth by TokenReview + SubjectAccessReview (#27, the owner's decision (A) on stormcos#143). With `--auth-mode review`, a caller's own ServiceAccount token is reviewed against `--kube-apiserver`, checked against `--kube-ca-file` (required with https). cadvisor calls the reviews with its own token from `--kube-token-file`; both files are re-read when replaced. The permission asked is `get` on `nodes/metrics` for `--kube-node-name` (default: the hostname), as upstream's kubelet authorises `/metrics/cadvisor`. Results: `401` for an unknown token, `403` without the permission, `503` when the apiserver can't answer. Outcomes are cached 30 s per token and verb; errors are not. `--bearer-token-file` stays as an extra accepted list, and the health paths stay open. Tests: `review.rs` unit tests (a fake apiserver over http and over https with a CA) and `tests/review_auth.rs` (the real binary).
- **docs:** README TLS and auth section and flag table, presentation, `secure.rs` module comment.
- **feat:** stormpump pods get identity (#3). New metadata source beside containerd and CRI-O: the kubelet's workload records, `/run/rustkube/workloads/<cgroup basename>.json` (rustkube-node#84). A cgroup whose record names it gets `image`, the CRI labels (`io.kubernetes.pod.{name,namespace,uid}`, `io.kubernetes.container.name`, so `container_label_*` and rustkube's `metrics.k8s.io`), the container id as alias, namespace tag `stormpump`, the init pid, and network stats for the pod sandbox (`reports_network`). A cgroup seen before its record is re-checked every housekeeping tick for 30s, then once a minute. New flag `-workload_identity_dir` (default: `/run/rustkube/workloads`, then `/hostrun/rustkube/workloads` for the stormcos container once stormcos#391 mounts the host's `/run`). Tests: record → metadata, sandbox network, cgroup must match, missing directory.
- **docs:** README runtime metadata and flag table, presentation, CLAUDE.md work plan.
- **docs:** #12 node status: `short` passes 10/10 on pvetest1, C2NR0Q2 and server7 (1f5c50a), and `medium` passes 17/17 on pvetest2 and server8 (65c5309). `long` is queued for the night window on pvetest2 (run 9bbdca4d90). README "Tests on a node", presentation issue table, CLAUDE.md.
- **fix:** clippy `-D warnings` is clean (#31, #32): unread CRI-O inspect fields (`annotations`, `ip_address`, `ip_addresses`) dropped; nested `if`s collapsed into let chains (`whitelisted_env`, manager housekeeping and sampling); the unused `family_group` in `cadvisor-metrics` removed (groups are checked inline); `derived_stats` (v2) collapsed and the exposition float formatter uses `Range::contains` (#33).

### 2026-10-10
- **fix:** cadvisor refuses to start when its cgroup root (`/sys/fs/cgroup`) is not a cgroup v2 mount (no `cgroup.controllers`), as upstream exits when its raw factory cannot register (#12). Before, it served a `/` with zero CPU and no subcontainers, which is what the first node run of `short` found on C2NR0Q2 (run 80a8f63e07). Test: `a_root_without_cgroup_controllers_is_refused`.
- **docs:** README discovery note and #12 status, presentation issue table: the first node run's finding and stormcos#520 (bind the host's `/sys/fs/cgroup` into cadvisor's container).

### 2026-10-06
- **feat:** must-gather collector `gather/cadvisor/status.sh` added to stormcos_qa (391cf16, #5). It covers cadvisor's API and self-metrics, stormd's view of the process and its log, and the node's cgroup and block trees. It was verified under sc-build against a live cadvisor-rs. README notes it.
- **docs:** filed #22 (v0.49.2 conformance not re-run since 2026-07-16) from the comment-mining pass; additions to rustkube-node#84 and stormcentral#134.
- **feat:** `-env_metadata_whitelist` is honoured (#10). For containerd containers, `process.env` is read from the OCI spec, and every variable whose key starts with a whitelisted prefix (upstream's rule) fills `spec.envs` (API) and `container_env_<key>` (`/metrics`). As upstream, env labels are left out when `-store_container_labels=false`, and CRI-O containers get none (its inspect has no env). Tests: prefix matching, OCI spec parsing, label gating.
- **docs:** README env metadata section and flag table; presentation and CLAUDE.md drop #10.
- **docs:** argv, port and the golden recipe come from stormcentral's component registry, which lives in its database (stormcentral#185). `components/stormcos.toml` is only the seed, and service goldens are built by stormcentral, not stormcos's `build-goldens.sh` (#20, stormcos#65). Updated README ports and "How it ships", CLAUDE.md, the presentation and the `test/src/env.rs` comment. Values checked against `stormcentral component export` (unchanged: 9096, `/healthz`, `--port 9096 --listen-ip 0.0.0.0`).
- **chore:** Makefile no longer builds as `root@dev.g8.lo` (#11). Removed `REMOTE`, `sync`, `test-linux`, `build-linux` and the `fixtures` stub. `package` now does a local release build and nfpm `.rpm` + `.deb` (runnable as `sc-build 'make package'`). `conformance` runs `conformance/diff-metrics.sh` and `diff-api.py`. `diff-metrics.sh` writes its scratch files to a private `mktemp -d` under `$TMPDIR` instead of fixed `/tmp` paths.
- **docs:** README Makefile note; presentation and CLAUDE.md drop #11.
- **fix:** Machine info is refreshed (#18). New flag `-update_machine_info_interval` (alias `--update-machine-info-interval`, default `5m0s`, as upstream) re-reads it, and the disk map is re-scanned as soon as an `io.stat` `major:minor` is missing from it, once per new device. Hot-attached volumes (stormblock ublk / nvme-tcp) now get `device="/dev/<name>"`, so they are no longer collapsed into one `device=""` series and dropped. Tests: fixture `/sys/block` gaining devices, unmapped-key detection, flag parsing.
- **docs:** README machine-info section and flag table; presentation drops #18 from planned work and the issue table.
- **docs:** CLAUDE.md work plan: #15 (per-VM stats) checked. It is blocked on rustkube-node#84 (identity), with #18 (disk) and stormvm#16 (network, SLIRP has no interface) as further prerequisites.
- **fix:** Upstream flag names are accepted (#9): every flag's primary name is now upstream v0.49.2's (`-listen_ip`, `-housekeeping_interval`, `-store_container_labels`, `-containerd-namespace`, …) with the other spelling (`--listen-ip`, `--containerd_namespace`, `--tls_cert_file`) as an alias, so the stormcos golden's `--listen-ip` keeps working. A bare boolean flag (`-store_container_labels`) means `true`, as in Go. Unit tests parse an upstream argv, the golden's argv and the defaults.
- **docs:** README flag table lists upstream spellings; `main.rs` module comment, `deploy/systemd/cadvisor.example`, presentation and CLAUDE.md no longer say underscore names are rejected.
- **docs:** CLAUDE.md work plan: #3 re-checked; its remaining work (stormpump pod identity) is blocked on rustkube-node#84.

### 2026-09-28
- **docs:** Refresh from the code since 2026-09-18 (third pass): README says machine info is read once at startup (#18), updates the #12 node-run status and notes the suites speak plain HTTP (#19); presentation issue table and planned slide updated (#4 done, #18, #19); CLAUDE.md work plan.
- **docs:** Issue validation pass: #4 closed (72 tests incl. `tls_auth.rs` on d5e94bd); CLAUDE.md work plan updated.

### 2026-09-27
- **docs:** `CLAUDE.md` known gaps and open issues: #18 (machine info never
  refreshed), found while mining issue comments.
- **docs:** second refresh from the code since 2026-09-18 (the only code
  change since the first is #4). README: `oom_event` gates
  `container_oom_events_total` and `cpuLoad` includes `container_tasks_state`;
  `percpu`, `app`, `perf_event` and `pressure` emit nothing. `main.rs` and
  `deploy/systemd/cadvisor.example` no longer claim upstream flag names (#9);
  `secure.rs` no longer says the golden turns TLS on (stormcos#143 pending).
  Presentation and `CLAUDE.md`: #3 is P1 (waits on rustkube-node#84), #16 added.
- **feat:** optional TLS and bearer-token auth on the listener (#4; owner
  decision #17). New flags: `--tls-cert-file`/`--tls-key-file` (HTTPS only,
  rustls with ring) and `--bearer-token-file` (one token per line; `401` +
  `WWW-Authenticate: Bearer` on every path but `/healthz`, `/-/healthy`,
  `/-/ready`). Certificate, key and tokens are re-read when replaced, and a
  certificate/key pair that does not match yet is not applied. Off by
  default, as upstream. End-to-end test `crates/cadvisor/tests/tls_auth.rs`.
- **docs:** README "TLS and auth", flag table, ports; presentation interfaces
  and planned slides. Filed stormcos#143 (drop the anonymous cadvisor route;
  what the golden needs) and stormlb#13 (no TLS to backends).
- **docs:** re-checked README, `docs/presentation.md` and `CLAUDE.md` against
  the code (flags, defaults, ports, routes, shipping). They match. Updated the
  #12 on-node status (stormcentral#56 fixed; C2NR0Q2's registry is down) and
  added #15 (per-VM stats) to the open issues.
- **docs:** refreshed from the code since 2026-09-18. README: the #14 rule
  (a series is served once), stormpump pods have only `id` (#3), how to build
  and test `test/` with `sc-build`, the test suites' on-node status, and the
  `cadvisor-test` crate. `docs/presentation.md`: status, planned and issue
  slides. `CLAUDE.md`: known gaps and open issues with priorities.
- **test:** test container per stormcentral's test standard (#12): `test/`
  (own cargo workspace, static musl `/test short|medium|long`, `FROM scratch`),
  `test/build.sh`, `test/Containerfile`, `test/cadvisor-test.yaml` metadata,
  and a hermetic harness that runs short and medium against the real binary.
- **docs:** README "Tests on a node".
- **docs:** `CLAUDE.md` work plan: #12 verified off-node, on-node run blocked
  (stormcentral#56, stormblock-registry#40).
- **fix:** `/metrics` no longer repeats a series when two `io.stat` devices
  missing from the disk map both resolve to `device=""`; the first is served
  and the rest dropped, as upstream's client_golang does (#14).

### 2026-09-26
- **docs:** `docs/presentation.md` — 11-slide Marp deck on purpose and
  functionality (#8): place in stormcos per stormcentral's relationships
  graph, architecture diagram, features from the code, planned work,
  interfaces, shipping and status.
- **docs:** #7 verified on dev via `sc-build` (64 tests pass; `--help`
  matches the README flag table); work plan in `CLAUDE.md` updated.

### 2026-09-24
- **docs:** README rewritten from the code (#7): what it does today, every
  flag with its real (kebab-case) name and default, endpoints, health paths,
  ports (8080 upstream/RPM, 9096 on stormcos), how it ships as a stormcos
  golden (#6) and as RPM/DEB, building with `sc-build`, and what is not
  implemented (#4, #9, #10, #11).
- **docs:** project `CLAUDE.md` added with version, shipping and work plan.
- **docs:** stale "deferred (M6/M7/M8)" module comments in `cadvisor-manager`
  and `cadvisor-api` corrected; that work is implemented.
- **docs:** this changelog added.

## [v0.1.0] — 2026-07-16

### Added
- Cargo workspace: `cadvisor`, `cadvisor-model`, `cadvisor-host`,
  `cadvisor-runtime`, `cadvisor-manager`, `cadvisor-metrics`, `cadvisor-api`.
- v0.49.2-pinned wire types with byte-compatible serde and captured fixtures.
- cgroup v2 / procfs / sysfs data plane.
- containerd (gRPC) and CRI-O (unix-socket HTTP) metadata clients.
- Manager: registry, TimedStore, adaptive housekeeping, inotify discovery,
  events.
- Prometheus `/metrics` exposition conformant with v0.49.2.
- REST API v1.0–v1.3 and v2.0/v2.1.
- Server binary with upstream-style flags.
- Conformance harness (`conformance/`), Terragrunt runtime-test VM, RPM/DEB
  packaging via nfpm.
