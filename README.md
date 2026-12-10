# SAR, taken apart

An interactive 3D web app for teaching the principle of **synthetic aperture radar (SAR)**.
Everything lives in a single `index.html` — no build step.

### ▶ [Launch the app](https://shanem73.github.io/SAR-principle/)

## Lessons

1. **The satellite** — a see-through 3D model of a SAR satellite with 23 clickable components
   (radiating elements, T/R modules, RF network, chirp generator, STALO, receiver/ADC, recorder,
   downlink, GNSS, star trackers, reaction wheels, power, propulsion…). X-ray and exploded-view
   sliders, labels, and an animated transmit/receive signal path. Includes the radar equation.
2. **Imaging geometry** — 3D side-looking geometry (altitude, look/incidence angle, swath,
   footprint) with spherical-Earth readouts, plus a terrain plot showing foreshortening,
   layover and shadow.
3. **Range & chirp** — pulse/echo timing animation, linear-FM chirp and matched-filter
   pulse compression.
4. **Synthetic aperture** — 3D fly-by that builds the synthetic aperture and its phase history;
   shows why azimuth resolution is `L_a / 2`.
5. **Doppler & phase** — range history, azimuth chirp and Doppler frequency with real mission
   numbers; PRF window and range cell migration.
6. **Image formation** — a live 256 × 256 range–Doppler algorithm simulation (range compression,
   azimuth FFT, RCMC, azimuth compression) with a 3D surface view. Click to place targets.

Plus a glossary of every symbol. Equations are typeset with KaTeX.

## Run it

Open `index.html` in a modern browser (internet access is needed to load the libraries), or
serve the folder locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

The live version is served by GitHub Pages from the `main` branch: <https://shanem73.github.io/SAR-principle/>

## Libraries (loaded from CDN)

- [three.js](https://threejs.org/) r128 + OrbitControls
- [KaTeX](https://katex.org/) 0.16.9

## Notes

The 3D scenes exaggerate beam widths and wavelengths so the effects are visible; numeric
readouts use real values (roughly a C-band Earth-observation mission). The model's proportions
are simplified.

## License

MIT — see [LICENSE](LICENSE).
