# Multi-user patch for Beurer BF720 / BF105 scales

This fork carries one local change on top of upstream `v1.42.0`: a two-person
household on a Beurer BF720 can be read from a single collector.

## Why

A Beurer BF7xx/BF9xx scale keeps only **one** slot open at a time. The slot is
the one the last User Control Point *consent* named, and the scale remembers it
across BLE sessions. With one consent, only that person's weigh-in is ever sent:
the second person's measurement stays in the scale's memory, and the scale shows
the Bluetooth icon without the transfer arrow while they stand on it.

Upstream consents once, as `users[0]`. That is why the only working setup before
this patch was to put the person about to weigh in first in `config.yaml`.

## What changed

- `src/config/resolve.ts` — `resolveScaleAuth()` now takes the whole user list
  and builds `consents: [{ userIndex, pin }]` from every user that has both a
  `beurer_pin` and a slot. The first user keeps the historical implicit slot 1;
  a later user needs an explicit `beurer_user_index`.
- `src/interfaces/scale-adapter.ts` — `ScaleAuth.consents` added, with a
  `ScaleUserConsent` type.
- `src/scales/beurer-bf720.ts` — when two or more consents are configured, the
  adapter runs a **stored sweep** instead of a single consent:
  1. write the current time and query the vendor user list;
  2. wait 2 s, which is enough because the scan only connects once the
     advertisement says a weigh-in is waiting;
  3. for each configured slot: consent, wait for `20 02 01`, write `00` on the
     vendor take-measurement characteristic (`0x0006`), and drain its stored
     frames for 3 s.
  The profile commit is skipped in this mode: it belongs to the primary user's
  slot, and committing it for every slot would overwrite the others.
  Repeated records inside one replay burst are dropped.

  The active consent is deliberately left in place at the end. Writing the
  consent opcode with user index 0 is not a clear the scale accepts: it answers
  `20 02 05` (USER_NOT_AUTHORIZED), and its display then cycles between the user
  slots until it powers off. That is the "it alternates between the two profiles
  and selects neither" the maintainer saw after every weigh-in. A BF720 weight
  frame names no user slot the config claims, so the runtime still attributes a
  reading by its weight, and leaving the last consent untouched keeps the
  display settled.
- The consent clear before disconnect that this fork used to send from
  `src/ble/handler-node-ble/scan.ts` is gone for the same reason.
- `src/scales/beurer-bf720.ts` + `src/ble/handler-node-ble/scan.ts` — the BF720
  says in its advertisement whether its memory holds something new
  (`…: 02 08` / `01 08` while a weigh-in waits, `…: 08` alone when not). When
  the advertisement says nothing waits, the scan now skips the connect and the
  cycle waits `runtime.idle_rescan_delay`. Connecting anyway woke the display
  and ran the whole stored sweep for nothing, on every scan. The skip is tagged
  `idle`, so it does not count toward the watchdog, and it is logged as
  `Scale found, no weigh-in advertised` rather than `No scale found`.
- Tests: `tests/config/resolve.test.ts`, `tests/runtime/sources.test.ts`,
  `tests/scales/beurer-bf720.test.ts`.

The single-user path is unchanged: one consent, the existing 0x2A9F sequence.

A person standing on the scale answers a consent with a **measurement**, not
with an indication on the User Control Point. The session ends on that reading
and the sweep stops there, so on a live weigh-in only the first slot is asked.
This is not an error and no longer logs as a refused consent.

## Configuration

Two users, with the primary first. The stored sweep triggers when
`resolveScaleAuth()` finds at least two consents, so **both** users need a PIN,
and a non-first user needs an explicit slot:

```yaml
users:
  - name: Alice
    slug: alice
    height: 175
    birth_date: "1990-01-01"
    gender: female
    is_athlete: false
    weight_range: { min: 60, max: 70 }
    beurer_pin: 1234
    # no beurer_user_index: the first user defaults to slot 1

  - name: Bob
    slug: bob
    height: 182
    birth_date: "1990-01-01"
    gender: male
    is_athlete: false
    weight_range: { min: 75, max: 90 }
    beurer_pin: 5678
    beurer_user_index: 2
```

