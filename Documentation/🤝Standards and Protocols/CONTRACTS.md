# Contracts: INSTRUMENT.Spectrum

Every entry, one by one: [Command tables](COMMAND-TABLES.md).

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

## Model folders

A model is a folder that holds `<Model>.gui`. This family has 28. Every folder has `<Model>.gui` and `<Model>.api.json`; the table lists the other files.

| Model | Other files |
|---|---|
| `HPE4411A` | `HPE4411A.komand`, `HPE4411A.scpi.json`, `commands_tree.md` |
| `N9340B` | `N9340B.komand`, `N9340B.scpi.json`, `SOURCES.md`, `commands_tree.md` |
| `N9342CN` | `N9342CN.komand`, `N9342CN.scpi.json`, `commands_tree.md` |

`<Model>.scpi.json` is the SCPI tree of the model (`_komand/schemas/scpi.schema.json`, checked by `_komand/scpi_paths.py`). Keys used here: `bench`, `manual`, `model`, `optional`, `roots`, `unresolved`.

## Argument and reply vocabulary of the command tables

- `arg` / `args` keys: `kind`, `max`, `min`, `unit`, `values`.
- argument `kind` values: `block`, `bool`, `enum`, `integer`, `numeric`, `string`, `unknown`.
- `returns` keys: `count`, `fields`, `function_code`, `separator`, `type`, `unit`; `returns.type` values: `AARD`, `BLOCK`, `BOOL`, `CRD`, `ERROR`, `HOYI`, `NR1`, `NR3`.
- `utopia` marks (the `UTOPIA` stacked read, `_komand/generate_device_apis.py:450`): none.

## Panel field contract

Keys and values that the files in `gui/` carry, with the line of the first use in that file. The reader column names one place in the code that uses the key.

### `gui/Spectrum.cad.json` (365 lines)

- Widget `type`: `OcaBin` :3, `OcaTable` :12.
- Bus topics: `APK.audio/Gui/CaptureDrawing/Spectrum/groups` :128 (and 4 more under `APK.audio/Gui/CaptureDrawing/Spectrum/`); `APK.audio/System/CapturePoints/Spectrum/<serial>/<terminal>` :44 (and 5 more under `APK.audio/System/CapturePoints/Spectrum/`).

### `gui/Spectrum.json` (6683 lines)

- Widget `type`: `DynamicGraph` :25, `OcaBin` :3, `OcaBlock` :14, `OcaFold` :643, `OcaSeparator` :6606, `_GuiAcquireLoop` :503, `_GuiActuator` :208, `_GuiButtonToggle` :1970, `_GuiButtonToggler` :1970, `_GuiCheckbox` :3939, `_GuiDropDownOption` :678, `_GuiFaderHorizontal` :1430, `_GuiKnob` :1444, `_Horizontal_with_dial_Value` :1381, `_Label` :4039, `_TextInput` :6661, `_Value` :582.
- `komand_type`: `do` :677, `nab` :240, `set` :94.
- `sub_path`: `Amplitude` :690, `Bandwidth` :1806, `Frequency` :36, `Markers` :3909, `Spectrum` :6601, `Trace` :24.
- `command`: `Do_Initiate_Continuous` :6027, `Read_IDN` :6618, `Reset_Device` :6563, `Set_Averaging` :6146, `Set_Averaging_State` :6146, `Set_Center_Freq_MHz` :3253, `Set_Continuous_Mode` :5963, `Set_Marker_State` :3971, `Set_Marker_X_position` :4019, `Set_Power_Attenuation` :1511, `Set_RBW` :1915, `Set_Reference_Level` :691, `Set_Span_Frequency` :3324, `Set_Start_Freq_MHz` :3411, `Set_Stop_Freq_MHz` :3475, `Set_Sweep_time` :3143, `Set_Trace_Mode` :5046, `Set_VBW` :2381, `Set_VBW_Auto` :3060, `bandwidth_settings` :1849, `marker_all` :3910, `trace_data_1` :45, `trace_data_2` :42, `trace_data_234` :42, `trace_data_3` :51, `trace_data_4` :54, `trace_data_all` :39, `trace_settings` :94.
- `readback`: `Frequency_settings` :3256, `amplitude_settings` :694, `bandwidth_settings` :1849, `marker_all` :3910, `trace_settings` :94.
- `input_name`: `count_int` :6525, `db_value` :1512, `dbm_value` :692, `hz_value` :1916, `mode_string` :5047, `s_value` :3144, `state_bool` :3061.
- `converter`: `bool` :3061, `bool_to_int` :3062, `float` :693, `int` :227, `khz_to_hz` :2948, `mhz_to_hz` :1917, `string` :5047.
- Listen names: `Frequency_settings/center` :3278, `Frequency_settings/span` :3342, `Frequency_settings/start` :3429, `Frequency_settings/stop` :3493, `amplitude_settings/attenuation` :1684, `amplitude_settings/rlevel` :1377, `bandwidth_settings/auto` :3065, `bandwidth_settings/resolution` :1960, `bandwidth_settings/time` :3188, `bandwidth_settings/video` :2431, `marker_all/state_1` :3979, `marker_all/state_2` :4153, `marker_all/state_3` :4325, `marker_all/state_4` :4497, `marker_all/state_5` :4669, `marker_all/state_6` :4841, `marker_all/x_1` :4031, `marker_all/x_2` :4200, `marker_all/x_3` :4372, `marker_all/x_4` :4544, `marker_all/x_5` :4716, `marker_all/x_6` :4888, `marker_all/y_1` :4066, `marker_all/y_2` :4238, `marker_all/y_3` :4410, `marker_all/y_4` :4582, `marker_all/y_5` :4754, `marker_all/y_6` :4926, `trace_data_1/samples_1` :90, `trace_data_1/start` :45, `trace_data_1/stop` :65, `trace_data_2/samples_2` :114, `trace_data_2/start` :48, `trace_data_2/stop` :68, `trace_data_234/samples_2` :117, `trace_data_234/samples_3` :144, `trace_data_234/samples_4` :171, `trace_data_234/start` :42, `trace_data_234/stop` :62, `trace_data_3/samples_3` :141, `trace_data_3/start` :51, `trace_data_3/stop` :71, `trace_data_4/samples_4` :168, `trace_data_4/start` :54, `trace_data_4/stop` :74, `trace_data_all/samples_1` :87, `trace_data_all/samples_2` :111, `trace_data_all/samples_3` :138, `trace_data_all/samples_4` :165, `trace_data_all/start` :39, `trace_data_all/stop` :59, `trace_settings/average_count` :6535, `trace_settings/average_state` :6154, `trace_settings/continuous` :5968, `trace_settings/mode_1` :94, `trace_settings/mode_2` :121, `trace_settings/mode_3` :148, `trace_settings/mode_4` :175.

