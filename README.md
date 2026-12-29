# SuperFreq

**Broadcasting on a different frequency.**

An audiodivergent DIY network audio bridge for ESPHome, Sendspin and Music Assistant.

Conceived and software-prototyped in two hours of AuDHD-powered hyperfocus, because listening to a record in another room apparently required designing an open-source network audio bridge.

## Project status

**Early prototype — firmware compiled, hardware testing pending.** The original ESP32-WROOM-32 prototype successfully registered both a Sendspin player and a line input at a reduced capture sample rate, but ran out of internal memory during audio operation. The revised ESP32-S3 configuration compiles successfully under ESPHome 2026.12.2. The new board, ADC and DAC have been ordered; end-to-end audio has not yet been verified.

## What is SuperFreq?

SuperFreq is intended to connect existing analog audio equipment to a local multiroom audio system, without replacing working speakers or running audio cables between rooms.

- Stereo analog line-in from a turntable with a phono preamp, CD player, cassette deck or other line-level source.
- Sendspin source role for sending audio to Music Assistant.
- Sendspin player role for synchronized playback through existing powered speakers or an amplifier.
- Both roles on one ESP32-S3 using separate I²S buses.
- Native ESPHome components, ESP-IDF, and no custom firmware components or external audio-streaming services.

The initial goal is simultaneous 48 kHz stereo capture and playback at 16-bit transport resolution; 24-bit transport is a future validation step.

## How SuperFreq differs

SuperFreq is designed as an analog audio bridge, rather than just a network speaker or a standalone line-in transmitter. A single standard ESP32-S3 board with separate ADC and DAC modules is intended to act as both a Sendspin source and a synchronized player. Music Assistant routes the captured audio back to the local speakers, to other rooms, or to both, and the same player can also receive other Music Assistant audio.

