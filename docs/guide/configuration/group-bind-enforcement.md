---
sidebarDepth: 1
---

# Group/Bind Enforcement

Zigbee2MQTT can treat `configuration.yaml` as the authoritative source of truth for each device's group memberships and binding table, and reconcile the network against it on a configurable cadence. This is useful in larger installs where ad-hoc edits to the bind table (via the frontend, OTA migrations, or `permit_join`) accumulate drift over time.

The feature is off by default. It activates when **either** `group_bind_unexpected` **or** `group_bind_missing` is set on the bridge's `advanced:` block.

## How it works

A background poll iterates every interviewed device, queries its actual ZCL group membership and binding table, compares against the device's `groups:` / `binds:` config, and acts on the difference per the configured strategy. Items in config but absent from the device are *missing*; items on the device but absent from config are *unexpected*.

A small drift report is published to the retained MQTT topic `<base_topic>/bridge/group_bind_enforcement` with counts and the last poll timestamp.

## Strategies

Both `group_bind_unexpected` and `group_bind_missing` take one of three values:

- **`report`** *(default)* — record the discrepancy in the drift report; don't change anything on the device or in config. Use this to audit your network without mutating it.
- **`accept`** — adopt the device's runtime state as truth. For *unexpected* items, that means appending them to `configuration.yaml`. For *missing* items, it means removing them from config.
- **`enforce`** — make the device match config. For *unexpected* items, that means sending unbind / remove-from-group commands to the device. For *missing* items, it means re-binding / re-adding to group.

## Omitted vs explicitly empty

A subtle case worth spelling out: how should the extension treat a device whose entry in `configuration.yaml` has **no** `groups:` (or `binds:`) key at all, while the device's runtime has memberships/bindings? The answer depends on the strategy:

| `group_bind_unexpected` | Behavior for an omitted `groups:`/`binds:` key |
|-------------------------|-----------------------------------------------|
| `accept` | **First-run capture.** Read the device's runtime state and write it into config. This is how you onboard an existing network the first time you enable the extension. |
| `enforce` | **Treated as explicitly empty.** Every runtime entry is unexpected and gets pruned from the device. Removing a `binds:` block from config and reloading is therefore equivalent to issuing unbind commands. |
| `report` | **Treated as explicitly empty.** Every runtime entry is flagged in the drift report; nothing is changed. |

If you want to selectively *clear* a device while still using `enforce`, you can write either an empty list (`groups: []`) or simply omit the key — under `enforce` they're equivalent.

## Per-group settings

Two additional per-group fields are available when the extension is active:

```yaml
groups:
    '1':
        friendly_name: zg_kitchen_walkways
        controlling_switch: '0x04e3e5fffed141fc'
        smart_bulb_mode: true
```

- **`controlling_switch`** *(IEEE)* — declares which switch in the group has the AC load wired through it. Used by the SmartBulbMode reconciler (below).
- **`smart_bulb_mode`** *(boolean)* — when `true`, write the Inovelli `smartBulbMode` attribute on the `controlling_switch` so its relay stays closed and the bulbs in the group keep getting power. Idempotent; safe to leave on indefinitely.

Today this targets Inovelli VZM31-SN switches via their `manuSpecificInovelli` cluster. Other manufacturers can be added by extending `lib/extension/smartBulbMode.ts`.

## Cadence and throttle

```yaml
advanced:
    group_bind_cooldown: 10        # poll interval in minutes; 0 disables
    group_bind_unexpected: report  # report | accept | enforce
    group_bind_missing: report
```

The first poll fires 1–2 minutes after start (jittered to avoid stampeding the network at boot). Subsequent polls run every `group_bind_cooldown` minutes.

## Recommended adoption path

1. Set both strategies to `report` and watch the drift report for a poll cycle. Make sure the counts look reasonable.
2. Switch `group_bind_unexpected` to `accept` for one poll — this back-fills `configuration.yaml` with everything currently bound. Review the diff before committing.
3. Switch back to `report` (or to `enforce` if you want active reconciliation) once config matches reality.
4. Add `controlling_switch` per group as needed, then flip `smart_bulb_mode: true` on the groups whose bulbs you want kept permanently reachable.
