[README (1).md](https://github.com/user-attachments/files/36620092/README.1.md)
# Kerbl Duo Smart: Schedule a chicken coop door by sunrise and sunset

[Deutsche Version](README.de.md)

My coop sits in the shade. Instead of relying on the light level at the coop, I let Home Assistant calculate the local times. The door opens at sunrise and closes 30 minutes after sunset.

## Before you start

You already have two working Home Assistant scripts: one to open the door and one to close it. This guide does not cover electrical connections. If your installation needs changes, have a qualified electrician check the interface and installation.

## Create two Home Assistant automations

In **Settings → Automations & scenes**, create one automation for each action:

1. **Open:** Use the **Sun → Sunrise** trigger with no offset. Run your open script.
2. **Close:** Use the **Sun → Sunset** trigger with an offset of **+00:30:00**. Run your close script.

Check that Home Assistant has the right location and time zone. If you prefer to open 20 minutes after sunrise, set the opening offset to **+00:20:00** without changing the closing automation.

### Alternative: YAML

Use each block in a separate automation. Replace the example script names with your own entity IDs.

```yaml
triggers:
  - trigger: sun
    event: sunrise
actions:
  - action: script.coop_open
```

```yaml
triggers:
  - trigger: sun
    event: sunset
    offset: "+00:30:00"
actions:
  - action: script.coop_close
```

## Watch the first run

Watch the first automatic opening and closing to make sure the door moves in the intended direction and completes its travel. A successful script run confirms the command ran, not the physical position of the door. If the door still uses its own clock or light sensor, check that the two schedules do not conflict.

[Home Assistant: Sun](https://www.home-assistant.io/integrations/sun/) · [Automation triggers](https://www.home-assistant.io/docs/automation/trigger/#sun-trigger)
