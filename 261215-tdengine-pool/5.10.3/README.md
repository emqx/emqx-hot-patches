# TDengine HTTP pool cleanup for EMQX Enterprise 5.10.3

This package uses the same `tdengine.beam` as the 5.10 package. It was built from driver
0.1.10 in the EMQX 5.10.3 image. The [source patch](source.patch) preserves the client state
layout and releases each new client's HTTP pool when the client exits.

**Prefer a rolling restart to clear existing leaked pools.** Live loading protects only
clients created afterwards. Disabling the connector leaves existing leaked pools in place.

## Check the node

Run these commands from the unpacked `5.10.3/` directory on each node.

```sh
emqx eval '{emqx_release:version(),erlang:system_info(otp_release),
  application:get_key(tdengine,vsn),binary:encode_hex(tdengine:module_info(md5)),code:which(tdengine)}.'
```

Proceed only with EMQX 5.10.3, OTP 27, TDengine 0.1.10 and original code MD5
`3A04B9698BEF8896CA9788523617FD13`. Check that the module comes from the bundled driver.
Do not combine this with a connector patch that also stops TDengine pools.

The [read-only counter](count-stale-5.10.3.expr) counts live pools with dead TDengine
clients by connector on this node. Run it before and after the restart. An empty map
(`#{}`) means the scan found none. Counts can change during the scan.

```sh
emqx eval "$(cat count-stale-5.10.3.expr)"
```

## Install and activate

Work on one node at a time. This example uses the Docker path. For other packages see the
[installation guide](../../README.md#applying-a-patch). Keep the patch on persistent storage.

```sh
DEST=/opt/emqx/data/patches
sha256sum -c tdengine.beam.sha256 &&
  mkdir -p "$DEST" &&
  test ! -e "$DEST/tdengine.beam" &&
  cp tdengine.beam "$DEST/"
```

Check that the copy succeeded. Before restarting, check capacity on the other nodes, restore
TDengine connectivity and let queued writes drain. A restart can lose buffered messages.

If a restart must wait, run the [guarded loader](load-5.10.3.expr) once after copying the file.

```sh
emqx eval "$(cat load-5.10.3.expr)"
```

The loader checks the release, OTP, driver, loaded code, absence of old code, patch path
and SHA-256. Expect the node name and the patched code MD5 below. If a check fails, stop
and inspect the loaded module and copied file before restarting. Do not force a purge.

## Verify and roll back

```sh
emqx eval '{binary:encode_hex(tdengine:module_info(md5)),code:which(tdengine)}.'
```

Expect `1DA20FC21A08ED42705617C8C83A5EBA` and a path ending in `patches/tdengine.beam`.
Check cluster membership and TDengine writes before continuing to the next node.

To roll back, remove this override from the patches directory and deployment automation,
restart one node at a time and verify the original code MD5. Avoid a live downgrade.
**Remove the override before upgrading EMQX.**
