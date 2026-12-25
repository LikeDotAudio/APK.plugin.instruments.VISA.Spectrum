# Architecture — INSTRUMENT.Spectrum

← [Manual and Artifacts](INDEX.md)

28 models, 3 command tables, ports 15000 to 15027.

```
INSTRUMENT.Spectrum/
  thing.json          roles on the bench (authored)
  gui/                Spectrum.cad.json Spectrum.dxf Spectrum.json Spectrum.probe.json
  <Model>/            <Model>.gui and <Model>.api.json ; with a table also .komand, .scpi.json, commands_tree.md, SOURCES.md
  Documentation/      wiki; SDK.md and SDK/ are generated
```

Models: 8560A, 8560E, 8561E, 8562E, 8563E, 8564E, 8565E, 8566B, 8568B, 8590 Series, DSA815-TG, DSA832, E4401B, E4407B, FPC1000, FPC1500, FSH4, FSV3000, HPE4411A, N9000B, N9010B, N9020B, N9030B, N9040B, N9340B, N9342CN, N9912A, N9918A.

## Flow

1. DATABASE.server.BIM holds one part for each model. Its panel generator writes the files here.
2. `_komand/generate_device_apis.py` writes each `api.json` from the model table, or from the donor `N9340B`.
3. The images of NODE.BareMetal, DISCOVERY.Engine and WEB.OsApi copy the library.
4. The orchestrator stamps one panel for each discovered box and publishes it retained.
5. A press reaches KOMAND on the bus. KOMAND writes SCPI to the write topic of the box. The VISA plugin does the exchange.
6. KOMAND publishes the reply retained under `Reading/<command>`.

## SDK pages

`_komand/family_sdk_docs.py` writes `README.md`, `SDK.md` and one page for each model. The box connectors on each page come from the BIM part.
