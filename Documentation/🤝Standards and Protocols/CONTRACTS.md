# Contracts: INSTRUMENT.Spectrum

← [Repo README](../../README.md)

Paths that start with `_komand/` or name another stack are in the parent repository or in the APK.audio tree. Line numbers are as of this page.

## `thing.json` (authored)

| Field | Value here |
|---|---|
| `family` | `Spectrum` |
| `folder` | `INSTRUMENT.Spectrum` |
| `roles` | inputs, metering, monitoring |
| `about` | Spectrum analysers: a trace on screen and markers on it. |

Read by `_komand/family_sdk_docs.py` (`_komand/family_sdk_docs.py:391`) and by WEB.OsApi at `/api/instrument/families`.

## Family entry in the parent `manifest.json`

- `tab` = `0_Spectrum`. The leading digit fixes the port lane (`_komand/generate_device_apis.py:159`).
- `bim.models`: 29 keys that map a model name to a BIM part.

## `<Model>.gui` (model record)

Schema: `_komand/schemas/gui.schema.json`. Required: `model`, `manufacturer`, `type`, `notes`. Keys used in this family: `model`, `manufacturer`, `type`, `notes`, `vocabulary`, `description`, `channels`, `unverified`, `provenance`, `domains`.
`manufacturer`, `type` and `notes` must agree with `_komand/knownDevices.json` (`_komand/generate_device_apis.py:75`).

## `<Model>.komand` (command table)

Schema: `_komand/schemas/komand.schema.json` and `command.schema.json`. Top level: `model`, `family`, `set`, `do`, `rig`, `nab`.
Each command: `scpi`, `description`; optional `scpiFast`, `arg`, `args`, `returns`, `group`, `subsystem`, `notes`, `unverified`, `alias_of`, `retired`, `retired_because`, `model_only`, `utopia`.
The AUDIO.komand agent loads the file (`AUDIO.komand/src/repository.rs:121`).

| Table | set | do | rig | nab | unverified | retired |
|---|---:|---:|---:|---:|---:|---:|
| HPE4411A | 9 | 8 | 3 | 8 | 0 | 0 |
| N9340B | 145 | 53 | 3 | 115 | 264 | 0 |
| N9342CN | 9 | 8 | 3 | 8 | 0 | 0 |

## `<Model>.api.json` (generated)

Top level: `api_version`, `model`, `family`, `manufacturer`, `notes`, `inherited_from`, `service`, `transport`, `verb_mapping`, `summary`, `endpoints`. Do not edit it.

| Model | Port | Commands from | get | set | nab | rig | do |
|---|---:|---|---:|---:|---:|---:|---:|
| 8560A | 15000 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| 8560E | 15001 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| 8561E | 15002 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| 8562E | 15003 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| 8563E | 15004 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| 8564E | 15005 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| 8565E | 15006 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| 8566B | 15007 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| 8568B | 15008 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| 8590 Series | 15009 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| DSA815-TG | 15010 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| DSA832 | 15011 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| E4401B | 15012 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| E4407B | 15013 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| FPC1000 | 15014 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| FPC1500 | 15015 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| FSH4 | 15016 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| FSV3000 | 15017 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| HPE4411A | 15018 | own table | 4 | 9 | 8 | 3 | 8 |
| N9000B | 15019 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| N9010B | 15020 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| N9020B | 15021 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| N9030B | 15022 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| N9040B | 15023 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| N9340B | 15024 | own table | 101 | 145 | 115 | 3 | 53 |
| N9342CN | 15025 | own table | 4 | 9 | 8 | 3 | 8 |
| N9912A | 15026 | `N9340B` | 87 | 142 | 101 | 3 | 53 |
| N9918A | 15027 | `N9340B` | 87 | 142 | 101 | 3 | 53 |

The port is `15000 + 0 * 100 + model index` (`_komand/generate_device_apis.py:115`). It is an address in the specification. No per-model process listens on it.

### HTTP (served by WEB.OsApi)

- `GET /api/instrument/api?model=<Model>&family=Spectrum`: the whole command surface.
- `GET /api/instrument/Spectrum/<Model>`, `…/<verb>/<command>`, `…/health`: descriptions only.
- `GET /api/instrument/status?protocol=visa&resource=…`: one discovered box and its write topic.
- `POST /api/instrument/send`: one SCPI command; the reply returns in the response.
- Each `api.json` also names `/ws/instrument/Spectrum/<Model>` and `/run/apk/instruments/Spectrum.<Model>.sock` (`_komand/generate_device_apis.py:195`).

### Instrument transport (outbound)

VISA resource templates for LAN, raw socket, HiSLIP, GPIB, USB and serial. Socket ports: raw SCPI 5025, HiSLIP 4880, VXI-11 111, telnet 5024 (`_komand/generate_device_apis.py:138`).

## Bus (MQTT)

| Topic | Direction | Retained | Payload |
|---|---|---|---|
| `APK.audio/Gui/Komands/Spectrum/<Command>` | in | no | `{"command": …}` or a control value |
| `<control>/config` | in | as the panel sends it | `komand_handler`: `enable`, `komand_type`, `command`, `model`, `input_name`, `target` |
| `APK.audio/System/Protocols/visa/Device/Spectrum/<Model>/<Dev>/Write` | out to the box | no | SCPI text |
| `…/<Dev>/Reading/<command>` | out | yes | the split reply |
| `APK.audio/System/Gui/Panels/<device>` | out | yes | the stamped panel |

KOMAND never acts on a retained publish (`AUDIO.komand/src/mqtt.rs:10`). The device root is defined at `PLUGIN.VISA/SRC/src/bus_topics.rs:28`. Panels are published at `ORCHESTRATOR.hunter.VISA/src/instruments/present.rs:183`.

## Panel files (`gui/`)

Files: `Spectrum.cad.json`, `Spectrum.dxf`, `Spectrum.json`, `Spectrum.probe.json`.

- `Spectrum.json`: an OCA-style tree (`OcaBin`, `OcaBlock`, fields). The orchestrator stamps it once per device.
- `.cad.json`, `.probe.json`, `.dxf`: the drawing, its probe points and the DXF export.
- Commands that the panel files name: `Do_Initiate_Continuous`, `Read_IDN`, `Reset_Device`, `Set_Averaging`, `Set_Averaging_State`, `Set_Center_Freq_MHz`, `Set_Continuous_Mode`, `Set_Marker_State`, `Set_Marker_X_position`, `Set_Power_Attenuation`, `Set_RBW`, `Set_Reference_Level`, `Set_Span_Frequency`, `Set_Start_Freq_MHz`, `Set_Stop_Freq_MHz`, `Set_Sweep_time`, `Set_Trace_Mode`, `Set_VBW`, `Set_VBW_Auto`, `bandwidth_settings`, `marker_all`, `trace_data_1`, `trace_data_2`, `trace_data_234`, `trace_data_3`, `trace_data_4`, `trace_data_all`, `trace_settings`.

The panels and tables come from the BIM part (ROAD-3565). `generate_panels.py --check` in DATABASE.server.BIM compares them.
At the time of this page it reports these files as different from BIM: `N9340B/N9340B.komand`. A regeneration would replace them.

## Checks

- `python3 _komand/generate_device_apis.py --check`
- `python3 _komand/family_sdk_docs.py --check Spectrum`
- `_komand/check.sh` runs all checks of the library.

## External standards

- SCPI-99: header paths, short forms and the `;` path rule (`_komand/scpi_paths.py`).
- IEEE 488.2: common commands such as `*IDN?`; `*IDN?` goes last in a stacked message.
- VISA resource strings for LAN, GPIB, USB and serial.