The names, birth dates, heights, weight ranges and PINs above are placeholders.
Put your own in `config.yaml` and keep that file out of version control.

`beurer_pin: 0` is only for a wiped scale; it is not a way to skip the consent,
because the scale sends nothing without a valid one.

## Build and test

```bash
npm ci
npm run build
npm test
TAG="1.42.0-sklein-patch-$(git rev-parse --short HEAD)"
podman build --format docker \
  --build-arg VERSION="$TAG" \
  --build-arg VCS_REF="$(git rev-parse HEAD)" \
  --build-arg BUILD_DATE=$(date -u +%Y-%m-%dT%H:%M:%SZ) \
  -t "ble-scale-sync:$TAG" .
podman tag "ble-scale-sync:$TAG" "ghcr.io/stephane-klein/ble-scale-sync:$TAG"
podman push "ghcr.io/stephane-klein/ble-scale-sync:$TAG"
```

`VERSION` ends up in `APP_BUILD_CHANNEL`, so the first log line names the image
that is actually running, and the tag carries the commit it was built from:

```text
Version 1.42.0 (image 1.42.0-sklein-patch-06bb5629 @ 06bb5629)
```

That line is the check. `podman images` cannot serve as one: the image ID it
shows is the configuration digest, which does not change between two builds that
differ only in file layers.

Run it on the collector host as before, with the local image name:

```bash
sudo podman run --rm \
  --userns=host --network host \
  --cap-add NET_ADMIN --cap-add NET_RAW \
  --security-opt label=disable \
  --device /dev/rfkill \
  -v /run/dbus:/run/dbus:ro \
  -v "$PWD/config.yaml:/app/config.yaml" \
  -v "$PWD/data:/app/data" \
  "ble-scale-sync:$TAG" start
```

An idle scan, with `DEBUG=true`, now looks like this: the `08` payload is the
"nothing waiting" flag, and the connect is skipped.

```text
Advert: addrType=public ... serviceData={0000181d-...: 08} manufacturerData={0x0611: 00}
5C:CA:D3:88:F0:EB advertises no pending reading; not connecting
[Sync] Scale found, no weigh-in advertised, rescanning in 30s... (5C:CA:D3:88:F0:EB advertises no pending weigh-in; waiting for the next one)
```

A weigh-in flips the payload to `02 08` or `01 08`, the connect goes ahead, and
the sweep runs. With somebody on the scale it ends on the measurement:

```text
Beurer BF720: multi-user sweep for 2 slot(s); waiting 2s for the weigh-in to settle
Beurer BF720: consent sent for slot 1 (stored sweep)
Notification 00002a9d...: [0e 18 40 ea 07 0b 1c 15 21 0c 01 0e 01 cc 06]
Notification 00002a9c...: [98 03 ef 00 6d 1b 88 01 40 2e c0 20 72 10]
[BLE] Reading complete: 82.04 kg / 421 Ohm
Beurer BF720: stored sweep done, 0/2 slot(s) asked for their copy
```

With nobody on it, a stored record is replayed per slot:

```text
Beurer BF720: consent sent for slot 1 (stored sweep)
Beurer BF720: stored measurement requested for slot 1
Beurer BF720: consent sent for slot 2 (stored sweep)
Beurer BF720: stored measurement requested for slot 2
```

The run still needs `ble.adapter_privacy: true` for the bond to survive the
scale's sleep; that was the earlier fix and is independent of this patch.

## Upstream reference

The per-slot take-measurement request comes from the test scripts of
`chalimov/ha-beurer-bf600` (`tests/test_phase1_clear.py`,
`tests/test_phase2_check.py`). Its `f50c50e7` commit clears the UCP consent after
each session; this fork does not, because on a BF720 that clear leaves the
display cycling between the user slots.

## Limitations

- The 2 s settle and 3 s drain are fixed constants. A slower scale may need a
  little more; the session timeout remains 120 s.
- A scale whose clock is more than 5 minutes behind makes even the current
  weigh-in look historical. It is exported with its recorded time by backdating
  exporters (file, InfluxDB), not by MQTT or webhook.
- The clear is sent from the node-ble handler only. The other transports cannot
  bond a BF720 anyway.
