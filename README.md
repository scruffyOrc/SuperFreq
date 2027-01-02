# SuperFreq

**Broadcasting on a different frequency.**

An audiodivergent DIY Sendspin audio bridge for ESPHome and Music Assistant. Conceived and software-prototyped in two hours of AuDHD-powered hyperfocus, because listening to a record in another room apparently required designing an open-source network audio bridge.

*Plug the thing into the thing, so you never have to unplug the thing from the thing to plug the thing into the other thing.* 🤣

## Project status

**Working breadboard prototype — January 1, 2027.** The ESP32-S3-N16R8, WM8782S stereo ADC and PCM5102A stereo DAC have been tested together with ESPHome 2026.12.3 and ESP-IDF. The [firmware](superfreq.yaml) is the actual configuration used for the bench test, not a proposed configuration.

- Stereo analog line-in capture and PCM network transmission at 48 kHz, 16-bit stereo (32-bit ADC capture slots).
- Network reception through the PCM5102A and synchronized multi-room playback.
- Simultaneous input streaming and local network playback, including independent audio streams.
- Local digital passthrough with a Home Assistant switch: ADC → ESP32 → DAC without sending captured audio to Music Assistant.
- Now-playing metadata and onboard RGB status indication.
- Initial local passthrough test: nearly two minutes of logged playback with all converted data accepted by the DAC buffer and zero reported dropped bytes. This measures buffer writes, not DAC underruns or long-term clock drift.

Long-duration validation, the physical illuminated button, carrier PCB and enclosure remain in development.

## What is SuperFreq?

Connect an existing line-level source (turntable with phono preamp, CD player, tape deck, or other audio device) and powered speakers or an amplifier once. Then select how the audio is routed without moving cables.

- **Local passthrough:** listen to the analog input on the attached speakers without Music Assistant.
- **Network transmitter:** send the analog input to Music Assistant for playback in another room or across a group of speakers.
- **Network receiver:** play Music Assistant audio through the attached speakers.
- **Combined network operation:** transmit and receive concurrently, either returning the same synchronized stream or receiving unrelated audio.

SuperFreq uses native ESPHome components and YAML automations; no custom external streaming component or cloud service is required.

## How SuperFreq differs

SuperFreq is an analog audio bridge rather than only a network speaker or a standalone input transmitter. A standard ESP32-S3 with separate ADC and DAC modules implements both Sendspin roles, plus selectable local digital passthrough.

