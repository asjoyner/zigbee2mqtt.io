---
sidebarDepth: 1
---

# Group/Bind Enforcement

The group/bind enforcement feature periodically polls your devices and reconciles their group memberships and bindings with your Zigbee2MQTT configuration. This is useful for catching silent device resets where groups or bindings are lost without notification.

```yaml
advanced:
    # Poll interval in minutes (0 to disable, default: 0)
    group_bind_poll_interval: 10
```

## How it works

When enabled, Zigbee2MQTT will periodically query each device for its actual group memberships and binding table, then compare them to what is configured.

### First run (capture)

On the first poll after enabling, for each device that does not yet have `groups` or `binds` in its configuration, the extension captures the device's current state into the configuration as the source of truth. This means you don't need to manually specify every existing group and binding — the extension learns them automatically.

### Subsequent polls (enforce)

On subsequent polls, the extension compares each device's actual state against its configuration:

- **Missing groups/bindings**: if a group or binding is in the configuration but not on the device (e.g. after a device reset), it is re-added automatically.
- **Unexpected groups/bindings**: if a group or binding is on the device but not in the configuration, it is logged. Optionally, it can be removed (see [Removing unexpected entries](#removing-unexpected-entries) below).

### UI changes

When you add or remove a device from a group through the Zigbee2MQTT frontend or MQTT, the configuration is updated automatically so the change becomes the new desired state.

## Configuration

```yaml
advanced:
    # Poll interval in minutes (0 to disable, default: 0)
    group_bind_poll_interval: 10

    # Remove groups/bindings found on the device but not in the configuration (default: false)
    group_bind_remove_unexpected: false

    # Seconds to wait between polling each device, to reduce network load (default: 2)
    group_bind_throttle: 2
```

All settings are optional and live under `advanced` in your `configuration.yaml`.

### Removing unexpected entries

By default, groups and bindings found on the device but not in the configuration are only logged. To have them automatically removed, set:

```yaml
advanced:
    group_bind_remove_unexpected: true
```

::: warning ATTENTION
Use this with care. If another system or manual process is managing groups/bindings outside of Zigbee2MQTT, enabling removal will undo those changes on the next poll.
:::

### Tuning the throttle

The `group_bind_throttle` setting controls how many seconds to wait between polling each device. The default of 2 seconds is a reasonable balance for most networks. On large networks (100+ devices), you may want to increase this to avoid congestion. On small networks, you can reduce it or set it to `0` to poll as fast as possible.

For reference, each device poll involves two network queries (group membership + binding table), so total poll time is approximately `(throttle + query_latency) * number_of_devices`.

## Example

A typical configuration for a network where you want to catch device resets and enforce the configured state:

```yaml
advanced:
    group_bind_poll_interval: 30
    group_bind_remove_unexpected: false
    group_bind_throttle: 2
```

This polls every 30 minutes, re-adds any missing groups or bindings, and logs (but does not remove) unexpected entries.
