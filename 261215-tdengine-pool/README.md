# Release TDengine HTTP pools when clients exit

Each TDengine client starts a private HTTP pool under `hackney_sup`. When the client exits,
the pool can stay alive. Repeated client replacements increase the node's process count and
memory use. Retries on the same client reuse its pool.

This patch changes only `tdengine.beam`. An independent process monitors each new client
before creating its pool and stops that pool when the client exits.

**Prefer a rolling restart.** It also clears pools left by earlier clients. Live loading protects
only clients created afterwards. Existing clients can still leave pools behind when they exit.
Disabling the connector will interrupt delivery and leave stale pools in place.

## Choose a file

Run this on each node before copying anything. The code MD5 identifies the loaded module.
Use SHA-256 separately to check the downloaded file.

```sh
emqx eval '{emqx_release:version(),erlang:system_info(otp_release),
  application:get_key(tdengine,vsn),binary:encode_hex(tdengine:module_info(md5)),code:which(tdengine)}.'
```

| EMQX Enterprise release | OTP major | Bundled TDengine driver | Original code MD5 | Patch directory | Activation |
| --- | --- | --- | --- | --- | --- |
| 5.8.0–5.8.5 | 26 | 0.1.7 | `61F48CCE554B985CE3AD54A6450555D9` | [5.8](5.8) | **Restart only** |
| 5.8.6–5.8.12 | 26 | 0.1.9 | `D49C75E5AC1243EBFFE18934D68B96F0` | [5.8](5.8) | Restart or live load |
| 5.9.0–5.9.4 | 27 | 0.1.10 | `3A04B9698BEF8896CA9788523617FD13` | [5.9](5.9) | Restart or live load |
| 5.10.0–5.10.6 | 27 | 0.1.10 | `3A04B9698BEF8896CA9788523617FD13` | [5.10](5.10) | Restart or live load. [5.10.3 instructions](#emqx-5103) |
| 6.0.0–6.0.5 | 27 | 0.1.10 | `3A04B9698BEF8896CA9788523617FD13` | [6.0](6.0) | Restart or live load |
| 6.1.0–6.1.6 | 28 | 0.1.10 | `11081610C0335FC67F7E1F4B3FA97CAF` | [6.1](6.1) | Restart or live load |
| 6.2.0–6.2.4 | 28 | 0.1.10 | `11081610C0335FC67F7E1F4B3FA97CAF` | [6.2](6.2) | Restart or live load |
| 6.3.0–6.3.2 | 28 | 0.1.10 | `11081610C0335FC67F7E1F4B3FA97CAF` | [6.3](6.3) | **Restart only** |
| 6.3.3 | 28 | 0.1.12 | `DD273FFB4298E55AD9674391EDFAA12C` | [6.3](6.3) | Restart or live load |

Stop if the release, OTP major, driver version or original fingerprint differs from the row.
Check for an existing override before installing. Do not combine this patch with a connector
patch that also calls `hackney_pool:stop_pool/1` for TDengine.

**Do not live-load on 5.8.0–5.8.5 or 6.3.0–6.3.2.** Each minor line uses one build.
The 5.8 build includes the 0.1.9 driver's token support. The 6.3 build includes the 0.1.12
driver's TLS options. Both change the client state layout compared with the earlier releases
of their line. Loading the module over an older client can crash it on the next query.
Test the relevant connection settings in staging before rollout.

## Install

Work on one node at a time. Check capacity on the other nodes, restore TDengine connectivity
and let queued writes drain before a planned restart. A restart can lose buffered messages.

From this directory, set `PATCH` to the minor line in the table. The example uses Docker paths.
For other packages see the [repository installation guide](../README.md#applying-a-patch).

```sh
PATCH=5.10
DEST=/opt/emqx/data/patches
(cd "$PATCH" && sha256sum -c tdengine.beam.sha256) &&
  mkdir -p "$DEST" &&
  test ! -e "$DEST/tdengine.beam" &&
  cp "$PATCH/tdengine.beam" "$DEST/"
```

Check that the copy succeeded. Keep the file on the persistent data volume or install it as
part of deployment. Restart the node and [verify it](#verify-and-roll-back) before continuing.
If a restart must wait, use the live procedure below only on an eligible release.

## EMQX 5.10.3

Use the [5.10 build](5.10/tdengine.beam). It was compiled in the 5.10.3 image from driver
0.1.10 and keeps that driver's client state layout. Do not substitute the 6.3 build.

The [read-only counter](5.10/count-stale-5.10.3.expr) scans the local Hackney table and counts
live pools with dead TDengine clients, grouped by connector. Run it before and after the
restart. An empty map means the scan found no stale pools. Counts can change during a scan.

```sh
emqx eval "$(cat 5.10/count-stale-5.10.3.expr)"
```

For a live load after the copy, use the [5.10.3 loader](5.10/load-5.10.3.expr).
It checks the release, OTP, bundled driver, loaded code, absence of old code, patch path
and SHA-256 before loading. Run it once per node.

```sh
emqx eval "$(cat 5.10/load-5.10.3.expr)"
```

Expect the node name and `1DA20FC21A08ED42705617C8C83A5EBA`. If a check fails, stop and
inspect the loaded module and the copied file before any restart. Do not bypass the checks.
A live load leaves the current stale count unchanged.

## Live load on other eligible releases

Use this only for rows marked **Restart or live load**, after checking the original fingerprint
and copying the verified file. On 5.10.3 use the dedicated loader above. The [loader](load.expr)
checks that the file's SHA-256 matches the expected patch for the running module.

```sh
emqx eval "$(cat load.expr)"
```

Expect `{module,tdengine}`. On `incompatible_live_patch` or `old_code_present`, the loader leaves
the running module unchanged. Verify the copied file against the release table before a
restart. Do not force a code purge. Schedule a restart to clear existing orphaned pools.

## Verify and roll back

```sh
emqx eval '{binary:encode_hex(tdengine:module_info(md5)),code:which(tdengine)}.'
```

Expect the patched fingerprint below and a path ending in `patches/tdengine.beam`. The
application version string stays unchanged. Confirm that TDengine writes succeed and
the node has rejoined the cluster before moving to the next node.

| EMQX Enterprise minor line | Patched code MD5 | Driver source tag | Build image tag (`emqx/emqx-enterprise`) |
| --- | --- | --- | --- |
| 5.8 | `FCDE04C544D893C0CEB678AC6521BCB6` | 0.1.9 | 5.8.11 |
| 5.9 | `1DA20FC21A08ED42705617C8C83A5EBA` | 0.1.10 | 5.9.3 |
| 5.10 | `1DA20FC21A08ED42705617C8C83A5EBA` | 0.1.10 | 5.10.3 |
| 6.0 | `1DA20FC21A08ED42705617C8C83A5EBA` | 0.1.10 | 6.0.4 |
| 6.1 | `9B8580C4E0126FC9969E98D9D772D27A` | 0.1.10 | 6.1.5 |
| 6.2 | `9B8580C4E0126FC9969E98D9D772D27A` | 0.1.10 | 6.2.3 |
| 6.3 | `5FE676AC518AB3148263335969421FD5` | 0.1.12 | 6.3.3 |

To roll back, remove this `tdengine.beam` from the patches directory and deployment automation,
then restart one node at a time and verify the original fingerprint. Avoid a live downgrade.
Pool owners started by the patch call functions absent from the original module.
**Remove the override before upgrading EMQX** so the new release can load its own driver.

## Source and validation

The fix comes from [emqx/tdengine-client-erl#15](https://github.com/emqx/tdengine-client-erl/pull/15).
Each directory contains a `source.patch` against its driver tag in the build table.
Apply it at the root of `emqx/tdengine-client-erl` and compile `src/tdengine.erl` with
`compile:file/2` and `[binary, deterministic, report, warnings_as_errors]` in the listed
image. Compiling the unpatched source reproduced the original code MD5 of each build image.

On all 47 official Enterprise images in the table, a stopped client left its HTTP pool alive
before patching. After restarting with the patch, new clients queried TDengine 3.0.2.4 over
HTTP. A forced exit released only the affected client's pool. A second client could still
query the server, and its own pool disappeared after a normal stop.

On the 38 releases eligible for live loading, a client opened before the load completed a
query after it. New clients passed the same cleanup checks. The tests used password
authentication. They did not exercise TLS or TDengine Cloud.
