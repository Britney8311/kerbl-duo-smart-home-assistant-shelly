[README.md](https://github.com/user-attachments/files/36612067/README.md)
# Kerbl Duo Smart chicken door with Home Assistant and Shelly

This guide documents one working setup that opens a Kerbl Duo Smart chicken door at sunrise and closes it 30 minutes after sunset. Two Shelly 1 Gen3 relays simulate the door controller's external open and close buttons.

[Deutsche Version](README.de.md)

> This is a community guide based on one installation. It is not official Kerbl or Shelly documentation. Check the labels and manual for your exact hardware revision before wiring anything.

## Tested setup

- Kerbl Duo Smart controller with terminals labelled `OPEN`, `GND`, and `CLOSE` (as shown on the board used for this setup)
- Two Shelly 1 Gen3 relays, one for opening and one for closing
- Home Assistant with the Shelly integration
- Two Home Assistant scripts: `Hühnerklappe auf` and `Hühnerklappe ab`
- Two Home Assistant sun-triggered automations

The Kerbl controller is operated through its external button inputs. A brief potential-free contact between `OPEN` and `GND` starts opening; a brief contact between `CLOSE` and `GND` starts closing. These actions were tested on the pictured board revision.

**Terminal labels vary:** Kerbl documentation and board revisions may show `V` instead of `GND`. Do not assume those labels are interchangeable. Follow the markings and instructions for your own controller.

## Wiring overview

Each Shelly 1 Gen3 relay provides a potential-free contact between terminals `I` and `O`. The contact has no fixed polarity for this button-input use.

| Relay | Shelly relay terminals | Kerbl controller terminals |
|---|---|---|
| Open | `I` and `O` | `OPEN` and `GND` |
| Close | `I` and `O` | `CLOSE` and `GND` |

In this installation, each Shelly is powered from 230 V AC at `L` and `N`. The Kerbl button wires connect only to the Shelly relay terminals `I` and `O`. Leave `SW` and `12V` unused in this wiring arrangement. Never connect the Shelly's mains supply to the Kerbl button terminals.

The Kerbl power adapter shown in the installation is rated 12 V DC, 2 A and powers the Kerbl controller. It is separate from the Shelly supply.

> **Electrical safety:** Wiring at 230 V must be done by a qualified electrician. Isolate the circuit before work and verify it is de-energized. Keep the Shelly in a dry, suitably protected location. Do not copy this wiring to a different Shelly model or Kerbl board revision without checking both manuals.

## Add the Shellys to Home Assistant

1. Open **Settings → Devices & services**.
2. Add the Shelly integration, or configure the devices if Home Assistant discovered them.
3. Name the relays clearly, for example `Kerbl Open` and `Kerbl Close`.
4. Identify each switch entity from its wiring to `OPEN` or `CLOSE`. Do not identify it by wire colour.

## Create the button-pulse scripts

Each script turns its relay on briefly and then turns it off, simulating a momentary button press. Use explicit **Turn on** and **Turn off** actions; do not use **Toggle**.

### Open script: `Hühnerklappe auf`

1. Turn on the switch entity for the relay connected to `OPEN`–`GND`.
2. Wait 1 second.
3. Turn off the same switch entity.

### Close script: `Hühnerklappe ab`

Use the same sequence with the relay connected to `CLOSE`–`GND`.

## Create the automations

Create two automations in **Settings → Automations & scenes → Automations**.

### Open at sunrise

- Trigger: **Sunrise**, with no offset
- Action: **Turn on script** → `Hühnerklappe auf`

### Close 30 minutes after sunset

- Trigger: **Sunset**
- Offset: **After** `00:30:00`
- Action: **Turn on script** → `Hühnerklappe ab`

Home Assistant calculates sun events from the configured home location. Check the location under **Settings → System → General**.

## Test the setup

1. Run each script individually and watch the door.
2. Confirm that `Hühnerklappe auf` opens the door and `Hühnerklappe ab` closes it.
3. Run each automation manually to check its action.
4. Confirm the closing trigger is set to **After sunset** with an offset of exactly 30 minutes.
5. Confirm both automations are enabled.

## Limitations

- This controls the door through its external button inputs. It is not a native Kerbl Home Assistant integration.
- Home Assistant sees the Shelly relay state, not whether the door physically reached its fully open or closed position.
- This wiring applies only to the photographed controller board labelled `OPEN`–`GND`–`CLOSE`.
- If you also enable the Kerbl controller's own time or light-sensor automation, test how it interacts with the Home Assistant button pulses.

## Sources

- [Shelly 1 Gen3: manufacturer specifications and guide](https://www.shelly.com/de/products/shelly-1-gen3)
- [Kerbl Duo Smart: product information and manuals](https://www.kerbl.com/de/produkt/automatische-huehnertuer-duo-smart-1059643)
- [Home Assistant: Scripts](https://www.home-assistant.io/integrations/script/)
- [Home Assistant: Sun integration](https://www.home-assistant.io/integrations/sun/)

## Repository details

Suggested repository name: `kerbl-duo-smart-home-assistant-shelly`

Suggested description: `A tested Home Assistant setup for controlling a Kerbl Duo Smart chicken door with two Shelly 1 Gen3 relays.`

Suggested topics: `home-assistant`, `shelly`, `kerbl`, `chicken-coop`, `automation`, `smart-home`