| Related project | Approach |
| --- | --- |
| [SendspinZero](https://github.com/RealDeco/SendspinZero) | Compact receiver/playback variants and a dedicated analog source configuration. |
| [ESP32 Line-In Stream](https://github.com/drewgourley/esp32-linein-stream) | Input/playback configurations including a custom HTTP/WAV streaming component and experimental native Sendspin source configurations with signal-triggered playback. |
| SuperFreq | One native ESPHome configuration for simultaneous source/player roles, standard ADC/DAC modules, direct local PCM routing, RGB status, and memory diagnostics. |

This is a difference in implementation and intended use, not a claim to have invented two-way Sendspin audio. Related projects evolve; see their repositories for their latest capabilities.

## Architecture

```mermaid
flowchart LR
  IN[Analog line-in] --> ADC[WM8782S ADC]
  ADC --> ESP[ESP32-S3]
  ESP <-->|Sendspin over Wi-Fi| MA[Music Assistant]
  MA --> ROOMS[Other players / groups]
  ESP --> DAC[PCM5102A DAC]
  DAC --> OUT[Powered speakers / amplifier]
```

In network mode, audio from the ADC goes through Music Assistant. When the local player is part of the same playback group, its returned stream is synchronized with other players. In local mode, firmware shuts down Sendspin and forwards captured PCM directly to the DAC buffer. Local mode is digital passthrough, not an unpowered analog bypass.

## Hardware

These links identify the modules used on the breadboard, not guaranteed equivalents for every board sold under the same chip name.

| Component | Specification / part used |
| --- | --- |
| MCU | [ESP32-S3-N16R8 development board](https://www.amazon.com/dp/B0H7B6SN7G) — 16 MB flash, 8 MB octal PSRAM |
| ADC | [WM8782S stereo I²S ADC module](https://www.amazon.com/dp/B0D7NBKVTQ) — RCA / 3.5 mm line-in |
| DAC | [PCM5102A stereo I²S DAC module](https://www.amazon.com/dp/B08YNJGSN4) — onboard 3.5 mm line-out |
| Other | Breadboard, 2.54 mm headers/jumper wires, suitable regulated 5 V USB power supply |
| Planned | Illuminated WS2812 momentary pushbutton, carrier PCB, USB-C breakout, printable enclosure |

### Working breadboard prototype

![SuperFreq working breadboard prototype with ESP32-S3, PCM5102A DAC and WM8782S ADC](docs/breadboard.webp)

The actual three-module prototype used for the audio input, synchronized playback and local passthrough tests.

### Wiring schematic (breadboard prototype)

![SuperFreq module-level wiring schematic](docs/wiring.svg)

The schematic shows the current three-module prototype, not the unfinished carrier PCB. Pin names refer to the silkscreen on the listed modules; use the ESP32's GPIO labels, not arbitrary header pin numbers.

| Signal | ESP32-S3 | Module pin | Direction |
| --- | --- | --- | --- |
| ADC master clock | GPIO4 | WM8782S MCLK | ESP → ADC |
| ADC bit clock | GPIO5 | WM8782S BICK | ESP → ADC |
| ADC word clock | GPIO6 | WM8782S LRCK | ESP → ADC |
| ADC sample data | GPIO7 | WM8782S DATA | ADC → ESP |
| DAC bit clock | GPIO15 | PCM5102A BCK | ESP → DAC |
| DAC word clock | GPIO16 | PCM5102A LCK / LRCK | ESP → DAC |
| DAC sample data | GPIO17 | PCM5102A DIN | ESP → DAC |
| DAC system clock | GND | PCM5102A SCK | Ground for three-wire I²S |
| Power | 5 V supply rail | ADC VCC; DAC VIN | Common regulated 5 V |
| Ground | GND | ADC GND / DGND; DAC GND | Common ground |

#### Module setup

Disconnect power before soldering or changing configuration straps.

**ESP32-S3 N16R8**

- The prototype uses the ESP32's onboard USB port for power and the board's 5 V header to feed the two audio modules. On this specific dev board the **IN/OUT** solder bridge must be configured to supply 5 V at the header from USB; confirm the behavior and direction against your actual board before connecting the modules. Verify the voltage with a meter. Do not assume other clones use the same bridge.
- Bridge the onboard **RGB** solder pads to enable the GPIO48 WS2812 on this board.
- Use a regulated USB source with adequate current for the combined load; measure the actual load, especially before powering from a PC. Do not connect two unrelated 5 V sources to a common rail or drive 5 V into a GPIO. All I²S signals are 3.3 V logic.

**WM8782S ADC**

- Select **slave** and **24-bit** on the two DIP switches using the module silkscreen. The ESP32 supplies MCLK, BICK and LRCK. Set the sample-rate selector to **48K** (on the pictured module the 48K selector shunt joins the rate-common and 48K positions). The onboard 24.576 MHz oscillator output must be disconnected from MCLK in slave mode; do not install the oscillator-to-MCLK shunt. Check isolation before connecting GPIO4.
- Leave the format straps in standard Philips I²S (not left- or right-justified). The ADC is a 24-bit device; the firmware captures using 32-bit I²S slots, then converts to 16-bit PCM for transmission or local output.
- Input is stereo **line level**. Use a suitable phono preamp for a raw turntable cartridge; choose the turntable's LINE setting if available.

**PCM5102A DAC**

- Set up for three-wire standard I²S: SCK connected to ground, BCK/LCK/DIN driven by the ESP32. The DAC derives its internal system clock from BCK.
- Check the module's solder pads: FMT low (I²S), XSMT high (unmuted), DEMP low (de-emphasis off), FLT selected as desired. This board family may arrive with pads unconfigured; confirm actual H/L connections with the silkscreen and continuity checks, rather than relying on pad-number assumptions.
- Use its built-in 3.5 mm line output to powered speakers or an amplifier. It is not a speaker power amplifier. Start with downstream volume low.

See the [WM8782 documentation](https://www.cirrus.com/products/wm8782) and [PCM5102A datasheet](https://www.ti.com/lit/ds/symlink/pcm5102a.pdf) for chip-level details; module-specific straps differ.

## Firmware and setup

The supplied [superfreq.yaml](superfreq.yaml) keeps the tested hostname `aux-io` and friendly name `AUX I⁄O` (a Unicode fraction slash, not the reserved ASCII URL separator).

1. In ESPHome Device Builder (tested with **2026.12.3**), create a device using the supplied YAML. Use the ESP32-S3 with 16 MB flash and 8 MB octal PSRAM; PSRAM initialization is required.
2. Set your own secrets in your local `secrets.yaml`: `wifi_ssid`, `wifi_password`, `aux_io__encryption_key`. Never commit that file or actual credentials.
3. Validate, compile and flash by USB initially. Check PSRAM and Sendspin listener startup in the logs.
4. Add the device to Home Assistant's ESPHome integration. This exposes the Local Passthrough switch, restart button, media player, metadata and diagnostics.
5. In a Music Assistant version that supports the Sendspin source and player roles, find the new Sendspin device and set it up with audio input enabled. Prefer secure pairing; if automatic discovery or pairing fails, manual add by IP worked on the prototype. The ESPHome listener is TCP 8928; the Music Assistant server normally uses 8927. Keep mDNS and the applicable ports reachable on your trusted LAN.
6. In Music Assistant, select the SuperFreq **Line-in** live source on the desired player or group. For synchronized playback on multiple speakers, add them to the same active group. Starting the input independently on another target moved it off the earlier target during bench testing.

> **Wi-Fi power saving:** `power_save_mode: none` is deliberately retained. On our bench, disabling Wi-Fi power saving and rebooting resolved an initial constant hiss / failure of the input stream. The exact causal mechanism wasn't established. An intermittent Wi-Fi association issue on this particular board is still being investigated separately.

The tested YAML retains its bench pairing configuration; review the Sendspin unpaired-access policy and require trusted network access. Do not use an unpaired audio input for sensitive capture. For additional devices, change the hostname, friendly name and secret references as needed, and review the LED metadata matching described below.

## Controls and LED status

Switch **Local Passthrough ON** in Home Assistant to stop Sendspin, release the network audio paths, and start ADC-to-DAC forwarding. Switch **OFF** to stop local capture/playback and re-enable Sendspin. Network mode is the default on reboot. SuperFreq is temporarily unavailable in Music Assistant in local mode, but ESPHome remains accessible over Wi-Fi while connected.

The onboard LED and eventual front-panel illuminated button use this color scheme:

| Color | Meaning |
| --- | --- |
| Dim white | Connected and idle |
| Amber | Connecting or local hardware starting |
| Green | Local passthrough (ADC and DAC running) |
| Turquoise | Receiving network audio |
| Blue | Transmitting line-in audio |
| Magenta | Transmitting line-in and receiving its own stream |
| Red | Local audio mode-switching error |
| Yellow | Transmitting line-in while receiving independent audio |

Active brightness is 80%; idle white is 40%. The combined-stream distinction uses title/artist metadata together with streaming and playback states. Music Assistant reported `Line-in` with an empty artist when playing the local input directly, and the originating device name when grouped. The tested configuration recognizes the prototype's name variants; if renaming the device, adapt the artist comparisons in the YAML. Metadata can be stale, absent, or ambiguous, so this is a heuristic rather than a protocol-level source identity guarantee.

Local mode does not use Music Assistant for the audio path. For prolonged offline operation, validate ESPHome's Wi-Fi/API reboot timeouts and the physical button before relying on unattended offline use.

## Why ESP32-S3?

The original ESP-WROOM-32 advertised mDNS on TCP 8928 but failed to start its listener when the combined audio allocations exceeded available internal memory. Reducing the playback buffer and capture to 16 kHz let the listener start. The ESP32-S3 configuration restores the 1 MB playback buffer and 48 kHz stereo capture using PSRAM-backed stacks and decode memory. The upgraded board has verified source and player operation.

Diagnostics include free/minimum heap, largest free block, heap fragmentation, PSRAM free, loop time, RSSI (dB and percent), uptime, device information and reset reason. In local mode the log reports received, written and dropped PCM bytes about every five seconds. Typical stable bench values:

```text
ADC: 1923072 B | DAC: 961536 B | Dropped: 0 B
```

The 32-bit capture is reduced to 16-bit output; the small interval variation is consistent with callback boundaries. Long-duration buffer/clock and recovery testing is ongoing.

## Roadmap

- [x] Diagnose original WROOM memory limitations.
- [x] Validate ESP32-S3 PSRAM and Sendspin listener startup.
- [x] Verify WM8782S line-in and PCM5102A playback independently.
- [x] Verify simultaneous transmission, reception and synchronized group playback.
- [x] Implement local digital passthrough, Home Assistant mode switch and RGB indication.
- [x] Expose now-playing metadata and document module-level wiring.
- [ ] Test long-duration stability, mode transitions and network-loss/recovery scenarios.
- [ ] Make metadata-based input matching configurable and investigate more robust source identity.
- [ ] Implement physical WS2812 momentary button and front-panel LED.
- [ ] Finish, fabricate and verify carrier PCB and USB breakout; publish KiCad source.
- [ ] Finalize enclosure and publish editable Fusion (.f3d) and printable files.
- [ ] Implement automatic line-in signal detection with an adjustable, persistent threshold and debounce. Validate noise floor, false triggers, startup latency and resource use.
- [ ] When automatic line-in detection is enabled and a valid signal is detected, automatically activate the line-in stream and begin playback on a user-configured Music Assistant player or player group (including SuperFreq itself if selected), without manually starting playback.
- [ ] Evaluate 24-bit transport, audio quality and latency.
- [ ] Explore a standalone local transmitter/receiver system and speaker groups without Music Assistant, with optional ESP32 touchscreen controls.

## Resources

- [ESPHome Sendspin hub](https://esphome.io/components/sendspin/)
- [ESPHome Sendspin media source](https://esphome.io/components/media_source/sendspin/)
- [ESPHome Sendspin text sensors](https://esphome.io/components/text_sensor/sendspin/)
- [Sendspin](https://sendspin-audio.com/)
- [Music Assistant](https://www.music-assistant.io/)
- [ESP32 Line-In Stream](https://github.com/drewgourley/esp32-linein-stream) and [SendspinZero](https://github.com/RealDeco/SendspinZero)

Contributions, ideas and hardware test results are welcome. SuperFreq is a personal DIY prototype, not a finished commercial product.
