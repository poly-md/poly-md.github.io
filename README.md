# PolyMD

Polyphony translator for the Elektron Machinedrum. Route MIDI input through paraphonic and polyphonic-grouped tracks so the Machinedrum's GND-PU / GND-SW machines act as a true polyphonic instrument.

## Live demo

[https://poly-md.github.io/](https://poly-md.github.io/)

## Requirements

- Chrome or Edge (Web MIDI is not available in Firefox/Safari)
- An Elektron Machinedrum
- A MIDI interface connecting your controller and the Machinedrum

## Quick start

1. Open the live demo and click **Enable MIDI**.
2. Pick your MIDI **Input** (controller) and **Output** (Machinedrum).
3. Choose a **Preset**:
   - `Mono 1` — one monophonic track for testing.
   - `Poly 4 x 1` / `Poly 8 x 1` / `Poly 16 x 1` — true polyphony, one voice per track.
   - `Poly 8 x 2` — two layers of 8 voices.
   - `Para 3 x 4` / `Para 4 x 4` / `Para 4 x 16` — paraphonic chords on each track (PTCH1..N around an anchor + DEC envelope).
4. Play. Notes drive the trigger note on channel 1; pitches and decay are sent as CCs on channels 1–4.

The toolbar offers `Channel` (which input MIDI channel to listen on), `Fixed Vel.` (force NoteOn velocity to 127), and `Unison` (whether unused paraphonic slots play in unison or are silenced).

## Concepts

- **Tracks** map 1:1 to Machinedrum tracks. The 16 tracks are split into four groups of four; each group shares a MIDI channel for CC routing (1, 2, 3, 4).
- **Paraphony** (1 / 3 / 4): how many voices a single track can hold via the PTCH1..N parameters. PTCH1 is the anchor (absolute), PTCH2..N are relative offsets.
- **Polygroups A / B**: tracks marked into a polygroup pool voices across each other. With paraphony per track + polygroup membership, total capacity is `sum(track paraphony)`. All 16 tracks at paraphony 4 → 64 voices in one polygroup.
- **Sustain / Release**: when sustain is on, DEC is held at 127 while any voice is held and dropped to the configured release (0–127) when all are released — emulating an ADSR S+R tail.
- **Latch / Retrig**: latch freezes the released paraphonic offsets in place; retrig re-fires the trigger note on every new key press.

## Build / develop

```sh
npm install
npm run dev        # Vite dev server
npm run test:run   # Vitest, run once
npm run build      # type-check + production build
```

Tests use Vitest in plain Node (no jsdom). Run the dev server in Chrome/Edge to exercise the full Web MIDI path.

## License

MIT — see [LICENSE](LICENSE).
