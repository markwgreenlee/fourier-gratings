# Square-Wave Gratings from Sinewave Gratings

An interactive browser demo showing how a **square-wave grating** is composed of
a **fundamental sinusoid plus odd harmonics** (3f, 5f, 7f …), each with amplitude
1/k. Built as a teaching tool for undergraduate and graduate vision-science
teaching: students add components one at a time and watch a smooth sinusoidal
luminance ramp turn into sharp-edged bars.

A single self-contained HTML file — no build step, no dependencies, no network
access required. Runs on iOS Safari, Android Chrome, and desktop browsers.

**[▶ Open the demo](https://markwgreenlee.github.io/fourier-gratings/)**

![The demo's three views: synthesised gratings, the target square wave, and the luminance profile with its harmonic components](preview.png)

---

## 1. What the demo shows

Three linked views, all driven by the same component selection:

- **Sum of selected sinewave gratings** — the 2D luminance pattern synthesised
  from whichever components are currently switched on.
- **Target square-wave grating** — the ideal pattern, shown directly beneath for
  comparison.
- **Luminance profile** — the 1D waveform on the same horizontal scale as the
  gratings above, so a bar edge in the pattern lines up vertically with the
  corresponding step in the waveform. The running sum is drawn over the
  individual harmonic sinusoids and the ideal square wave.

Below these, twelve **component cards** (1f, 3f … 23f) each show that harmonic
rendered as its own sinewave grating together with its amplitude, and an
**amplitude spectrum** shows the 1/k envelope with selected components filled
and unselected ones outlined.

## 2. Controls

| Control | Does |
|---|---|
| **Slider** | includes the first N components (0–12) |
| **Component cards** | toggle any single harmonic on/off, out of order |
| **Add next ▸** | steps one component at a time |
| **▶ Build up** | animates the convergence, ~0.7 s per component |
| **Only fundamental** / **All 12** | jump to either end |
| **2f checkbox** | adds an *even* harmonic — breaks the symmetry (see §4) |
| **Plot checkboxes** | show/hide the ideal square wave, the individual harmonics, the running sum |

Hovering, tapping, or dragging on the profile plot gives a numeric readout of
every active component and the running sum at that position.

**Keyboard** (useful when driving a lecture from a laptop): `←` / `→` remove and
add components, `space` toggles the build-up animation.

## 3. The maths

A square wave of unit amplitude and spatial frequency *f* expands as

```
L(x) = L̄ · [ 1 + c · (4/π) ( sin 2πfx + ⅓ sin 2π(3f)x + ⅕ sin 2π(5f)x + … ) ]
```

Only odd harmonics appear, each with amplitude proportional to 1/k. The
fundamental therefore carries amplitude 4/π ≈ 1.273 — *higher* than the square
wave it approximates.

## 4. Teaching points

- **A single sinusoid already looks bar-like**, but its luminance ramps smoothly:
  no flat plateaus, no sharp edges.
- **Edges cost high spatial frequencies.** Each added harmonic is finer and
  weaker (1/k) and does nothing but sharpen the transitions. Removing the high
  harmonics blurs the edges — which is what low-pass filtering (optical blur,
  defocus, a low-frequency-limited channel) does to the retinal image.
- **Gibbs ringing.** Any finite sum overshoots at each edge and ripples along the
  plateau; with 12 components the peak reaches 1.180, an 18 % overshoot.
- **Why only odd harmonics?** A square wave is antisymmetric about its
  half-cycle — shifting by half a period inverts it. Even harmonics are unchanged
  in sign by that shift, so they cannot contribute. Ticking the 2f box makes the
  broken symmetry immediately visible in both the pattern and the profile.
- **Link to contrast sensitivity.** At low contrast a square-wave grating becomes
  visible when its *fundamental* reaches threshold, not when its edges do — the
  classic demonstration that the visual system responds to the sinusoidal
  components (Campbell & Robson, 1968, *J. Physiol.* **197**, 551–566).

## 5. Display and scaling

All gratings on screen share **one** luminance gain, so contrasts are directly
comparable between panels. By default the fundamental's peak (4/π) maps to
exactly full contrast; this leaves headroom for the Gibbs overshoot, which is why
the ideal square wave is drawn at π/4 ≈ 79 % of the display range rather than
pure black and white.

If a selection would exceed the display range, the shared gain drops just enough
to prevent clipping and the panel label reads *contrast rescaled*. This matters
mainly with the 2f box ticked, where the peak reaches 1.84 and would otherwise
clip roughly 30 % of pixels to flat black or white. The profile plot's y-axis
stays in units of the square wave's own amplitude (±1) regardless of display
gain.

The fundamental is fixed at 3 cycles across the panel width. Canvases render at
the device pixel ratio (up to 3×) so the finest harmonics stay crisp on Retina
displays. Note that the demo assumes a roughly linear display response; it does
not apply a gamma correction, so it illustrates the *structure* of Fourier
synthesis rather than providing photometrically calibrated stimuli.

## 6. Layout

On phones the demo is a single scrolling column with touch-sized controls;
vertical page scroll still works over the plot canvas. At viewport widths ≥ 900 px
it becomes two columns — visuals left, controls right and sticky while scrolling —
with the profile plot growing at ≥ 1300 px.

## 7. Files

| File | |
|---|---|
| `index.html` | the demo — the entire thing, ~24 kB, inline CSS and JS |
| `preview.png` | static version for slides or a printed handout |

## 8. Use

Open `index.html` directly in a browser, or serve it from anywhere — GitHub
Pages, a course page, Moodle/GRIPS. To hand it to students offline, email or
AirDrop the single file.

## 9. Verification

The synthesis is checked numerically: component amplitudes 4/(πk) = 1.273,
0.424, 0.255 …, and a 12-component peak of 1.1796 (18 % overshoot). The
interaction logic — slider/toggle synchronisation, keyboard handlers, the
build-up sequence, and the absence of pixel clipping under every preset — is
exercised by evaluating the demo's script against a stubbed DOM. Rendering has
not been checked in a real mobile browser; the layout follows standard responsive
practice but is worth a look on target hardware before use in class.

## 10. License

MIT — see [`LICENSE`](LICENSE). Free to use and adapt for teaching.
