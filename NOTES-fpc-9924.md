# FPC L:2407 (10a5:9924) on Linux — investigation notes

Notes collected while getting the fingerprint reader of an **HONOR FMB-P**
working on Ubuntu 26.04. Kept here as background for the patch in the
`fpcmoc-fpc-9924` branch; the upstream submission belongs on
[freedesktop GitLab](https://gitlab.freedesktop.org/libfprint/libfprint).

## Device

```
$ lsusb
Bus 003 Device 003: ID 10a5:9924 FPC FPC L:2407 FW:3334151

idVendor           0x10a5 FPC
idProduct          0x9924 FPC L:2407 FW:3334151
bcdDevice            1.51
bInterfaceClass     255 Vendor Specific Class
```

Driver init on the first successful open:

```
fpc_evt_cb INIT: status=0, Sensor = 1526, HWID = 0x2A11, WxH = 52 x 160
fpc_evt_cb INIT: FW version: 33.34.1.51
fpc_init_load_db_cb dbid: 0x91652d17-b23b-c546-b957-b3d7e85b092b
```

Same hardware family as [issue #784](https://gitlab.freedesktop.org/libfprint/libfprint/-/issues/784)
(`10a5:9b24`, "FPC L:2407" FW 34.34.2.13), i.e. an older firmware generation
with a different PID.

## Symptom chain

1. **No device at all.** `0x9924` is not in `fpcmoc`'s `id_table`
   (`ffe0 a305 a306 da04 d805 d205 9524 9544 c844`, plus `9b24` on master),
   so `fprintd-list` reports `No devices available`.
2. **Enroll works, verify never matches.** With only the PID added:

   ```
   IDENTIFY result: status=0 subfactor=0xf5 identity_type=0x4 identity_size=32
   IDENTIFY no-match, stored templates: 1
   ```

   `status = 0` means the sensor *did* match the finger, but
   `fpc_identify_cb()` only accepts `identity_type == FPC_IDENTITY_TYPE_RESERVED`
   (0x3), so the result is dropped.
3. **The identity is not the SID we bound.** After accepting 0x4, the identity
   turned out to be 32 bytes of binary data, not the `FP1-YYYYMMDD-...` string
   that `fpc_enroll_bindid_cb()` sends to `FPC_CMD_BIND_IDENTITY`:

   ```
   IDENTIFY identity: '\x88\x11\xc1\xdd\xd73[\xb1Q\xb4"jLx#\xbcK0\xbbt...' (32 bytes)
   ```

   `identity_type 0x4` is the sensor's own template id. Since `fp_print_equal()`
   compares raw prints by their `(subfactor, identity bytes)` GVariant, a local
   print holding the SID can never equal it.
4. **Delete could not remove the template** either, because
   `fpc_dev_template_delete()` hardcoded `FPC_IDENTITY_TYPE_RESERVED` too.

## Fix

Mirror what the other match-on-chip drivers do — store the sensor-side template
id as the local print data:

| Where | Change |
|---|---|
| `id_table` | add `0x9924` |
| `struct _FpiDeviceFpcMoc` | `chip_identity[]`, `chip_identity_size`, `chip_subfactor`, `identity_type`, `have_chip_identity` |
| `fpc_enroll_check_duplicate_cb()` | keep the template id the sensor returns in the IDENTIFY that follows `FPC_CMD_END_ENROL` |
| `FPC_ENROLL_BINDID` | store that id as the print data (fall back to the generated user id when unavailable) |
| `fpc_identify_cb()` | accept `identity_type` 0x3 **and** 0x4, strip trailing NUL padding, remember the type |
| `fpi_device_fpcmoc_init()` | default `identity_type` to `FPC_IDENTITY_TYPE_RESERVED` |
| `fpc_dev_template_delete()` | send back `self->identity_type` |

Result:

```
Enrol End status: 0, fid: 0x1
IDENTIFY: sensor template id, type=0x4 size=32     (during enroll)
IDENTIFY: identity_type=0x4 identity_size=32       (during verify)
IDENTIFY: matched stored print #0
Verify result: verify-match
```

## How to test this branch

```bash
meson setup build --prefix=/usr -Ddrivers=fpcmoc -Ddoc=false \
    -Dinstalled-tests=false -Dintrospection=false
ninja -C build
sudo cp -a /usr/lib/x86_64-linux-gnu/libfprint-2.so.2.0.0 /tmp/orig.so
sudo install -m644 build/libfprint/libfprint-2.so.2.0.0 \
    /usr/lib/x86_64-linux-gnu/libfprint-2.so.2.0.0
sudo systemctl restart fprintd
fprintd-list "$USER"
fprintd-enroll -f right-index-finger     # print data must contain the sensor id
fprintd-verify -f right-index-finger     # expect verify-match
```

Debug output: run `sudo systemctl stop fprintd` and then
`G_MESSAGES_DEBUG=all /usr/libexec/fprintd -t` in one terminal, `fprintd-verify`
in another.

## Unrelated build problems found on Debian/Ubuntu

Neither is fixed here, but both block building this version on Debian-based
distributions:

1. `meson.build` uses `dependency('udev')`. Debian ships only `libudev.pc`
   (pkg-config module `libudev`), so configuration fails unless
   `-Dudev_rules=disabled -Dudev_hwdb=disabled` is passed. A fallback to
   `dependency('libudev')` would fix it — `udevdir` is available in both.
2. `tests/meson.build` has `foreach driver_test: drivers_tests` where
   `drivers_tests` is a `dict`. Meson >= 1.10 rejects it
   (`Foreach expects exactly 2 variables ...`); it needs
   `foreach driver_test, _args: drivers_tests`.

## Cosmetic issue

`fpc_dev_probe()`'s `switch (product_id)` logs
`Device %x is not supported` for every PID it does not special-case, but then
assigns exactly the same `max_enroll_stage = MAX_ENROLL_SAMPLES` as the known
PIDs. Any newly added device therefore produces a misleading WARNING in the
journal (`Device 9924 is not supported`) even though it works. Downgrading it
to `fp_dbg()` would be friendlier.
