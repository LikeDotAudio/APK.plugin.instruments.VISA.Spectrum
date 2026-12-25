# Development ideas — INSTRUMENT.Spectrum

← [Notes and Ideas](INDEX.md)

These are directions that the code and its history show. They are not a plan. Roadmap items live only in the APK.audio `roadmap.htm`.

## Traces as data

Each GET TRACE button publishes a trace that the panel draws and the recorder can store.

## Frequency presets

`_datasets/spectrum_presets.json` in the parent holds named spans for broadcast bands.

## One panel, one vocabulary

The two small tables lack many names that the panel uses. A shared set of names would let one panel drive all three tables without borrowing.
