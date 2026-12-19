# Evidence and calculation notes

[Read the explanation](README.md) · [Open Sitrec](https://www.metabunk.org/sitrec/?custom=99999999/Meath-Flashes-2026/20261219_211020_3a286581eec6803b1405d00b1205341d.js) · [Inspect the seven measurements](measurements.csv)

## Recording

The source is the [post by @skywatcher_irl](https://x.com/skywatcher_irl/status/2133509067180028193). The analysed file is an edited 1920 × 1080 H.264 MP4 with 4,701 frames at 30 fps. Its SHA-256 is `9e570e4d7ab38e6144f4d5584f7d05e503382edb807224adce02b15fc0f55b0c`. Different transcodes of the post may have different frames and hashes.

The date, time, county and camera model come from the filename associated with this copy. The upload date inferred from the post ID is consistent with the reported date. The full post text, replies, camera metadata and raw recording were unavailable for verification. The video is credited to the source account. This repository contains measurements and an analysis chart. It grants no rights to the source footage or third-party orbital records.

### Mapping source frames to Sitrec

| Original frames, inclusive | Treatment |
|---|---|
| 0–101 | Keep the first wide shot |
| 102–305 | Remove the enlarged replay |
| 306–1789 | Keep one frame per source frame |
| 1790–2743 | Hold each frame for five slots at 30 fps |
| 2744–2754 | Omit the camera jolt |
| 2755–4700 | Use the cumulative image only to check timing |

I measured flash brightness above the background in a small area around the light, subtracting the local background and using the brighter core for the centroid. Some peaks reached the maximum pixel value. The clip cannot reliably constrain the peak intensity or duration. The independent timing check in the cumulative segment groups nearby positive changes and fits their playback frame against burst number.

## From pixels to directions

I matched a mean image of the first 18 frames to the Hipparcos star catalogue in [Sitrec](https://www.metabunk.org/sitrec/). A blind search gave 30 close matches against six for a mirrored control. A fifth-degree mapping from image coordinates to a tangent plane through the star field accounted for lens distortion. I then registered each cut using Ruchbah and nearby stars. The timing check uses the expected motion of stars across a stationary field after allowing for the measured change in image scale.

The independent angle measurements come from this calibration. The Sitrec camera uses a simpler projection that matches the local scale near the flashes. Stars near the edge of the field can differ. In a signed-out check of the [published scene](https://www.metabunk.org/sitrec/?custom=99999999/Meath-Flashes-2026/20261219_211020_3a286581eec6803b1405d00b1205341d.js), all seven calculated satellite positions landed within 3.3 source pixels of the measured centroids. This checks the transfer into Sitrec using the same orbit.

## From orbital elements to the comparison

The source records are [Space-Track](https://www.space-track.org/) general perturbations elements retrieved via Sitrec. The 16–17 December 2026 archive was supplemented by a snapshot taken on 19 December. These records may include stale elements and omit objects. For each catalogue number I used the epoch closest to 23:32 UTC on the observation date. The record for COSMOS 2510 (2015-066A, NORAD 41032) has epoch **2026-12-16T08:00:00.107712 UTC**. Its creation time was after the observation. This is a retrospective test.

1. Use 53.65° N, 6.68° W near Navan as an approximate site. The assumed elevation is 60 m above sea level, or 116.49 m above the WGS84 ellipsoid. Ireland was on UTC in December. Treat 23:32 UTC as the nominal time of the first flash.
2. Propagate the orbit with SGP4. Subtract the observer’s position in the same TEME coordinate system. Compare the resulting sight line to the star-derived direction transformed from ICRS with Astropy. During each ±60 second search, update Earth’s rotation at every trial and hold the small celestial frame transformation at the nominal time. Nearby stars and flashes share nearly the same refraction. The calculation omits about 0.121 seconds of light travel time.
3. Screen on the first direction every four seconds from −60 to +60 seconds. Keep all objects within 12° or the nearest 30, whichever gives more candidates. Use all seven directions with equal weights and refine the best grid time for each candidate within the same bounds. The position, orbit and flash spacing remain fixed. No brightness or sunlight filter selects the winner.
4. Repeat the search at offsets of ±10, ±20, ±30 and ±60 minutes. Repeat the preferred orbit calculation using the individual frame times. Check the predicted direction and range independently using Sitrec’s satellite.js implementation.
5. To check sunlight, compare the angle between the satellite-to-Sun and satellite-to-Earth directions with Earth’s angular radius as seen from the satellite. This spherical approximation gives a large positive clearance throughout the observation.

## Reading the data

Each row of [measurements.csv](measurements.csv) is one direct observation. The table provides enough information to check the reported angular residuals and displacements. A fresh search across the whole catalogue requires the corresponding historical records.

- `source_frame` and `sitrec_frame` start at zero. `x_px` and `y_px` refer to the original video, increasing right and down from the top left.
- `cycle` counts estimated intervals after the first peak. `frame_elapsed_s` uses the retimed frames. `model_elapsed_s` uses the cycle number multiplied by 24.65 seconds. `model_utc` gives the fitted time for that cycle.
- `observed_ra_deg`, `observed_dec_deg`, `orbit_ra_deg` and `orbit_dec_deg` are right ascension and declination in degrees in the same celestial frame. The [chart](track.png) uses east and north offsets from the first measured direction at equal scale.
- `error_arcmin` is angular separation. `range_km` and `height_km` come from the orbit. The camera alone cannot measure distance.

To check the angle between any two directions, convert degrees to radians. Let α be right ascension and δ be declination. For each measured and calculated pair compute

```text
a = sin²((δ₂ − δ₁) / 2) + cos(δ₁) cos(δ₂) sin²((α₂ − α₁) / 2)
angle = 2 asin(√a)
```

Multiply the angle in radians by 180/π for degrees or 10,800/π for arcminutes. Square the seven separations, average them and take the square root. The result is **1.04 arcminutes**. Applying the same angle calculation between the first and last measured directions gives **0.4704°**. The corresponding orbit directions give **0.4714°**.
