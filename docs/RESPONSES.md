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

## 2. How lucky did the camera have to be?

> Ok I see what you mean. Camera had to be at the right place at the right time. I guess it's possible, just improbable.

Nero (@kevinconrad222), following up on [the brightness objection](#1-could-a-satellite-that-far-away-flash-so-brightly).

The alignment does matter. But the “right place” can be hundreds of kilometres wide, and the “right time” in this recording lasted for several minutes. A camera left running could catch several flashes even if the observer missed the first one.

### How big is the right place?

Imagine replacing the Sun with a single bright point. An ideal flat mirror would reflect its parallel rays in one direction. The real Sun is a disk about half a degree wide. Light from one edge reflects in a slightly different direction from light from the other edge. **Even a perfectly flat mirror reflects a cone of sunlight about one solar diameter wide.** The size of the mirror mainly determines how much light goes into that cone. [Vrba et al., section 5](https://amostech.com/TechnicalPapers/2009/Non-resolved_Object_Characterizaion/Vrba.pdf#page=6) give a similar calculation for a geosynchronous satellite.

At the [first flash](../measurements.csv), COSMOS 2510 was about **36,373 km from the camera** and **63° above the horizon** in the fitted orbit. The Sun spanned about **0.5414°** as seen from the satellite that day. This is the date-specific value for the approximate 0.53° used in the brightness example above.

| What we want to know | Calculation | Approximate result |
|---|---|---:|
| Width across the reflected beam | 2 × 36,373 km × tan(0.5414° / 2) | 344 km |
| Length on the ground, allowing for the angle of arrival | Width / sin(63°) | 386 km |
| Area of that oval | π × width × length / 4 | 104,000 km² |

I used the [nominal solar radius](https://www.astronomy.ohio-state.edu/pogge.1/Ast2292/Docs/NominalConstants.pdf) of 695,700 km and a Sun–satellite distance of about 147.25 million km. The angular diameter is `2 × arcsin(695,700 / 147,251,379)`. Tracing 4,096 rays around the rim of the cone to the WGS84 ellipsoid gives the same dimensions to the nearest kilometre.

![Map of Ireland with a gold oval 386 km from northwest to southeast and 344 km across it, centred on Navan for illustration](../reflection-ireland.png)

*One possible alignment at the first flash. The gold oval shows where reflected sunlight would reach the ground at one instant if the centre of the reflection fell on Navan. Coastline from [Natural Earth](https://www.naturalearthdata.com/downloads/10m-physical-vectors/10m-land/).*

In this example, observers in **Dublin, Belfast and Galway** could all be in the same reflection at once. Cork would lie outside it. The oval stretches northwest to southeast because the light arrives at an angle from the northwest.

We used Navan as a reference point in County Meath. The camera could have been anywhere within the reflection, so the whole oval could shift. As the reflector turns, the patch can sweep over a much larger area. A less uniform surface can spread the light farther, at the cost of peak brightness. Clouds, camera sensitivity and viewing direction also affect who could detect the flash.

### How can such a wide reflection produce such a short flash?

Watch the blue dot at Navan. The leading edge of the gold oval starts the flash there. The trailing edge ends it. Someone farther along the path would see the flash a little later.

![The reflected sunlight sweeps northwest across Ireland at two rotation speeds. The blue dot lights up while it is inside the reflection.](../reflection-sweep.gif)

[Watch or download the MP4](https://raw.githubusercontent.com/MickWest/Meath-Flashes-2026/main/reflection-sweep.mp4). Both sweeps play **100 times slower than real time**. The inset magnifies the changes in mirror and beam angle and the beam width by 30 so you can see the motion. The graph shows an ideal uniform solar disk. It illustrates when light reaches Navan, without predicting the camera’s pixel values.

**Why does it cross so fast?** In this example the mirror turns in the plane containing the Sun, satellite and observer. Tilt the mirror by one degree and the reflected beam turns through two degrees. At a range of 36,373 km, even a small change in angle moves the reflection hundreds of kilometres. The light pattern sweeps across the ground much faster than the satellite travels.

For a central crossing, divide the Sun’s **0.5414°** angular diameter by the beam’s angular speed. This is the same geometry used by [Nir et al., equation 2](https://arxiv.org/pdf/2011.03497#page=3). We know the approximate interval between flashes. Here are two rotations that could give that interval.

| Example | Time per turn | Time between flashes | Beam speed | Time in the light at Navan |
|---|---:|---:|---:|---:|
| One reflective face | 24.65 s | 24.65 s | 29.21°/s | **18.5 ms** |
| Two opposite reflective faces | 49.30 s | 24.65 s | 14.60°/s | **37.1 ms** |

With two opposite faces, one can take the place of the other after half a turn. The satellite can spin half as fast and still give the same interval. Each flash then lasts twice as long. At 100× slow motion these two flashes last about 1.85 and 3.71 seconds on screen.

The [individual frames](#what-do-the-individual-frames-tell-us) give conditional bounds on the bright part of a flash. The same flash appears in four frames in the wide shot and six in a half-speed replay.

The northwest sweep, spin axis and alignment through Navan are illustrative. The animation uses the first flash’s fitted geometry, traces sunlight to a curved Earth and accounts for light taking slightly different times to reach different places. The [static map](#how-big-is-the-right-place) shows a single mirror orientation. A moving reflection can differ slightly in shape at a common arrival time. An off-centre crossing can be shorter, and a less uniform reflector can spread the light over a longer interval. Neither example establishes how COSMOS 2510 was rotating.

### How long was the right time?

The [seven separate peaks](../README.md#using-the-stars-as-a-clock) span **197 seconds**. The cumulative ending shows **13 bursts** from source frame 2843 to 4618. At 30 frames per second and the estimated fivefold speed-up, that covers **(4618 − 2843) × 5 / 30 ≈ 296 seconds**, almost five minutes. The bursts overlap the earlier footage. They give an estimate of the duration of the sequence without adding independent positions.

Each flash was brief. The spacing was about **24.65 seconds**, so a camera running for one minute during that sequence had two or three opportunities to catch a pulse. Some cycles are missing in the direct footage. Once a rotating surface sweeps a reflection past an observer, it may sweep past again on the next turn. The flashes are linked. Treating them as seven independent coincidences would make the sequence seem far less likely than it is.

There is a close parallel in [Nir et al., section 3.2 and figures 2–3](https://arxiv.org/pdf/2011.03497#page=3). They recorded **14 flashes** from one moving object consistent with a geosynchronous satellite. The gaps were multiples of **15.2 seconds**, with skipped cycles. Their example illustrates how repeating flashes cluster in time. It does not establish a rotation period for COSMOS 2510.

### How often do cameras catch satellite flashes?

[Corbett et al., sections 3.2 and 4.1](https://arxiv.org/pdf/2011.02495#page=5) estimated about **340 orbital flashes per hour over the full celestial sphere** peaking at magnitude +4 or brighter. They inferred peak brightness assuming a 0.4-second flash. This is a survey estimate across many objects and sky directions. A single observer sees only part of that sky and can easily miss a brief flash.

For scale, a field about **40° × 25°**, like the wide part of the Meath video, covers roughly **1,000 square degrees**. Applying the survey average uniformly gives about **340 × 1,000 / 41,253 ≈ 8 flashes per hour** in a field that size. That example counts individual flashes, including repeats. Actual rates vary with sky direction, Earth's shadow, time and camera sensitivity. A digitally enlarged crop covers less sky. We cannot assign that rate to this particular view of Cassiopeia or to flashes as bright as the ones in the clip.

**How improbable was this exact recording?** Predicting a flash from a named satellite at a chosen second is a different question from finding a flashing object in footage and then identifying it. We lack the satellite’s orientation history and the total recording time, including nights with no flashes. We cannot put a reliable probability on that catch. We can test the identification against the [measured path of all seven flashes](../README.md#identifying-the-satellite).

### What do the individual frames tell us?

**The bright part of each of the first three flashes fits between low samples about 0.13 to 0.17 seconds apart in the normal-speed edit.** The actual flash can be much shorter. A pulse lasting only a few milliseconds could appear in two consecutive exposures if one ends as the next begins.

![Four bright display frames collapse to two image updates. The lower diagram compares an 18.5 ms pulse across two shutter settings.](../exposure.png)

#### Which frames are new?

Look at the changing noise in the sky away from the flash. A new image usually changes that noise. A repeated image can still change slightly during compression. In the long normal-speed cut, about 40% of the transitions show very little change. The usual sequence is **A, B, C, C, C**. A frame held on screen for three slots contributes only one image. Even a new image might be a blend.

| Flash | Strong frames in the edit | Likely distinct bright images | Low samples on either side | Separation on the 30 fps clock |
|---|---|---|---|---:|
| First | 78–81 | 78 and 79 | 77 and 82 | 167 ms |
| Second | 1023 | 1023 | 1020 and 1024 | 133 ms |
| Third | 1761–1764 | 1761 and 1762 | 1760 and 1765 | 167 ms |

For the second flash, frames 1021 and 1022 look like copies of 1020. Using 1022 as a fresh exposure would make the gap look like just 67 ms. The later accelerated cut skips too much time for this test. The star-trail composite retains earlier light.

**The replay helps check the edit.** After matching the background in all 102 wide frames to the enlarged replay, the best matches advance 1.999 replay frames per wide frame. That gives half-speed playback. Replay frame 259 looks like about 54% of frame 258 plus 46% of frame 261. The background and the flash give the same mix independently. Six bright replay frames therefore do not establish six camera exposures.

#### How does the shutter affect the bounds?

Assume one continuous bright pulse, a fixed shutter setting for the same sensor row, and no mixing between exposures. Call the time between exposure starts **T** and the time the shutter is open **E**.

- **Lower limit.** Light captured in two consecutive exposures has to span the closed gap, **T − E**. If the shutter stays open for almost the whole interval, this limit approaches zero.
- **Upper limit.** If two exposures with no contribution from the bright pulse start **Δ** apart, the pulse between them can last at most **Δ − E**. The first exposure must finish before the pulse starts. The next low exposure must start after it ends.

The [Aurora specifications](https://support.sionyx.com/support/solutions/articles/61000259202-video-mode-definitions-and-format) list several camera rates. We know the exported file plays at 30 fps. We do not know the original rate, shutter time or which exposures the editor discarded. Here are two possible ways to get the observed five-frame pattern. Assume A, B and C are consecutive exposures and that the editor drops one further exposure at 24 fps or two at 30 fps before the next A.

| Assumed camera rate | Exposure | Minimum span for two adjacent hits | Maximum for first and third bright cores | Maximum for second bright core |
|---|---:|---:|---:|---:|
| 24 fps | 41.7 ms | 0 ms | 125 ms | 83.3 ms |
| 24 fps | 20.8 ms | 20.8 ms | 145.8 ms | 104.2 ms |
| 30 fps | 33.3 ms | 0 ms | 133.3 ms | 100 ms |
| 30 fps | 10 ms | 23.3 ms | 156.7 ms | 123.3 ms |

In these examples the first and third pulses fall between successive A images. The second falls between the previous C and the following B, one camera interval less. The table assumes that the weak samples contain none of the bright core. No row identifies the camera settings.

**What if the faint samples are real?** Frames 77 and 1024 each show about ten grey levels of excess near the flash. These stand out against the surrounding footage. Frame 1760 is less persuasive because comparable fluctuations occur elsewhere. If 77, 78 and 79 really caught one pulse in three consecutive exposures, it would have to span **2T − E**, at least 33.3 ms at 30 fps or 41.7 ms at 24 fps with continuous exposures. That would exclude an 18.5 ms pulse for that event. Processing can also put a faint trace into an adjacent frame, so we cannot establish that stronger lower limit. Fainter light could extend beyond the bright-core limits.

**Does this distinguish the two rotation models?** Both the 18.5 ms and 37.1 ms examples can reach two adjacent exposures at 30 fps with the shutter open continuously. At that rate an 18.5 ms pulse needs exposures longer than about **14.8 ms** to reach two frames. With a 10 ms exposure only the longer pulse could cross the gap. The edited images alone cannot choose between them. An original camera clip with exposure timing and information about temporal filtering would help.

[Frame measurements](../frame-samples.csv) · [Measurement method](../sources.md#checking-repeated-frames-and-blends)
