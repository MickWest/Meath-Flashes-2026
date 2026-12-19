# What flashed over County Meath?

**Seven flashes recorded in Cassiopeia on 16 December 2026 very likely came from COSMOS 2510**, a satellite about 36,400 km from the camera. Sunlight reflecting off the satellite could explain the brief pulses about 24.65 seconds apart. The strongest evidence for the identification is the path the flashes trace against the stars.

**[Open the recreation in Sitrec](https://www.metabunk.org/sitrec/?custom=99999999/Meath-Flashes-2026/20261219_211020_3a286581eec6803b1405d00b1205341d.js)** · [Original post by @skywatcher_irl](https://x.com/skywatcher_irl/status/2133509067180028193) · [Download the measurements](measurements.csv) · [Sources and methods](sources.md)

The scene opens paused at frame **5996**. Look above and slightly right of the bright star Ruchbah in the upper right video. Compare that point with the labelled satellite in the lower right sky view. The marker shows the predicted position continuously. Only the video shows when the light flashed.

To watch the captioned walkthrough, choose **Video → Scripting → Scripting Window…**, select **Seven flashes** and click **Preview**. Allow time for the video to load.

![Seven measured flash directions and the corresponding orbital predictions on the same angular scale](track.png)

The blue circles are the measured positions. The red crosses are where the satellite should have appeared at those times. Over 197.2 seconds the light moved **0.470°** against the stars. The satellite moved **0.471°** in almost exactly the same direction. The whole path spans roughly the apparent width of the Moon.

## One flash appears twice

The available video is an edited copy. Its filename describes a Sionyx Aurora recording made at 23:32 in County Meath, Ireland. It gives 16 December and says “last night.” The post identifier dates to the following morning, 17 December 2026. That is how the year was inferred. The original camera file and a clock check were unavailable.

The first flash peaks at frame **78**. Six seconds later a larger flash appears at frame **258**. Align the surrounding stars and undo the 3.16× enlargement. The light lands at the same offset from Ruchbah, within a small fraction of a pixel in the wide view. This is a replay. Counting it again would give a misleading interval.

The closing section holds on to bright pixels. Stars grow trails, and the flash site brightens in steps. This is useful for counting bursts. Once a pixel has turned white, a later flash can add light only around its edges in this composite. The centre of those newly bright pixels can fall to one side of the true centre. I used the individual flashes in the forward footage to measure positions.

## Using the stars as a clock

In a stationary camera the stars drift at a predictable rate because Earth rotates. A tighter crop also makes the stars move faster in pixels. I used the separations of several stars to measure the enlargement in each cut, then compared their drift with the rate expected for that patch of sky.

The two long cuts gave estimated playback rates of **0.996×** and **5.121×**. I used normal speed and five times normal speed. Small camera movements limit the precision of that estimate.

- In the normal-speed section, two flash onsets are 24.60 seconds apart.
- In the fast section, two pairs of flashes are each 148 frames apart. At 30 frames per second, that takes 4.93 seconds to play. Multiplying by five gives **24.67 seconds** in the sky.
- In the cumulative section, 13 increases in brightness give a fitted spacing of 147.90 playback frames, or **24.65 seconds** at five times normal speed. These overlap earlier footage and cannot be added to the seven positions.

Here are the seven peaks. Frame counts start at zero. Both elapsed times start at the first peak. **Video time** accounts for the edits. **Model time** uses the estimated regular interval. The last column gives the angular separation between the measured and predicted positions in arcminutes. One arcminute is 1/60 of a degree.

| Source frame | Sitrec frame | Cycle | Video time (s) | Model time (s) | Separation |
|---:|---:|---:|---:|---:|---:|
| 78 | 78 | 0 | 0.00 | 0.00 | 0.64′ |
| 1023 | 819 | 1 | 24.70 | 24.65 | 0.36′ |
| 1764 | 1560 | 2 | 49.40 | 49.30 | 0.81′ |
| 2080 | 3036 | 4 | 98.60 | 98.60 | 1.97′ |
| 2228 | 3776 | 5 | 123.27 | 123.25 | 1.13′ |
| 2524 | 5256 | 7 | 172.60 | 172.55 | 0.79′ |
| 2672 | 5996 | 8 | 197.27 | 197.20 | 0.77′ |

Cycles 3 and 6 have no distinct peak in the direct footage. The fast edit could skip a short flash. I kept the gaps and fitted only the measured points. Sitrec repeats each frame of the fast section five times to restore the approximate timing. It cannot recover exposures lost in the edit.

## Identifying the satellite

**First locate the flashes without using an orbit.** Sitrec’s star catalogue identified Cassiopeia. A fit to 197 stars accounted for lens distortion. I checked the calibration by leaving out nearby bright stars one at a time and predicting their positions. Across 10 references, the median error was 0.0107° and the 90th percentile was 0.0205°. That gives a scale for judging the satellite match.

**Then test the catalogue.** I used a representative site near Navan, held the orbit and camera location fixed, and allowed one clock adjustment for the entire sequence. The search covered 33,082 objects with dated Space-Track orbital records. 33,079 gave usable positions in the initial search. The closest 30 went through the full seven-point comparison. The [method and data notes](sources.md) describe the selection and the clock fit.

The score is the root mean square angular separation across the seven flashes. Lower is better. It penalizes large misses.

| Test | Angular error |
|---|---:|
| **COSMOS 2510, NORAD 41032, fitted clock** | **0.0173°** |
| COSMOS 2510, first flash set to 23:32:00 UTC | 0.0571° |
| Next closest satellite candidate, FREGAT rocket body 41033 | 1.453° |
| Best constant direction relative to the ground | 0.0607° |
| Best constant position among the stars | 0.1651° |

The fitted error of **1.04 arcminutes** is comparable to the local star calibration error. The next candidate missed by about 87 arcminutes. A stationary light or a fixed camera defect would also have to explain the motion within a single zoom setting. A moving aircraft could in principle trace the same angles. No aircraft track was used to rule out every such possibility. The independent orbital prediction is what singles out COSMOS 2510.

### How much does the clock matter?

At the assumed site the fitted first flash falls at **23:32:22.724 UTC**. The decimals let someone repeat the calculation. The camera time is much less certain. Moving the assumed site across a grid around Navan moved the fitted second from 3.5 to 42.0 seconds past 23:32.

Three checks help separate a good orbital match from the effect of choosing the time.

1. Substituting the video times in the table for the regular model times gives 0.01735° RMS, almost unchanged.
2. Using only the first three flashes to set the clock predicts the last four to 0.0213° RMS. The satellite had already been selected, so this tests the clock adjustment alone.
3. Repeating the catalogue search at eight displaced times gave a best result of 0.508°. These controls check for nearby coincidences. They cannot give a probability of a false match.

## How could a satellite reflect sunlight so late?

At the first flash the Sun was 58.3° below the observer’s horizon. A low satellite in that direction would have been in Earth’s shadow. COSMOS 2510 follows a [highly elongated orbit](https://russianforces.org/blog/2015/11/first_launch_of_the_tundra_ear.shtml). At that instant it was about **35,777 km above Earth**. From the satellite, the Sun was about 44° clear of Earth's edge.

A reflective surface sweeping sunlight past the camera could produce a short, intense glint. Several surfaces can flash in one rotation, and the camera can miss flashes. The recurrence by itself cannot establish a spin period. The reflecting surface and the satellite’s orientation remain unknown.

## What to check in the next clip

Preserve the original recording. Look for repeats and speed changes before measuring a period. Use the stars to calibrate both position and time when the camera is steady. Test a candidate against the entire path, including the gaps, and check whether sunlight reaches it. Here a camera original, a checked clock and a better estimate of the observing area would allow a stricter prediction without fitting the time.