### `gui/Spectrum.probe.json` (187 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :12, `OcaTable` :36, `_GuiSweepStatus` :22.
- HTTP endpoints: `/api/discovery/sweep` :27, `/api/poke` :62.
- Bus topics: `APK.audio/Gui/CapturePoints/Spectrum` :40; `APK.audio/System/CapturePoints/Poke` :63; `APK.audio/System/CapturePoints/Spectrum/<serial>/<terminal>` :122 (and 5 more under `APK.audio/System/CapturePoints/Spectrum/`); `APK.audio/System/CapturePoints/Sweep` :26.

| Key | First use | A reader |
|---|---|---|
| `command` | `gui/Spectrum.json:243` | `AUDIO.komand/src/models.rs:31` |
| `converter` | `gui/Spectrum.json:245` | `AUDIO.komand/src/models.rs:35` |
| `enable` | `gui/Spectrum.json:240` | `AUDIO.komand/src/models.rs:25` |
| `endpoint` | `gui/Spectrum.probe.json:27` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/special/SweepStatus/SweepStatus.jsx:44` |
| `input_name` | `gui/Spectrum.json:244` | `AUDIO.komand/src/models.rs:33` |
| `komand_awaits` | `gui/Spectrum.json:505` | `ORCHESTRATOR.hunter.VISA/src/instruments/panel_template/bind_readout.rs:71` |
| `komand_domain` | `gui/Spectrum.json:3280` | `ORCHESTRATOR.hunter.VISA/src/instruments/panel_template/domains.rs:20` |
| `komand_handler` | `gui/Spectrum.json:239` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/MqttProvider.jsx:82` |
| `komand_hydrate_unit` | `gui/Spectrum.json:601` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/useMqttState.jsx:213` |
| `komand_listen` | `gui/Spectrum.json:39` | `ORCHESTRATOR.hunter.VISA/src/instruments/panel_template/bind_readout.rs:57` |
| `komand_nab_on_load` | `gui/Spectrum.json:443` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/useMqttState.jsx:112` |
| `komand_readout` | `gui/Spectrum.json:6669` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/useMqttState.jsx:144` |
| `komand_type` | `gui/Spectrum.json:241` | `AUDIO.komand/src/models.rs:27` |
| `komand_valid_when` | `gui/Spectrum.json:4033` | `WEB.Frontend-Assets/SRC/FrontEnd/frameLayout/FieldComponent.jsx:174` |
| `params` | `gui/Spectrum.json:3975` | `AUDIO.komand/src/models.rs:92` |
| `poke` | `gui/Spectrum.probe.json:61` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:168` |
| `readback` | `gui/Spectrum.json:694` | `AUDIO.komand/src/models.rs:50` |
| `refresh` | `gui/Spectrum.cad.json:118` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:196` |
| `source` | `gui/Spectrum.cad.json:119` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaSchematicRail.jsx:36` |
| `stream` | `gui/Spectrum.probe.json:63` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:409` |
| `sub_path` | `gui/Spectrum.json:242` | `AUDIO.komand/src/models.rs:29` |
| `trigger_only` | `gui/Spectrum.json:6028` | none found by name in the FrontEnd, orchestrator or KOMAND sources |

KOMAND converters are `mhz_to_hz`, `hz_to_mhz`, `khz_to_hz`, `hz_to_khz`, `v_to_mv`, `mv_to_v`, `bool_on_off`, `bool_to_int`, `bool_off_on`, `bool_1_0` (`AUDIO.komand/src/converters.rs`, `converter_power` and `apply_converter`). These names in the panel are not converters, so KOMAND passes the value through and logs a warning: `bool`, `float`, `int`, `string`.

## Audit coverage

Read (2026-12-24): `thing.json`, this page, and the parent library's Python tools, Rust crate and schemas. The 3 command table(s), the files in `gui/` and the `.scpi.json` files were analysed by script (keys, counts, values, line numbers), not read line by line; samples were read by eye. `<Model>.gui` and `api.json` files: counts and keys by script, a sample read. Not read: `README.md` (generated), `commands_tree.md`, most `SOURCES.md`, `.dxf` drawings and any spreadsheet.
