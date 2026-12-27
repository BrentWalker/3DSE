# 3DSE (formerly 3DSE): handoff for Jason

The 3D bar view is called the 3D Wave. Prototype was formerly called Candy Bar. From Brent / BeatSmith, November 2026.

## The ask

You're building the stem splitter for the Forge. Can some of that same separation tech go into 3DSE so the slices sound cleaner? Right now 3DSE separates sounds using only stereo position and frequency, and that has hard limits (explained below). A real separation model would fix most of them.

Open `index.html` in any browser. No build step, no server. Everything is in that one file.

## What 3DSE is

A sampler where the waveform is drawn as a 3D bar, like a candy bar at a slight angle:

* **Length** is time
* **Height** is frequency (log scale, 30 Hz to 18 kHz)
* **Depth** is stereo position (left at the back, right at the front)

You set a box on all three axes and copy that chunk out of the sample, so the original stays whole. In the finished app the chunk gets dropped on a pad, the same way MPS and VBM already handle it. This prototype covers only the engine: analysis, rendering, slicing and audition.

The main use case is sampling old records, for example pulling mostly the piano when it sits on the right side of the mix.

## Current prototype features

* Load any audio file (up to 20 seconds), or use the built-in demo loop, where every part sits at a different stereo spot
* 3D view rendered with three.js r128. The Tilt, Spin and Zoom dials control rotation, never touching the bar itself
* Three two-handle range sliders for Time, Frequency and Stereo. Dragging the middle bar moves the window and keeps its length
* L, C, R stereo presets
* Remove center: takes out anything both channels share before slicing
* Edge softness: feathering and mask smoothing amount
* Hold-to-play buttons: full sample, slice, and leftovers (everything the slice leaves behind)
* Resizable view height
* Earth Science palette throughout

## How the engine works now

All of this is in the inline `<script>` of `index.html`.

### 1. Analysis (`analyze`)

* STFT on L and R separately. N = 2048, hop = 512, periodic Hann window, my own radix-2 `fft()`
* Complex spectra are stored for every frame: `Lr, Li, Rr, Ri` as Float32Arrays of size `frames × 1025`
* Resynthesis is a weighted overlap-add, scaled by `1 / (N × 1.5)`. With no mask, the reconstruction error is about 2e-7, so it's effectively perfect

### 2. Voxel display (`buildVoxels`)

* The STFT is binned into a grid of up to 200 time columns, 48 log-frequency bands and 20 stereo buckets
* Stereo position for each bin is `p = (|R| − |L|) / (|R| + |L|)`, from −1 (left) to +1 (right)
* Energy is log-scaled, and the strongest 45k voxels are drawn as additive points

### 3. Slice extraction (`extract(invert)`)

Each STFT bin in the selected time range gets a soft mask:

* **Frequency weight:** a smoothstep feather in log2 frequency
* **Stereo weight:** a smoothstep feather on `p`
* The stereo mask is then smoothed forward and backward in time and with a 3-tap blur across frequency, to stop it flickering. Before this smoothing it sounded "watery"
* **Remove center:** a per-bin similarity `s = 2·Re(L·conj(R)) / (|L|² + |R|²)`, clamped to 0..1 and smoothed in time. The center estimate `C = s·(L+R)/2` is subtracted from both channels before masking
* **Leftovers** (`invert = true`) outputs `X − masked(X)`
* The output goes through the inverse FFT with overlap-add, a 4 ms edge fade, and peak limiting at 0.98

## Where it falls short (why we want your tech)

1. **Same frequencies, same stereo spot:** if piano and guitar share both, nothing can tell them apart. The cut takes both or neither.
2. **Mono records:** the depth axis collapses, so stereo slicing does nothing. A lot of old soul and jazz is mono.
3. **Room bleed:** on live-in-one-room recordings, the piano leaks into the left channel too, so a right-only cut is thin and the leftovers still have piano in them.
4. **Magnitude-only stereo estimate:** the stereo reading ignores phase, so out-of-phase or wide reverb content gets placed wrong.
5. **Leftover artifacts:** even with smoothing, hard cuts can still chirp a little.

## Ways your splitter could plug in

Ordered from easiest to most interesting. Pick whatever fits what you've built.

### A. Stems as a pre-step (easiest)

Run your splitter first. The user picks a stem (piano, drums, bass, vocals and so on), and the bar is built from that stem. The existing time, frequency and stereo cuts then work inside a clean stem. This probably needs almost no changes on my side: just call `analyze(stemL, stemR, sr, name)`.

### B. Stems as the depth axis (mono mode)

For mono or bleedy records, depth stops meaning stereo and becomes instrument layers: drums, bass, piano, vocals, other. The slice box then picks layers instead of a stereo range. This is Brent's long-term idea for mono material.

### C. Model masks combined with the 3D box (best sound)

If your model gives per-bin soft masks (or you can derive them from stem magnitudes as stem divided by mix), we multiply the stem mask by our box mask. "Right side, 200 Hz to 4 kHz, piano only" becomes one clean mask. A Wiener-style refinement across all stems would help with the leftover artifacts too.

### D. Better stereo estimate

If your pipeline already does phase-aware or inter-channel coherence analysis, swapping that in for our `p` would place sounds on the depth axis more accurately.

## Suggested interface between the two

Either of these works for me:

```
// Option 1: give me audio
separate(L: Float32Array, R: Float32Array, sr: number)
  -> Promise<Array<{ name: string, L: Float32Array, R: Float32Array }>>   // same length as input

// Option 2: give me masks on our STFT grid (N=2048, hop=512, Hann)
separateMasks(L, R, sr)
  -> Promise<Array<{ name: string, mask: Float32Array }>>   // frames × 1025, values 0..1
```

Option 2 drops straight into `extract()`. Multiply `w` by the stem mask per bin. If your model uses a different FFT size or hop, Option 1 is simpler and I'll re-analyze the stems.

The prototype is web first (Forge Workflow), so a browser path is ideal: ONNX Runtime Web, WebGPU, or a WASM build. A server endpoint is fine for testing if the model is too heavy for the browser.

## Test material

* **Demo loop** (button in the app): kick center, snare slightly left, hats hard right, shaker hard left, bass left, wide pad. Good for checking that each stem lands where expected.
* **The real target:** a late 60s or 70s stereo record with piano hard right. Success means pressing R, turning on Remove center, and hearing mostly piano with very little vocal or drums, with Leftovers having almost no piano in it.
* **A mono record**, to test approach B.

## Questions for you

1. Does your splitter run in the browser yet, or only on desktop or server?
2. Which stems does it output, and does it include piano or keys separately?
3. Can it give soft masks, or only rendered stem audio?
4. Roughly how long does it take on a 20 second stereo clip?
5. What FFT size and hop does it use internally?

## Code map (index.html)

| Function | What it does |
|---|---|
| `fft(re, im)` | In-place radix-2, N = 2048 |
| `analyze(L, R, sr, name)` | STFT both channels, stores spectra in `S`, calls `buildVoxels` |
| `buildVoxels()` | Bins energy into the time × frequency × stereo grid, builds three.js points |
| `updateSelection()` | Moves the selection box, recolors voxels, updates readouts |
| `extract(invert)` | Builds masks, removes center, inverse STFT, returns `{L, R, t0, span}` |
| `playBuf(L, R, t0, span)` | Plays through Web Audio and drives the playhead |
| `makeDemo()` | Synthesizes the demo loop |

Live version: https://brentwalker.github.io/3DSE/
