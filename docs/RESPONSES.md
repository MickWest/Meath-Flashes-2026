# Responses to public criticism

[County Meath analysis](../README.md) · [Measurements](../measurements.csv) · [Sources and methods](../sources.md)

The analysis makes two claims with different levels of confidence. The seven measured directions strongly support the identification of **COSMOS 2510**. Reflections of sunlight are a plausible explanation for the flashes. The orbit predicts where the satellite appeared, but its orientation and surface properties would be needed to predict the brightness and timing of individual glints.

## 1. Could a satellite that far away flash so brightly?

> Mick, there's no way that an object that small, can be that bright from that far away.

[Nero (@kevinconrad222) on X, 19 December 2026](https://x.com/kevinconrad222/status/2134401843484664150). Nero points out that most of the much closer satellites he sees in low orbit look fainter than most stars.

**Distance matters, but so does the direction of the reflected light.** For a given surface and illumination, doubling the distance cuts the light reaching the camera to a quarter. A satellite usually scatters sunlight over a wide range of directions. A smooth, flat surface can briefly send an image of the Sun straight toward you. Think of the flash from a distant window as you walk past it. Take a few steps and the reflection disappears even though the distance barely changes.

### What has actually been observed?

[Vrba and colleagues, *A Survey of Geosynchronous Satellite Glints*, sections 4–5](https://amostech.com/TechnicalPapers/2009/Non-resolved_Object_Characterizaion/Vrba.pdf), report glints around magnitude **+2** and discuss observations of DirecTV-9S at about **37,500 km**. For comparison, [Ruchbah](https://astrostudio.org/xhip.php?hip=6686), the bright star near the Meath flashes, is magnitude **+2.66**. Smaller magnitude numbers mean brighter objects. The examples are on the scale of a bright star.

Those bright glints lasted much longer than the Meath flashes. [Nir and colleagues](https://arxiv.org/abs/2011.03497) also recorded brief flashes, roughly 0.1–0.3 seconds long, attributed to satellites in or near geosynchronous orbit. Their sample was typically much fainter, magnitude 9–11. The two studies illustrate different parts of the question. Neither measured COSMOS 2510 during this event.

### How much reflecting area would it take?

Use Ruchbah as a brightness reference. At the [first flash](../measurements.csv), the fitted range was 36,373 km. **A well-aligned, optically flat surface with about 1.6 m² of projected area and 10% mirror-like reflectivity could briefly appear about as bright as Ruchbah.** This is an example of what the optics allow. We do not know whether COSMOS 2510 presented such a surface.

Here is the calculation, using the flat-mirror model in section 5 of the [Vrba paper](https://amostech.com/TechnicalPapers/2009/Non-resolved_Object_Characterizaion/Vrba.pdf#page=6). An aligned mirror shows a fraction of the Sun’s apparent disk. Divide the solid angle of the reflector by the solid angle of the Sun, then multiply by the fraction of light reflected in the mirror direction.

| Input | Value |
|---|---|
| Distance to the camera, D | 36,373,260 m |
| Approximate angular diameter of the Sun | 0.53° |
| Solid angle of the Sun, Ω | π × (0.265 × π / 180)² ≈ 0.0000672 steradians |
| Apparent visual magnitude of the Sun | −26.73 |
| Projected area, A | Area as seen from the camera, in square metres |
| Specular reflectivity, ρ | Fraction reflected like a mirror |

```text
glint flux / solar flux = ρ A / (D² Ω)
glint magnitude = −26.73 − 2.5 log₁₀(glint flux / solar flux)
```

For **1 m²** of projected area, the calculation gives **+3.14** at 10% reflectivity and **+5.64** at 1%. Doubling the area to **2 m²** at 10% gives **+2.39**. To match +2.66 at 10%, solve for A to get **1.56 m²**. At 1% it takes about **15.6 m²**.

These are instantaneous estimates for a uniform solar disk and ideal alignment, before atmospheric losses. Curvature, roughness or a spread in panel orientations can spread the light out and lower the peak. A flash shorter than the exposure also looks fainter when averaged over the frame. The assumed reflectivities are illustrative. There is no measurement here of the area, finish or orientation of the actual reflector.

### How bright was the Meath flash?

The edited night-vision clip cannot give a reliable visual magnitude. To check how much headroom the recording retained, I decoded the seven original peak frames, converted them to 8-bit grayscale with OpenCV and measured the maximum value in a 17 × 17 pixel square centred on each rounded [flash coordinate](../measurements.csv).

| Source frame | 78 | 1023 | 1764 | 2080 | 2228 | 2524 | 2672 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Peak gray value out of 255 | 255 | 254 | 255 | 103 | 92 | 251 | 254 |

Four peaks reached 254 or 255. Near the ceiling, a much brighter source can produce nearly the same pixel value. We also lack the original exposure settings, camera response and spectral calibration. The size of a white spot on this video tells us little about what a person would see by eye.

**What changes?** Distance alone does not rule out a glint. The identification still rests on the [seven positions and their motion](../README.md#identifying-the-satellite). To test the brightness of this particular satellite more closely, we would need an unsaturated, calibrated recording with known exposures and information about the satellite’s reflecting surfaces and orientation.