| Project | Approach |
| --- | --- |
| [SendspinZero](https://github.com/RealDeco/SendspinZero) | Compact receiver and playback variants, plus a dedicated source configuration for analog input. | 
| [ESP32 Line-In Stream](https://github.com/drewgourley/esp32-linein-stream) | Combines input and playback, with a custom HTTP/WAV streaming component and experimental native Sendspin source configurations. The latter also support signal-triggered playback. |
| **SuperFreq** | A minimal, combined source/player configuration using native ESPHome components, standard ADC/DAC modules and an ESP32-S3 with 8 MB PSRAM. |

The distinction is the combination of hardware, simplicity and intended use, not a claim to have invented two-way Sendspin audio. SuperFreq prioritizes a single YAML configuration, no custom streaming component or separate HTTP audio endpoint, explicit memory diagnostics, and synchronized playback through Music Assistant instead of a local analog bypass. Automatic line-in detection with persistent, Home Assistant-adjustable sensitivity is on the roadmap. The combined 48 kHz stereo audio path and long-running stability remain to be tested.

## Architecture

```mermaid
flowchart LR
    A[Line-level source] --> B[PCM1808 ADC]
    B -->|I2S input| C[ESP32-S3]
    C -->|Sendspin source / Wi-Fi| D[Music Assistant]
    D -->|Sendspin player / Wi-Fi| C
    C -->|I2S output| E[PCM5102A DAC]
    E --> F[Local speakers or amplifier]
    D --> G[Other synchronized players]
```

Local playback of a shared input is intended to return through Music Assistant, so it can be synchronized with the other players. A direct analog bypass is not part of the current design.

## Hardware

| Component | Specification |
| --- | --- |
| MCU | ESP32-S3-N16R8 (16 MB flash, 8 MB octal PSRAM) |
| ADC | PCM1808 stereo I²S module |
| DAC | PCM5102A stereo I²S module |
| Connections | Line-level stereo input and output, wiring, suitable USB power supply |
| Enclosure | To be designed after hardware validation |

### Proposed signal wiring

| Module | Signal | ESP32-S3 GPIO |
| --- | --- | --- |
| PCM1808 | MCLK / SCKI | 4 |
| PCM1808 | BCLK / BCK | 5 |
| PCM1808 | LRCLK / LRCK | 6 |
| PCM1808 | DOUT | 7 |
| PCM5102A | BCLK / BCK | 15 |
| PCM5102A | LRCLK / LCK | 16 |
| PCM5102A | DIN | 17 |

The ADC is intended to operate as an I²S slave with the MCU providing the master clock (256 × 48 kHz). The DAC is intended to operate in three-wire I²S mode without a separate MCLK. This is a preliminary signal map, **not a verified module power or jumper wiring guide**. Verify the exact module's voltage requirements, jumpers, clock mode and common ground before connecting it. A raw phono cartridge requires a suitable phono preamp, and the DAC line output needs powered speakers or an amplifier.

## Firmware

The current configuration is [superfreq.yaml](superfreq.yaml). It retains the original prototype device hostname, `aux-io`, and configures both audio roles together.

1. In ESPHome Device Builder (tested compilation with 2026.12.2), create a new device using the supplied YAML.
2. Supply your own Wi-Fi and API encryption secrets in your local secrets.yaml. The expected secret names are wifi_ssid, wifi_password and aux_io__encryption_key; never commit secrets.yaml.
3. Confirm that your board has 16 MB flash and 8 MB octal PSRAM. PSRAM initialization is required by this configuration.
4. Validate and compile; flash the S3 by USB for the first installation.
5. Check the boot log for PSRAM initialization, Sendspin startup and the diagnostic sensors.
6. With a compatible Music Assistant release (2.11.0b4 or newer for Sendspin 1.0.0-rc1), enable Sendspin support, discover and pair the device, and check for the player and live input. Select the live input on the desired player or group.

Device names and secret references can be changed for multiple units. Keep network access limited to trusted devices; review Sendspin pairing and unpaired access before enabling line-in on a shared network.

## Why the ESP32-S3?

Our WROOM prototype advertised its Sendspin service over mDNS but refused TCP connections to port 8928 because the audio allocations failed before the listener could start. Reducing the playback buffer and then capture to 16 kHz let the server start, but did not leave sufficient heap for reliable audio operation. The S3 design restores the 1 MB playback buffer and 48 kHz capture, enables PSRAM-backed task stacks and decoder-transfer memory, and exposes separate internal-heap and PSRAM diagnostics. The new hardware is intended to address the actual allocation failures rather than mask the discovery symptom.

Diagnostic entities include heap free, minimum free heap, largest free block, heap fragmentation, PSRAM free, loop time, Wi-Fi signal (dB and percent), uptime, device information and reset reason.

## Roadmap

- [x] Identify and diagnose WROOM memory limitations.
- [x] Compile the revised S3 firmware.
- [ ] Verify PSRAM and listener startup on the new hardware.
- [ ] Validate PCM1808 input and PCM5102A output independently.
- [ ] Test simultaneous capture and synchronized playback across rooms.
- [ ] Implement automatic line-in signal detection with an adjustable, persistent threshold in Home Assistant and debounce for brief gaps. Use native Sendspin signal reporting to let Music Assistant automatically start and stop playback on the local SuperFreq player, another player, or a configured speaker group. Validate noise-floor calibration, false triggers, startup latency and continuous ADC resource usage.
- [ ] Evaluate 24-bit transport, audio quality, latency and long-running stability.
- [ ] Document verified wiring, module settings and printable enclosure.

## Resources and related projects

- [ESPHome Sendspin hub](https://esphome.io/components/sendspin/)
- [ESPHome Sendspin media source](https://esphome.io/components/media_source/sendspin/)
- [Sendspin](https://www.sendspin-audio.com/)
- [Music Assistant](https://www.music-assistant.io/)
- [ESP32 Line-In Stream](https://github.com/drewgourley/esp32-linein-stream) and [SendspinZero](https://github.com/RealDeco/SendspinZero): related community projects worth exploring.

Contributions, ideas and hardware test results are welcome. The initial firmware and wiring are a work in progress, not a finished product.
