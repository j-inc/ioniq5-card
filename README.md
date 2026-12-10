## Disclaimer
This was a quick project built by Claude, and by downloading you agree to use at your own risk and that you are solely responsible for any consequences that result from the adoption of code that has not been manually reviewed.

# Ioniq 5 Card

A compact, mobile-friendly Home Assistant dashboard card for EVs that use the
[Hyundai / Kia Connect](https://github.com/Hyundai-Kia-Connect/kia_uvo) (`kia_uvo`) integration.
Its look is inspired by [Bubble Card](https://github.com/Clooos/Bubble-Card): pill shapes, soft
surfaces and theme-aware colours, with a warm accent.

![Charging, light and dark](docs/preview-charging.webp)
![Low battery with alerts, light and dark](docs/preview-alerts.webp)

**Features**

- **Finds your car's entities automatically** from the `kia_uvo` integration, even if you've
  renamed them. Anything your Bluelink / Kia Connect account doesn't report is hidden.
- **Range, status and car image** at the top: charging power, Ready, Climate on, Plugged in or
  Parked · location.
- **Battery bar in Bubble Card's slider style**, with a charge-limit marker and an
  "80% by 9:40 PM" estimate. It turns coral at 20% or below.
- **Charging animations:** a light sweeps across the battery bar, the car glows from underneath, the
  charge port pulses and the numbers count up. All motion turns off when "reduce motion" is set
  on the device.
- **Headlights and taillights in dark mode,** with the headlamp beam shining across the range and the
  text casting soft shadows.
- **Status buttons** for warnings (open doors, tires, key fob, fluids), lock, climate, 12V
  battery, location, temperature, odometer, battery health and last update. Tap any button for
  its details.
- **Refresh button** that pulls the latest status Hyundai/Kia already has (`kia_uvo.update`). It
  never sends a *force* update, which would wake the car and drain its 12V battery.
- **No runtime dependencies:** one JavaScript file with the icons built in.

> Not affiliated with or endorsed by Hyundai, Kia or the Bubble Card project.
> "Hyundai" and "IONIQ" are trademarks of their respective owners.

## Requirements

You need Home Assistant 2024.8 or newer and the `kia_uvo` integration, set up and reporting your
vehicle. See **[docs/SETUP.md](docs/SETUP.md)** for every dependency, installation step and
troubleshooting tip.

## Installation

### HACS (custom repository)

1. In HACS (now called Marketplace), open ⋮ → **Custom repositories**.
2. Add this repository's URL with the type **Dashboard**.
3. Find **Ioniq 5 Card**, download it, then reload the browser.

HACS adds the dashboard resource for you.

### Manual

1. Copy `dist/ioniq5-card.js` to `/config/www/ioniq5-card.js`.
2. Go to **Settings → Dashboards → ⋮ → Resources → Add resource**, enter
   `/local/ioniq5-card.js?v=1.1.0` and choose **JavaScript module**.
3. Hard-refresh the browser.

### Optional car image

The card ships with a simple built-in drawing. To use your own picture, put a transparent PNG or
WebP side view in `/config/www/` and point `image:` at it. `examples/ioniq5.webp` is a sample
whose lamp positions match the example config below.

## Quick start

```yaml
type: custom:ioniq5-card
```

With a custom image:

```yaml
type: custom:ioniq5-card
image: /local/ioniq5.webp
car_position: left
headlight_position: 95.3% 50.9% 5%
taillight_position: 4.3% 41.4%
charge_port_position: 8.4% 43.1%
lights: auto
```

## Configuration

Every option is optional.

| Option | Default | Description |
|---|---|---|
| `name` | the car's name in HA | Label above the status line |
| `device` | first `kia_uvo` vehicle found | Device ID of the car to show, if you have several |
| `prefix` | detected | Fallback entity prefix, e.g. `ioniq_5` for `sensor.ioniq_5_ev_battery_level` |
| `image` | built-in drawing | URL of a transparent side-view image |
| `car_position` | `right` | `left` puts the car on the left and the text on the right |
| `headlight_position` | built-in drawing only | `x% y% [width%]` on the image; separate several lamps with commas |
| `taillight_position` | built-in drawing only | `x% y% [width%]` |
| `charge_port_position` | built-in drawing only | `x% y%`; glows when plugged in and pulses while charging |
| `lights` | `auto` | `auto` (follows dark mode), `on` or `off` |
| `accent_color` | `#e8964a` | Battery fill, charging glow, status dot, active buttons |
| `chips` | all, in the order below | Which status buttons to show, and in what order |
| `aux_battery_warning` | `60` | The 12V button turns red below this % |
| `show_ok` | `false` | Also show "All closed", "Tires OK", and Health when it has no value |
| `debug` | `false` | Shows a table of every entity the card looks for and its state |
| `entities` | auto | Override individual entities (see below) |

### Status buttons (`chips`)

`alerts`, `lock`, `climate`, `aux_battery`, `location`, `outside_temp`, `odometer`, `soh`, `updated`

- **`alerts`:** open doors, liftgate, hood, sunroof or windows; a charge port left open while
  unplugged; tire pressure, key fob battery, washer fluid and brake fluid warnings. These only
  appear when something is wrong, unless `show_ok` is on.
- **`climate`:** only appears while climate control or defrost is running.
- **`updated`:** shows how long ago the car last reported. Tapping it calls `kia_uvo.update`.

### Entity overrides

Normally you don't need these. If auto-detection picks the wrong entity or misses one, set it
here, using only the lines you need. The IDs shown are examples; use your own.

```yaml
entities:
  battery: sensor.my_car_ev_battery_level
  range: sensor.my_car_ev_range
  charging: binary_sensor.my_car_ev_battery_charge
```

<details>
<summary>All entity names you can override</summary>

| Slot | Entity (usual suffix) |
|---|---|
| `battery` | `sensor.*_ev_battery_level` |
| `range` / `total_range` | `sensor.*_ev_range` / `sensor.*_total_driving_range` |
| `charging` / `plugged` | `binary_sensor.*_ev_battery_charge` / `*_ev_battery_plug` |
| `charge_time` / `charge_power` | `sensor.*_estimated_charge_duration` / `*_ev_charging_power` |
| `limit_ac` / `limit_dc` | `number.*_ac_charging_limit` / `*_dc_charging_limit` |
| `lock` / `unlocked` | `lock.*_door_lock` / `binary_sensor.*_locked` |
| `climate_on` / `set_temp` / `defrost` | `binary_sensor.*_air_conditioner` / `sensor.*_set_temperature` / `binary_sensor.*_defrost` |
| `engine` | `binary_sensor.*_engine` |
| `aux_battery` / `aux_fault` | `sensor.*_car_battery_level` / `binary_sensor.*_12v_battery_fault` |
| `outside_temp` / `odometer` / `soh` | `sensor.*_outside_temperature` / `*_odometer` / `*_ev_battery_state_of_health` |
| `tires` / `smart_key` / `washer` / `brake_fluid` | `binary_sensor.*_tire_pressure_all` / `*_smart_key_battery_warning` / `*_washer_fluid_warning` / `*_brake_fluid_warning` |
| `location` / `geocode` / `updated` | `device_tracker.*_location` / `sensor.*_geocoded_location` / `sensor.*_last_updated_at` |
| `door_fl` `door_fr` `door_rl` `door_rr` | `binary_sensor.*_front_left_door` … |
| `trunk` `hood` `sunroof` `charge_port` | `binary_sensor.*_trunk` / `*_hood` / `*_sunroof` / `*_ev_charge_port` |
| `win_fl` `win_fr` `win_rl` `win_rr` | `binary_sensor.*_front_left_window` … |

</details>

### Styling

Set these in your theme, or with [card-mod](https://github.com/thomasloven/lovelace-card-mod).
The card also follows Bubble Card's variables if your theme sets them.

| Variable | Default | Controls |
|---|---|---|
| `--ev-accent` | `#e8964a` | Same as `accent_color` |
| `--ev-low` | `#e0604c` | Battery fill at 20% or below |
| `--ev-warn` | `#e0604c` | Warning buttons |
| `--ev-text-width` | `108px` | Width of the text column; the car fills the rest |
| `--bubble-border-radius` | `32px` | Card corner rounding |
| `--bubble-main-background-color` | theme secondary background | Card background (a faint warm tint is mixed in) |
| `--bubble-secondary-background-color` | card background | Battery bar and button backgrounds |
| `--bubble-sub-button-background-color` | same as above | Button background only |
| `--bubble-sub-button-border-radius` | `17px` | Button rounding |
| `--bubble-border`, `--bubble-box-shadow` | none | Card border and shadow |

```yaml
card_mod:
  style: |
    :host { --ev-text-width: 120px; --ev-accent: #d98a4e; }
```

### Positioning lamps on your own image

Positions are percentages of the image, measured from its top-left corner:

- `x` is the distance across, `y` the distance down, and the optional third value is the lamp's
  width.
- The headlight beam points away from the centre of the car on its own, so it works whichever
  way the car faces.
- Set `lights: on` while you adjust the positions so the lamps stay visible.

## Development

```bash
npm install          # installs @mdi/js, used only at build time
npm run build        # writes dist/ioniq5-card.js from src/ioniq5-card.js
```

Open `dev/preview.html` in a browser to see the card with mock data in several states, in light
and dark themes. Some browsers block local files from loading each other; if the preview stays
blank, serve the folder instead, e.g. `npx serve .`, then open `/dev/preview.html`.

## License

MIT. See [LICENSE](LICENSE). Icons are from [Material Design Icons](https://pictogrammers.com/library/mdi/)
(Apache-2.0); see [NOTICE](NOTICE).
