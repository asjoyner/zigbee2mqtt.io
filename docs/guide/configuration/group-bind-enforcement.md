---
sidebarDepth: 1
---

# Group/Bind Enforcement

The group/bind enforcement feature ensures your devices' group memberships and bindings stay in sync with your Zigbee2MQTT configuration. It automatically restores the full device configuration when a device is rejoined or reset, and periodically polls to catch any drift.

```yaml
advanced:
    # Minutes to wait between polls (0 to disable, default: 0)
    group_bind_cooldown: 10
```

## How it works

When enabled, the extension enforces configured groups and bindings in two ways:

### On device interview

When a device completes a successful interview (e.g. after being factory reset and re-paired), its configured groups and bindings are immediately restored. This means you can factory reset a device, re-pair it, and it will automatically be added back to its groups and have its bindings recreated — no manual reconfiguration needed.

### Periodic polling

The extension also periodically queries each device for its actual group memberships and binding table, then compares them to what is configured. This catches cases where a device silently loses state without going through a full rejoin, such as after a firmware update or certain types of power loss.

- **Missing groups/bindings**: if a group or binding is in the configuration but not on the device, it is re-added automatically.
- **Unexpected groups/bindings**: if a group or binding is on the device but not in the configuration, it is added to the configuration to reflect reality (or optionally removed — see [Handling unexpected entries](#handling-unexpected-entries) below).

Each poll queries every device's group membership and binding table over the zigbee network. The total poll time depends on network size — expect roughly 20–30 seconds per device. The `group_bind_cooldown` timer starts **after** the previous poll finishes, so polls never overlap.

### First run (capture)

On the first poll after enabling, for each device that does not yet have `groups` or `binds` in its configuration, the extension captures the device's current state into the configuration as the source of truth. This means you don't need to manually specify every existing group and binding — the extension learns them automatically.

::: tip TIP
Bindings to the Coordinator (reporting bindings set up by z2m's configure extension) are automatically excluded. Only user-created bindings — to groups and other devices — are tracked.
:::

### UI changes

When you add or remove a device from a group through the Zigbee2MQTT frontend or MQTT, the configuration is updated automatically so the change becomes the new desired state.

## Configuration

```yaml
advanced:
    # Minutes to wait between polls (0 to disable, default: 0)
    group_bind_cooldown: 10

    # Remove groups/bindings found on the device but not in the configuration (default: false)
    group_bind_remove_unexpected: false

    # Seconds to wait between polling each device, to reduce network load (default: 2)
    group_bind_throttle: 2
```

All settings are optional and live under `advanced` in your `configuration.yaml`.

::: tip TIP
The interview-based sync and periodic polling are both controlled by `group_bind_cooldown`. Set it to any value greater than 0 to enable the feature.
:::

### Handling unexpected entries

When the extension finds groups or bindings on the device that are not in the configuration, the behavior depends on `group_bind_remove_unexpected`:

- **`false`** (default): the unexpected entry is added to the configuration and the UI is updated to reflect reality. The device is not modified.
- **`true`**: the unexpected entry is removed from the device so it matches the configuration.

```yaml
advanced:
    group_bind_remove_unexpected: true
```

::: warning ATTENTION
Use `group_bind_remove_unexpected: true` with care. If another system or manual process is managing groups/bindings outside of Zigbee2MQTT, enabling removal will undo those changes on the next poll.
:::

### Tuning the throttle

The `group_bind_throttle` setting controls how many seconds to wait between polling each device. The default of 2 seconds is a reasonable balance for most networks. On large networks (100+ devices), you may want to increase this to avoid congestion. On small networks, you can reduce it or set it to `0` to poll as fast as possible.

## Example

A typical configuration for a network where you want devices to be automatically restored after re-pairing:

```yaml
advanced:
    group_bind_cooldown: 30
    group_bind_remove_unexpected: false
    group_bind_throttle: 2
```

This restores groups and bindings immediately when a device is re-interviewed, polls every 30 minutes to catch any drift, and adds any unexpected entries to the configuration.
