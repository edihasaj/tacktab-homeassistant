# Tacktab for Home Assistant

Control [Tacktab](https://tacktab.com) wall tablets from Home Assistant.
Tacktab is a kiosk browser for Android and iOS that pins a tablet to one web page,
such as a Home Assistant dashboard. This integration turns the screen on and off,
changes the page, sets brightness and reports the battery.

Tacktab finds its way into Home Assistant by itself: with the remote control API
on, the tablet advertises itself on your network and Home Assistant offers to add
it. You only type the API password.

For guided setup instructions that an AI agent can follow, see
[Tacktab's setup guide](https://tacktab.com/agent-ready.md).

## What you get

| Entity | What it does |
| --- | --- |
| Screen (switch) | Off switches the display off, or blacks the screen out and dims it when Tacktab is not allowed to (see below). On wakes it. A tap on the tablet also wakes it. The `off_mode` attribute is `display` or `dim`. |
| Brightness (number) | Screen brightness, 0 to 100 %. Unknown means Tacktab follows the system brightness. |
| Page (text) | The page Tacktab shows. Set it to open another address. |
| Reload page (button) | Reloads the page. |
| Battery (sensor) | Battery level. |
| Charging (binary sensor) | Whether the tablet is charging. |
| App version (diagnostic sensor) | The Tacktab version on the tablet. |
| Announcements (notify) | Android and iOS 1.2 or later. Speaks a message through the tablet after announcements are enabled in Tacktab. |

The integration polls every 10 seconds. Each command's answer is the new state,
so the dashboard updates straight away.
Wi-Fi tablets sometimes miss a poll. The entities keep their last state through
short gaps and become unavailable only after 60 seconds without an answer.

## Requirements

- Tacktab 1.0.1 or later for discovery. Tacktab 1.0.0 works too, added by address.
- Tacktab 1.0.2 or later for a real display off on Android.
- Optional spoken announcements require Tacktab 1.2.0 or later on Android or
  iOS and this integration’s 1.2.0 update. Both mobile releases are available
  in their stores. Older apps keep their existing controls and do not gain an
  Announcements entity.
- The remote control API is a Tacktab Pro feature. Pro is a one-time purchase and
  has a free 24-hour trial.
- The tablet and Home Assistant on the same network.

### Native Assist voice

Home Assistant Core 2026.10 or later can pair Tacktab's native Assist bridge
from the tablet's Voice settings. First add **Tacktab** in Home Assistant and
choose **Voice satellite bridge (free)** as the setup mode; then pair from the tablet.
The first pairing uses an administrator HA
login and creates a separate voice-only device entry; it does not enable the
remote-control HTTP API, use its password, or require Tacktab Pro. Each tablet
has a primary satellite and may add a secondary satellite, each with its own
Assist pipeline selection and conversation context. Voice remains locally
gated by the tablet's microphone permission and Voice setting.

Integration 1.3.0 prepares the Tacktab 1.3 mobile update with tablet-local wake
detection and native timers. It does not add those capabilities to an older
installed app. Optional [realtime conversations](docs/realtime.md)
relay audio through your Home Assistant to OpenAI, xAI or Gemini. The existing
Assist pipeline remains available without a realtime provider key.

The free bridge adds canonical `assist_satellite.announce`, conversation and
question actions, authoritative timers and per-slot assistant selection. It
can observe compatible HA speakers through protocol 2 while keeping protocol 1
local playback compatible. The Pro HTTP remote API remains separate.

Each paired tablet also gets a **Voice turn** sensor (`idle`, `realtime` or
`assist`, with the tablet's device, name and area as attributes), so
automations can tell which tablet is talking even while its satellite entity
stays idle. Every timer fires a `tacktab_voice_timer` Home Assistant event, and
realtime conversations start with the tablet's name and area so unnamed
requests use the right room. See [docs/voice.md](docs/voice.md) and
[docs/realtime.md](docs/realtime.md) for fields and examples.

### Fleet profile

With several tablets, keep their voice settings in step. Home Assistant stores
one **fleet voice profile** (wake word and sensitivity, appearance and skins,
conversation display, timers, chimes). On each tablet's device, turn on
**Follow fleet voice profile** and pick which groups to follow; a followed
tablet receives changes as they are made, and any opted-in tablet can **push**
its own settings to the fleet from the app. Conflicting edits are refused with a
revision check. Per-device settings (arbitration offset, microphone gain, name,
area, pipelines, outputs, credentials) are never shared. Requires an app that
supports it; older apps are unaffected. See [docs/voice.md](docs/voice.md#fleet-voice-profile).

## Set up Tacktab

1. In Tacktab, press and hold the top-left corner for 3 seconds to open Settings.
2. Under Remote control, select Generate, then Copy and Save. Keep the password
   for Home Assistant. Tacktab needs at least 8 characters; a generated one is 20.
3. Turn on Remote control API. Tacktab shows the tablet's address underneath.
4. Android only, optional: next to Screen off, select Allow. Without it, "off"
   dims the screen to black instead of switching the display off. A tablet set
   up as device owner (Tacktab's full lock) can already switch it off.
5. Optional on Android and iOS: under Voice and announcements, enable Spoken
   announcements. This adds an
   Announcements notification entity after the next 10-second poll. It only
   enables speech output; it does not enable or grant microphone access.

## Install

### HACS

1. HACS, three-dot menu, Custom repositories. Add
   `https://github.com/edihasaj/tacktab-homeassistant` as an Integration.
2. Install Tacktab, then restart Home Assistant.

### Manually

Copy `custom_components/tacktab` into your Home Assistant `config/custom_components/`
folder and restart.

## Add a tablet

Home Assistant shows "Discovered: Tacktab" under Settings, Devices & services.
Select Add and enter the API password. To add one by hand, choose Add integration,
Tacktab, and enter the address and password from Tacktab's settings.

If you change the password in Tacktab, Home Assistant asks for the new one.

If the router gives a tablet a new address, nothing needs reserving. When a
tablet stops answering, Home Assistant looks it up by its Tacktab ID in the
network announcements (at most once a minute), checks the ID at the new address,
and saves it. The tablet must have Tacktab open with the Remote control API on;
an iPad announces itself only while Tacktab is in the foreground.

## Examples

Sleep the kitchen panel at night and wake it in the morning:

```yaml
automation:
  - alias: Kitchen panel sleeps at night
    triggers:
      - trigger: time
        at: "23:30:00"
    actions:
      - action: switch.turn_off
        target:
          entity_id: switch.kitchen_tablet_screen

  - alias: Kitchen panel wakes up
    triggers:
      - trigger: time
        at: "06:30:00"
    actions:
      - action: switch.turn_on
        target:
          entity_id: switch.kitchen_tablet_screen
```

Show the camera page when the doorbell rings:

```yaml
automation:
  - alias: Doorbell shows the camera
    triggers:
      - trigger: state
        entity_id: binary_sensor.doorbell
        to: "on"
    actions:
      - action: switch.turn_on
        target:
          entity_id: switch.hallway_tablet_screen
      - action: text.set_value
        target:
          entity_id: text.hallway_tablet_page
        data:
          value: http://homeassistant.local:8123/dashboard-door/camera
```

Speak a reminder through a supported Android tablet or iPad. Messages are trimmed, must not be
empty, and are limited to 500 Unicode code points:

```yaml
automation:
  - alias: Laundry is ready
    triggers:
      - trigger: state
        entity_id: binary_sensor.washing_machine_complete
        to: "on"
    actions:
      - action: notify.send_message
        target:
          entity_id: notify.kitchen_tablet_announcements
        data:
          message: The laundry is ready.
```

## The API

The integration uses Tacktab's local HTTP API on port 7979, documented at
https://tacktab.com/api/. You can call it from anything else too.

## Security

- Every call needs the password as `Authorization: Bearer <password>`. A password
  in the address (`?password=`) is refused.
- After 5 wrong passwords from one address, Tacktab refuses that address for 30
  seconds, doubling up to 15 minutes. Home Assistant then shows "Too many wrong
  passwords". Other addresses are not affected.
- Requests from a web page (they carry an `Origin` header) are refused, so a
  website open on another device cannot control the tablet.
- The API is plain HTTP on your local network. Keep it there: do not forward port
  7979 on your router.

## Development

```sh
uv sync --locked --group test
uv run --locked --group test pytest -q -p no:logging
```

## License

MIT. Tacktab itself is a separate app by Applifyer, LLC.
