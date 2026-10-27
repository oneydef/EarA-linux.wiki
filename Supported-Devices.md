# Supported Devices

EarA targets the compatible Nothing/CMF Bluetooth Classic RFCOMM protocol family. A listed feature is based on known protocol support; it is not a guarantee that every firmware and Linux distribution has been tested.

| Product | Base | Audio | ANC | EQ / bass | Gestures | QA status |
|---|---:|---|---|---|---|---|
| Nothing Ear (1) | B181 | host Bluetooth | yes, no adaptive | presets | yes | untested |
| Nothing Ear (stick) | B157 | host Bluetooth | limited | yes | yes | untested |
| Nothing Ear (2) | B155 | host Bluetooth | full + personal ANC | yes | yes | untested |
| Nothing Ear (a) | B162 | **tested** | full | presets + bass | yes | **reference device** |
| Nothing Ear (2024) | B171 | host Bluetooth | full | yes + bass | yes | untested |
| Nothing Ear (open) | B174 | host Bluetooth | no | limited | limited | untested |
| CMF Buds | B168 | host Bluetooth | listening mode | listening + bass | yes | untested |
| CMF Buds Pro | B163 | host Bluetooth | yes | yes | yes | untested |
| CMF Buds Pro 2 | B172 | host Bluetooth | yes | listening + bass | yes | untested |
| CMF Buds 2 | B179 | **tested** | high/off/transparency | 7 presets + custom EQ | untested | battery/ANC/EQ confirmed |
| CMF Buds 2 Plus | unknown | host Bluetooth | provisional | provisional | provisional | awaiting hardware confirmation |
| CMF Neckband Pro | B164 | host Bluetooth | yes | limited | limited | untested |
| Ear (3) / newer | unknown | unknown | unknown | unknown | unknown | needs device report |

Audio codecs such as AAC, LDAC, and LHDC are provided by the host Bluetooth stack, adapter, and distribution. EarA cannot add a codec that PipeWire/PulseAudio does not expose.

## Help confirm a model

Run:

```bash
eara --json status
```

Then open a [Device support report](https://github.com/oneydef/EarA-linux/issues/new?template=device_support.yml) with your distribution, firmware, and a checklist of working controls. Redact the Bluetooth address and most of the serial number before posting publicly; retain only the model/SKU prefix when it is needed for detection.

The source-of-truth matrix also lives in [LINEUP.md](https://github.com/oneydef/EarA-linux/blob/main/LINEUP.md).
