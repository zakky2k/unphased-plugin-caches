# Prebuilt Atlas Image Caches 1.0.0.0

Choose one ZIP per body. The three Moon packages are alternatives. Start with **Medium** for 16K imagery, choose **Low** for a smaller download, or use **High** for finer terrain. Elevation resolution is in pixels per degree (ppd).

**Compatibility** · All 13 ZIPs passed isolated imports with the reader bundled in Atlas 2.0.3.0 and with the Unphased Nights 1.10.0.0 development reader on Windows. The public N.I.N.A. plugin 1.0.3.0 accepted only Mars. For that plugin, use the [original Compact Moon download](https://github.com/zakky2k/unphased-plugin-caches/releases/tag/v1.0.0.0) or wait for an updated plugin. Reader checks do not establish which controls are available in a particular app.

| Download | Layers | MB |
| --- | --- | ---: |
| [Moon · Low](https://github.com/zakky2k/unphased-plugin-caches/releases/download/golden-samples-v1.0.0.0/Unphased_Lunar_Compact-LowDetail_LROC-8K_LOLA-16ppd_2026-12-19_v1.0.zip) | 8K LROC · 16 ppd LOLA · v1.0 | 28.69 |
| [Moon · Medium](https://github.com/zakky2k/unphased-plugin-caches/releases/download/golden-samples-v1.0.0.0/Unphased_Lunar_Compact-MedDetail_LROC-16K_LOLA-16ppd_2026-12-19_v1.0.zip) | 16K LROC · 16 ppd LOLA · v1.0 | 48.16 |
| [Moon · High](https://github.com/zakky2k/unphased-plugin-caches/releases/download/golden-samples-v1.0.0.0/Unphased_Lunar_Compact-HighDetail_LROC-27K_LOLA-64ppd_2026-12-19_v3.4.zip) | 27K LROC · 64 ppd LOLA · v3.4 · rounded terrain | 361.56 |
| [Callisto](https://github.com/zakky2k/unphased-plugin-caches/releases/download/golden-samples-v1.0.0.0/Callisto-585eb6dbbb974f7eb7740260b3b25872.zip) | Voyager and Galileo SSI global mosaic | 22.82 |
| [Enceladus](https://github.com/zakky2k/unphased-plugin-caches/releases/download/golden-samples-v1.0.0.0/Enceladus-bb7e1f1a9c984c839932fdf6acdbcd6d.zip) | Cassini ISS and partial elevation | 35.33 |
| [Europa](https://github.com/zakky2k/unphased-plugin-caches/releases/download/golden-samples-v1.0.0.0/Europa-ddd68f4d61a944a3bb994f90f305aaa1.zip) | Global SSI mosaic and five regional imagery and terrain pairs | 144.03 |
| [Ganymede](https://github.com/zakky2k/unphased-plugin-caches/releases/download/golden-samples-v1.0.0.0/Ganymede-e496c2ae7f4b4af7a33dc6f6df86f632.zip) | Monochrome and enhanced colour mosaics | 131.98 |
| [Io](https://github.com/zakky2k/unphased-plugin-caches/releases/download/golden-samples-v1.0.0.0/Io-8248bc01073048a5b554102a6589a721.zip) | False colour and Tvashtar terrain and observations | 8.28 |
| [Jupiter](https://github.com/zakky2k/unphased-plugin-caches/releases/download/golden-samples-v1.0.0.0/Jupiter-e38553ad77c54e52a8068bb8c3f051c2.zip) | 2018 Hubble OPAL RGB and methane views | 31.17 |
| [Mars](https://github.com/zakky2k/unphased-plugin-caches/releases/download/golden-samples-v1.0.0.0/Mars_Viking_2026-12-14_v2.2.zip) | Viking global colour and offline overlays · v2.2 | 13.84 |
| [Mercury](https://github.com/zakky2k/unphased-plugin-caches/releases/download/golden-samples-v1.0.0.0/Mercury-f50a01e66f824cb581587b97530a57ca.zip) | MESSENGER MDIS and rounded elevation | 323.31 |
| [Saturn](https://github.com/zakky2k/unphased-plugin-caches/releases/download/golden-samples-v1.0.0.0/Saturn-2387c7087e7640e39a510caac3299471.zip) | 2025 Hubble OPAL RGB and methane views | 4.70 |
| [Venus](https://github.com/zakky2k/unphased-plugin-caches/releases/download/golden-samples-v1.0.0.0/Venus-d51354d3541e445c93b1fdc8b679487b.zip) | Magellan synthetic colour, elevation and Maxwell Montes radar | 136.73 |

Verify your ZIP against [SHA256SUMS.txt](SHA256SUMS.txt). In a compatible Unphased Nights build, open **Image Cache → Import** and select the intact ZIP. Keep a backup when replacing a cache. Low and Medium require predictive elevation v1. High requires archive raster v3. All three require layer recipe v1 and offline overlays v1.

These are resampled viewing caches. Use the original data for scientific measurements. [Layer credits, source hashes and reuse terms](SOURCES.md) accompany the collection.
