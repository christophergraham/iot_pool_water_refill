# Adding it to Home Assistant with ESPHome

## 1. Install the ESPHome add-on

1. In Home Assistant, go to **Settings → Add-ons → Add-on Store**.
2. Search for **ESPHome Device Builder**, open it and press **Install**.
3. Press **Start**, turn on **Show in sidebar**, then open **ESPHome** from the sidebar.

## 2. Add your WiFi details

1. In ESPHome, press **Secrets** (top right).
2. Make sure it contains your WiFi name and password:

   ```yaml
   wifi_ssid: "your-wifi-name"
   wifi_password: "your-wifi-password"
   ```

3. Press **Save**.

## 3. Create the device

1. Press **+ New Device**, then **Continue**.
2. Name it `pool-level` and press **Next**.
3. Choose **ESP32**. If it shows an encryption key, you can skip it.
4. On the new **pool-level** card, press **Edit**.
5. Delete everything in the editor and paste in the whole of [`esphome/pool-level.yaml`](../esphome/pool-level.yaml).
6. Press **Save**.

## 4. First install (over USB)

The first install has to go over a USB cable. After that, updates go over WiFi.

1. Plug the ESP32 into the computer you're viewing Home Assistant on, with a USB data cable rather than a charge-only one.
2. On the **pool-level** card, press **⋮ → Install → Plug into this computer**. This needs Chrome or Edge.
3. Pick the ESP32's port and wait for it to compile and upload. The first compile takes a few minutes.

If **Plug into this computer** isn't offered, choose **Manual download**, save the file, then go to https://web.esphome.io in Chrome, press **Connect**, pick the port and choose **Install**.

Unplug the ESP32 from the computer and put it back on the perfboard.

## 5. Add it to Home Assistant

1. Power the board from the 12V plugpack.
2. Go to **Settings → Devices & services**. Home Assistant should show **Discovered: pool-level**.
3. Press **Configure**, then **Submit**.

You'll then have these entities:

| Entity | What it does |
|---|---|
| **Distance** | radar to the far-wall waterline, in cm, unfiltered |
| **Height Above Water** | radar height above the water, in cm, worked out from Distance and Far Wall Distance, averaged over 5 minutes. It goes UP as the pool drops. Auto Top-Up uses this |
| **Water Level** | the radar's own level reading. Ignore it when the radar is angled |
| **Fill Valve** | switch to open or close the valve by hand |
| **Auto Top-Up** | switch to turn the automatic filling on or off |
| **Start Fill Above** | the valve opens when Height Above Water stays above this for 2 minutes |
| **Stop Fill Below** | the valve closes when Height Above Water drops below this |
| **Max Fill Time** | safety cut-off, in minutes |
| **Fill Lockout** | on if the safety cut-off fired |
| **Reset Fill Lockout** | button that clears the lockout |
| **Installation Height** | radar setting. Leave it alone |
| **Radar Max Range** | radar setting, in metres (factory 10). Set it just past the far wall (**6** for a 5 m pool) so it ignores the ~9 m false echo |
| **Far Wall Distance** | flat distance from the radar to the far wall, in cm |
| **Known Height Above Water** | your tape-measured radar height above the water, used by the Calibrate button |
| **Calibrate Far Wall Distance** | button that works out Far Wall Distance from the current reading and Known Height Above Water |

## 6. Aim the radar and set the fill levels

Calm water is a mirror, so a radar angled at open water gets nothing back. Instead, aim at the **waterline of the far pool wall**. The water surface and the wall make a 90° corner, and a corner sends the beam straight back to the radar, like a cat's-eye reflector.

1. Seen from above, point the radar **square to the far wall**, not across it at a slant.
2. Tilt it down so the beam hits the waterline on that wall, or just below it. Keep the lens on.
3. Set **Radar Max Range** to just past the far wall (6 for a 5 m pool).
4. Watch **Distance**. It should settle near the straight-line distance to the waterline (about 513 cm for a wall 5 m away with the radar 114 cm up). Nudge the aim until it's steady.
5. Tape-measure the radar's height above the water and put it in **Known Height Above Water**. Press **Calibrate Far Wall Distance**. **Height Above Water** should now match your tape measurement.

At 5 m, each 1 cm the pool drops only moves Distance by about 2 mm, which is why Height Above Water is averaged over 5 minutes. A closer wall gives a bigger change.

Then set the fill levels, using **Height Above Water**:

1. With the pool at the level you want, note **Height Above Water**. Say it reads 114.0.
2. Set **Stop Fill Below** to that number (114.0).
3. Set **Start Fill Above** about 2–3 cm higher (116.5). **Start Fill Above must always be bigger than Stop Fill Below**, otherwise Auto Top-Up won't run.
4. Set **Max Fill Time** to a bit longer than a normal top-up takes. 60 minutes is the default.
5. Turn on **Auto Top-Up**.

## 7. Updates later

Change the YAML in ESPHome, press **Save**, then **⋮ → Install → Wirelessly**.

## Optional: get a notification if the safety cut-off fires

Go to **Settings → Automations → Create → Edit in YAML** and paste this. Change `notify.mobile_app_your_phone` to your phone's notify service.

```yaml
alias: Pool top-up lockout
triggers:
  - trigger: state
    entity_id: binary_sensor.pool_level_fill_lockout
    to: "on"
actions:
  - action: notify.mobile_app_your_phone
    data:
      message: "Pool top-up hit the max fill time and locked out. Check for a leak, then press Reset Fill Lockout."
```
