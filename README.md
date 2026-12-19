# What flashed over County Meath?

**Seven flashes recorded in Cassiopeia on 16 December 2026 very likely came from COSMOS 2510**, a satellite about 36,400 km from the camera. Sunlight reflecting off the satellite could explain the brief pulses about 24.65 seconds apart. The strongest evidence for the identification is the path the flashes trace against the stars.

**[Open the recreation in Sitrec](https://www.metabunk.org/sitrec/?custom=99999999/Meath-Flashes-2026/20261219_211020_3a286581eec6803b1405d00b1205341d.js)** · [Original post by @skywatcher_irl](https://x.com/skywatcher_irl/status/2133509067180028193) · [Download the measurements](measurements.csv) · [Sources and methods](sources.md)

The scene opens paused at frame **5996**. Look above and slightly right of the bright star Ruchbah in the upper right video. Compare that point with the labelled satellite in the lower right sky view. The marker shows the predicted position continuously. Only the video shows when the light flashed.

To watch the captioned walkthrough, choose **Video → Scripting → Scripting Window…**, select **Seven flashes** and click **Preview**. Allow time for the video to load.

![Seven measured flash directions and the corresponding orbital predictions on the same angular scale](track.png)

The blue circles are the measured positions. The red crosses are where the satellite should have appeared at those times. Over 197.2 seconds the light moved **0.470°** against the stars. The satellite moved **0.471°** in almost exactly the same direction. The whole path spans roughly the apparent width of the Moon.

## One flash appears twice

The available video is an edited copy. Its filename describes a Sionyx Aurora recording made at 23:32 in County Meath, Ireland. It gives 16 December and says “last night.” The post identifier dates to the following morning, 17 December 2026. That is how the year was inferred. The original camera file and a clock check were unavailable.

The first flash peaks at frame **78**. Six seconds later a larger flash appears at frame **258**. Align the surrounding stars and undo the 3.16× enlargement. The light lands at the same offset from Ruchbah, within a small fraction of a pixel in the wide view. The changing sky noise shows that this is a half-speed replay. Counting it again would give a misleading interval.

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

### Where did the orbital elements come from?

The Sitrec recreation uses [Space-Track](https://www.space-track.org/) general perturbations (GP) record **367885162** for **COSMOS 2510** (NORAD 41032, international designator 2015-066A). Sitrec read the Orbit Mean-Elements Message (OMM) fields from a CSV file and used SGP4 to calculate the satellite’s position. The CSV carries the orbital elements that a two-line element set (TLE) would encode.

| Space-Track field | UTC | Meaning |
|---|---|---|
| `EPOCH` | 2026-12-16 08:00:00.107712 | Reference time for the orbital elements |
| `CREATION_DATE` | 2026-12-17 03:20:46 | When Space-Track published this record |

I selected the record with the epoch closest to 23:32 UTC on 16 December. Its epoch preceded the sighting, but Space-Track published it the following morning. This makes the comparison a **retrospective reconstruction**.

Sitrec’s `proxyStarlink.php` requested all objects for 16–17 December 2026. The [Space-Track `gp_history` query](https://www.space-track.org/basicspacedata/query/class/gp_history/EPOCH/2026-12-16--2026-12-18/orderby/NORAD_CAT_ID,EPOCH/format/csv/predicates/OBJECT_NAME,OBJECT_ID,NORAD_CAT_ID,EPOCH,CREATION_DATE,MEAN_MOTION,ECCENTRICITY,INCLINATION,RA_OF_ASC_NODE,ARG_OF_PERICENTER,MEAN_ANOMALY,BSTAR,MEAN_MOTION_DOT,MEAN_MOTION_DDOT,OBJECT_TYPE,RCS_SIZE,LAUNCH_DATE,DECAY_DATE,COUNTRY_CODE,SITE,GP_ID,FILE,MEAN_ELEMENT_THEORY,EPHEMERIS_TYPE) selects records by epoch and returns CSV (Space-Track sign-in required). To find the exact row, filter the result by `GP_ID = 367885162`. The wider search also used a 19 December catalogue snapshot, as described in [Sources and methods](sources.md#from-orbital-elements-to-the-comparison).

### How much does the clock matter?

At the assumed site the fitted first flash falls at **23:32:22.724 UTC**. The decimals let someone repeat the calculation. The camera time is much less certain. Moving the assumed site across a grid around Navan moved the fitted second from 3.5 to 42.0 seconds past 23:32.

Three checks help separate a good orbital match from the effect of choosing the time.

1. Substituting the video times in the table for the regular model times gives 0.01735° RMS, almost unchanged.
2. Using only the first three flashes to set the clock predicts the last four to 0.0213° RMS. The satellite had already been selected, so this tests the clock adjustment alone.
3. Repeating the catalogue search at eight displaced times gave a best result of 0.508°. These controls check for nearby coincidences. They cannot give a probability of a false match.

## How could a satellite reflect sunlight so late?

At the first flash the Sun was 58.3° below the observer’s horizon. A low satellite in that direction would have been in Earth’s shadow. COSMOS 2510 follows a [highly elongated orbit](https://russianforces.org/blog/2015/11/first_launch_of_the_tundra_ear.shtml). At that instant it was about **35,777 km above Earth**. From the satellite, the Sun was about 44° clear of Earth's edge.

A reflective surface sweeping sunlight past the camera could produce a short, intense glint. Several surfaces can flash in one rotation, and the camera can miss flashes. The recurrence by itself cannot establish a spin period. The reflecting surface and the satellite’s orientation remain unknown.

## Responses to public criticism

**Could a satellite that far away flash so brightly?** [Nero (@kevinconrad222), 19 December 2026](https://x.com/kevinconrad222/status/2134401843484664150), compared the flashes with the much dimmer satellites often seen in low orbit. A flat surface can briefly direct a reflection of the Sun toward one observer. Astronomers have recorded glints around magnitude +2 at comparable distances. The edited night-vision video gives no reliable peak magnitude for these flashes. [Read the objection, the brightness calculation and the checks on the video](docs/RESPONSES.md#1-could-a-satellite-that-far-away-flash-so-brightly).

**How lucky did the camera have to be?** In a follow-up, Nero raised the question of being in the right place at the right time. At this distance a flat reflector could light a patch of ground roughly **344 × 386 km** across. The flashes recurred about **every 25 seconds for nearly five minutes**. [See the footprint estimate, the timing evidence and the limits of the survey rates](docs/RESPONSES.md#2-how-lucky-did-the-camera-have-to-be).

[![A modelled reflection 344 by 386 km across, centred on Navan in County Meath, with Dublin, Belfast and Galway inside the oval](reflection-ireland.png)](docs/RESPONSES.md#how-big-is-the-right-place)

*One possible alignment at the first flash. The blue dot marks Navan, the reference location for the calculation. The actual centre of the reflection is unknown.*

### How long does one flash last?

![At 100 times slow motion, a moving patch of sunlight crosses Ireland twice in two different rotation models. A graph shows the time Navan spends in the light.](reflection-sweep.gif)

The video gives us the **24.65 seconds between flashes**. A single flash lasts only as long as the reflection takes to pass the camera. The two examples give **18.5 and 37.1 milliseconds** for a central crossing. Both reproduce the same spacing. The edited recording leaves the actual duration and rotation rate uncertain.

[Watch the 20-second MP4](https://raw.githubusercontent.com/MickWest/Meath-Flashes-2026/main/reflection-sweep.mp4) · [How the sweep and timing were calculated](docs/RESPONSES.md#how-can-such-a-wide-reflection-produce-such-a-short-flash)

### How many exposures caught the light?

The first and third flashes each occupy four bright frames, but each shows **two likely image updates**. The second flash shows one strong image. The bright parts fit inside gaps of about 133–167 ms between low samples in the normal-speed edit. A much shorter flash can reach two exposures if it crosses the boundary between them.

[![Which frames repeat, and how an 18.5 millisecond pulse can reach two exposures](exposure.png)](docs/RESPONSES.md#what-do-the-individual-frames-tell-us)

[See the exposure assumptions, conditional bounds and faint adjacent signals](docs/RESPONSES.md#what-do-the-individual-frames-tell-us) · [Frame measurements](frame-samples.csv)

## What to check in the next clip

Preserve the original recording. Look for repeats and speed changes before measuring a period. Use the stars to calibrate both position and time when the camera is steady. Test a candidate against the entire path, including the gaps, and check whether sunlight reaches it. Here a camera original, a checked clock and a better estimate of the observing area would allow a stricter prediction without fitting the time.
