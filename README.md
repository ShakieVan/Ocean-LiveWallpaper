# Ocean

<img src="media/icon.png" width="112" align="right" alt="Ocean app icon: a clownfish in front of coral" />

**A living coral reef for your Android home screen.**

Tropical fish, sunlit water and a coral canyon that moves with your perspective.
Ocean is a real-time 3D live wallpaper, not a looping video.

<p align="center">
  <a href="media/ocean-1.21.1-portrait.png">
    <img src="media/ocean-1.21.1-portrait.png" width="360" alt="Ocean 1.21.1: a butterflyfish, a bannerfish and smaller reef fish in a sunlit coral canyon with drifting particles and a sandy floor" />
  </a>
  <br />
  <em>Ocean 1.21.1 · Screenshot on a Galaxy S24 Ultra, November 6, 2026</em>
</p>

<p align="center">
  <a href="https://youtu.be/QImZImsj_bY">
    <img src="media/ocean-then-and-now.jpg" width="640" alt="Video thumbnail: the first Ocean build from September 11, 2026 with simple cartoon fish, next to Ocean 1.21.1 eight weeks later" />
  </a>
  <br />
  <em>Then and now: the very first build next to 1.21.1, eight weeks later · Video on YouTube</em>
</p>

**[Watch “first build vs. today” on YouTube](https://youtu.be/QImZImsj_bY)**
| [Full-resolution screenshot](media/ocean-1.21.1-portrait.png)
| [Earlier preview on YouTube](https://www.youtube.com/shorts/x7QC6oZ9l2A)
| [Download the earlier preview MP4](https://github.com/ShakieVan/Ocean-LiveWallpaper/releases/download/v1.0.3/Ocean-preview-en.mp4)

> [!NOTE]
> **Latest installation result:** On December 15, 2026, an API-36 Android
> emulator successfully updated from **1.31.1 to 1.31.2** through Ocean's public
> updater and Android's system installer, with Ocean set as the live wallpaper. The app
> data and the wallpaper were kept. Download and integrity checks passed; no scan or block
> dialog appeared, and no Play Protect override or global protection change was used.
> Earlier on December 15, 2026 the update from **1.31.0 to 1.31.1**,
> on December 14, 2026 the updates from **1.30.0 to 1.31.0** and from **1.26.0 (Beta) to 1.30.0**,
> on November 26, 2026 the update from **1.25.0 to 1.26.0 (Beta)**,
> on November 15, 2026 the update from **1.24.1 to 1.25.0**, in which the updater of 1.24.1
> accepted the handover to Ocean's own key, on November 14, 2026
> the updates from **1.24.0 to 1.24.1** and from **1.24.1 to 1.24.2**, the first version
> signed with Ocean's own key, on November 13, 2026
> the update from **1.23.2 to 1.24.0**, on November 12, 2026
> the update from **1.23.1 to 1.23.2**, on November 11, 2026
> the updates from **1.23.0 to 1.23.1** and from **1.22.0 to 1.23.0**, on November 10, 2026
> the update from **1.21.2 to 1.22.0**, on November 6, 2026 the updates from
> **1.21.1 to 1.21.2** and from **1.20.2 to 1.21.1**, and on October 1, 2026 the
> update from **1.9.0 to 1.9.1**, had succeeded the same way.
> This is an emulator result, not a phone test or general Play Protect clearance.
> Earlier fresh-emulator updates from **1.0.2 to 1.2.0** and **1.2.0 to 1.2.1** also succeeded.
> Earlier tests blocked **1.1.0** after a requested scan on September 14 and
> **1.0.3** on September 13. An appeal for 1.0.3 was submitted on September 13, 2026;
> Google has not communicated a decision. A subsequent
> [VirusTotal scan reported 0/67 detections](https://www.virustotal.com/gui/file/4591edc13eeb30c1aeaca974bb541c8e6b026a1593933678c6c7cd28ed3ab172),
> which applies to that 1.0.3 file only and is not a safety guarantee or Play Protect
> clearance for any later version. The successful updates do not establish
> general Play Protect clearance for these versions.
> [See the screenshots and installation notes](INSTALLATION.md#google-play-protect).

**[Download Ocean for Android](https://github.com/ShakieVan/Ocean-LiveWallpaper/releases/tag/v1.31.3)**
| [Installation & updates](INSTALLATION.md) | [Privacy](PRIVACY.md)

**Latest: 1.31.3** — fixes hooked upper pectoral tips on the Butterflyfish, adds species-calibrated
multi-ray pectoral waves with biological ray fanning/furling and gentle back-paddling, and makes
the middle of pectoral, caudal, and median fins visibly more supple.
Coming from 1.24.0 or older, update to 1.24.1 first (it stays marked "Latest" on GitHub so that
older versions reach Ocean's own signing key).
[Release notes](releases/v1.31.3.md) · [All versions](#version-history)

## Your Own Corner of the Reef

- Eight fish types with animated bodies and fins, plus small schools that
  retreat into their coral shelter when you tap nearby.
- Colourful coral, swaying plants, drifting particles and moving underwater light.
- Move, rotate and zoom the camera, then save your favourite perspective.
- Swell, surface waves, sun rays and moving light patterns, and a choice between
  parallax and an on-site camera that follows your phone.
- Pick which fish species and reef types appear, and refresh the coral layout with one tap.
- Fine reef textures and fish scales, with controls for surface
  detail, texture sharpness, brightness, fluorescence, contrast, water clarity and reef colour.
  Lower brightness brings out the selected fluorescent colours; changing the
  rock from limestone to dark grey or magma black preserves coral colours.
  [Adjust the appearance](INSTALLATION.md#appearance-controls).
- Adjust fish count, swimming speed, extra vegetation, shadows and tilt strength.
- Choose exactly **30, 40, 50 or 60 FPS**. Rendering pauses when Android reports
  the wallpaper as invisible; actual power use depends on your device and settings.

## Getting Started

1. Read the installation note above and download the universal APK from Releases.
2. Install it with Android's system installer, then open **Ocean**.
3. Choose your camera angle and settings, then tap **Set wallpaper** and confirm
   the destination in Android's system picker.

Android supplies the home/lock-screen destination picker. Available combinations
depend on your phone and launcher. Android 9 or newer and OpenGL ES 3.0 are required.
Current app screenshots show the German interface; this download guide is in English.

Updates are available inside Ocean under **Settings > Updates**. This public
repository hosts the downloads used by the updater; development is maintained
separately. You do not need a GitHub account or access token to check for updates.

## Screenshots & Preview

The images and videos show the actual Android app on phones or in an emulator.
They are not pre-rendered concept art or a performance benchmark.
The screenshot at the top shows the signed **Ocean 1.21.1** release on a
Galaxy S24 Ultra, captured on November 6, 2026. The phone runs at its
720 × 1560 display resolution; only Android's status and navigation bars were
cropped, and its display size is reduced here. Click it to see the full-resolution
image. The previous [Ocean 1.9.0 screenshot](media/ocean-1.9.0-portrait.png)
from an emulator (September 27, 2026) remains available.

The [then-and-now video](https://youtu.be/QImZImsj_bY) shows the very first
build of Ocean (0.1.0, September 11, 2026) next to 1.21.1. Both sides are
real-time screen recordings made on November 6, 2026: the first build, rebuilt
from its original source for the recording, on a Galaxy S21, and the signed
1.21.1 release on a Galaxy S24 Ultra. Only the side-by-side layout, captions and
fades were added. [How the video was made](media/README.md#then-and-now-video--november-6-2026).

The earlier [landscape screenshot](media/ocean-landscape.png),
[portrait screenshot](media/ocean-portrait.png) and video predate the 1.1.0
appearance controls and 1.2.0 reef additions. The installation guide includes
newer coral portraits, camera controls and completed public updates through
1.6.0. The 1.4.2 release
notes add a native fish before/after comparison. The [1.6.0 gallery](releases/v1.6.0.md#native-android-captures)
shows that version's fluorescence and full coral redistribution in frozen emulator
test frames. Existing media retain their
original version labels and capture descriptions.
The short preview is silent, so you can add your own licensed soundtrack.

Feedback is welcome in [Issues](https://github.com/ShakieVan/Ocean-LiveWallpaper/issues).
Please include your phone model, Android version and Ocean version, but no private data.

## Version History

Newest first. Each entry links to its release notes.

APK downloads are offered for the five newest versions (currently 1.31.2, 1.31.1, 1.31.0, 1.30.0 and 1.26.0), for 1.24.2 and
1.24.1 (the switch to Ocean's own signing key), for 1.0.3 and for 0.9.0, the first release. Older
release pages have been removed (1.25.0 on December 15, 2026; earlier versions on November 15,
2026). Their notes remain here; a download link in them now leads to that version's tag page, which
has no APK.

**1.31.3:** fixes hooked upper pectoral tips on the Butterflyfish, adds species-calibrated
multi-ray pectoral waves with biological ray fanning/furling and gentle back-paddling, and softens
the middle of pectoral, caudal, and median fins while keeping outer rays and bodies firm.
[Release notes](releases/v1.31.3.md).

**1.31.2:** natural outer-pectoral rowing and inner-pectoral pivot flaring in slow turns, with
relaxed body curvature for deep disc-shaped reef fish instead of curling near their spine limit.
[Release notes](releases/v1.31.2.md).

**1.31.1:** decouples the Longfin Bannerfish's long dorsal streamer from tail and pectoral strokes
so it trails purely passively from water flow, turns and gentle reef current.
[Release notes](releases/v1.31.1.md).

**1.31.0:** 3D lateral-line swimming physics, 3-link gossamer-tip Kutta-spline tail fins that flow
tangentially into their own wake, filigree multi-ray 3D figure-8 / feathering pectoral fins and
calmer, nearly half-cadence cruising strokes with longer natural glide phases.
[Release notes](releases/v1.31.0.md).

**1.30.0:** out of beta — consolidates the 1.23.1–1.26.0 beta series and introduces rebuilt,
physics-driven Actio = Reactio fish and fin motion: calmer, readable tail and pectoral strokes with
real thrust per beat, thinned passive fin membranes that flex against water drag, asymmetric
pectoral airbraking and outer-rowing in gentle turns, smooth Burst-and-Coast gliding and rare
C-start escape turns.
[Release notes](releases/v1.30.0.md).

**1.26.0 (Beta):** a grounded reef. Rocks rest on the seabed and on each other, corals in all four
distributions grow on supporting rock, and the giant clam has two large ribbed valves. Big fish no
longer brush along the nursery corals, no fish stays behind the camera after the on-site view, and
soft precomputed reef shadows lose their thin dark lines at rock bases.
[Release notes](releases/v1.26.0.md).

**1.25.0 (Beta):** the swell gains a fourth level, normal, between gentle and strong, on a slider
with four named levels. Saved settings keep their swell.
[Release notes](releases/v1.25.0.md).

**1.24.2 (Beta):** the first version signed with Ocean's own release key, handed over from the
previous key so that Android updates without uninstalling. Otherwise the same as 1.24.1.
[Release notes](releases/v1.24.2.md).

**1.24.1 (Beta):** prepares the switch to Ocean's own signing key. The updater accepts a new
version whose key the current key handed Ocean over to, reads the release list for the newest
version and checks again right after an update. Still signed with the previous key.
[Release notes](releases/v1.24.1.md).

**1.24.0 (Beta):** a third water-surface style, **Natural**: waves from all directions cross,
pile up into peaks and fade again. Wave strength now reaches from 10 to 300 %, and natural waves
have their own tempo slider.
[Release notes](releases/v1.24.0.md).

**1.23.2 (Beta):** the same picture with less graphics work: repeated calculations for light,
shadows and light shafts are gone, and two unused textures are no longer loaded at every start.
[Release notes](releases/v1.23.2.md).

**1.23.1 (Beta):** the swell grows toward you and rolls on overhead instead of fizzling out
before the reef, and the surface straight above shows wave ridges instead of one flat colour.
[Release notes](releases/v1.23.1.md).

**1.23.0:** lively waves with short, curved crests instead of a checkered pattern when you look
sideways, and two new sliders for wave strength and unrest under **Light & Water**.
[Release notes](releases/v1.23.0.md).

**1.22.0:** fish that swim through water: no more twitching, strokes that fit each fish and its
speed, fins first and body after, and tail, dorsal and anal fins that trail their base.
[Release notes](releases/v1.22.0.md).

**1.21.2:** a hidden look back: tap the installed version five times under **Settings > Updates**
to see the very first build next to 1.21.1. [Release notes](releases/v1.21.2.md).

**1.21.1:** particles and plants now really move in step with the fish in the swell, and
clownfish part the anemone tentacles. [Release notes](releases/v1.21.1.md).

**1.21.0:** out of beta — everything from 1.13.1 to 1.20.2 in one stable release, and the
suspended particles now ride the swell with the fish. [Release notes](releases/v1.21.0.md).

**1.20.2 (Beta):** lighter young fish with practically the same picture. [Release notes](releases/v1.20.2.md).

**1.20.1 (Beta):** less graphics work with practically the same picture. [Release notes](releases/v1.20.1.md).

**1.20.0 (Beta):** light patterns without flicker, a real on/off for the moving water light, new defaults for new
installations and a camera that turns all the way round. [Release notes](releases/v1.20.0.md).

**1.19.1 (Beta):** the new light patterns on fish and plants too, and smoother fins without small twitches.
[Release notes](releases/v1.19.1.md).

**1.19.0 (Beta):** light patterns on reef and sand modelled on a ray-traced reference — an irregular net on the
reef tops, soft drifting clouds of light on the deep sand. [Release notes](releases/v1.19.0.md).

**1.18.2 (Beta):** the sun rays fade out smoothly toward the horizon instead of ending at a hard line.
[Release notes](releases/v1.18.2.md).

**1.18.1 (Beta):** sun rays modelled on a ray-traced reference — brightest near the surface, wider,
drifting with the waves. [Release notes](releases/v1.18.1.md).

**1.18.0 (Beta):** sun rays that follow the waves — bright below flat troughs, scattered below sharp crests,
appearing and vanishing with the waves. [Release notes](releases/v1.18.0.md).

**1.17.2 (Beta):** a calm picture when switching the phone on while it is still moving.
[Release notes](releases/v1.17.2.md).

**1.17.1 (Beta):** the reef ring now stands on solid ground: rocks embedded in the sand,
stacks narrowing upward, no overhangs. [Release notes](releases/v1.17.1.md).

**1.17.0 (Beta):** a **reef all around** the on-site camera, sand to the horizon and fish
beside and behind you. [Release notes](releases/v1.17.0.md).

**1.16.0 (Beta):** **Swell** rolls long waves over the reef (surface, light bands, plants
and fish in one rhythm) and a **Water level** slider brings the surface closer.
[Release notes](releases/v1.16.0.md).

**1.15.1 (Beta):** lively waves now travel as directional, overlapping wave trains
with much sharper crests. [Release notes](releases/v1.15.1.md).

**1.15.0 (Beta):** choose **Classic** or **Lively** water-surface waves (5–20
overlapping waves after afl_ext, MIT) under **Light & Water**; the reef light
patterns stay unchanged. [Release notes](releases/v1.15.0.md).

**1.14.1 (Beta):** steering roll stays 1:1 regardless of the tilt effect,
parallax uses the same 1:1 percentage as the on-site camera, and the pivot
distance gains a level 0 (in the camera) and now applies to the on-site camera
too. [Release notes](releases/v1.14.1.md).

**1.14.0 (Beta):** new **Camera mode** under **Tilt & Gyroscope**: the
**On-site camera** repeats every phone rotation 1:1 as if you held a camera in
the reef, relative to the posture at the last alignment; **Parallax** uses the
same rotation as a mirrored, limited orbit. [Release notes](releases/v1.14.0.md).

**1.13.3 (Beta):** decouples X-axis pitch posture changes (laying the phone down
from an upright calibration or standing it up from a horizontal calibration)
from 3rd-axis roll extraction so Y-axis rotation keeps the reef horizon level
regardless of initial posture. [Release notes](releases/v1.13.3.md).

**1.13.2 (Beta):** fixes reef horizon tilting when rotating around the vertical
Y-axis past $\sim 45^\circ$ while holding the phone upright or quasi-upright,
keeping the horizon level across the full $\pm 180^\circ$ look-around range
while preserving 1:1 3rd-axis screen rotation.
[Release notes](releases/v1.13.2.md).

**1.13.1 (Beta):** adds a dedicated **Spirit-level alignment**
(*Wasserwaagen-Ausrichtung*) switch under **Tilt & Gyroscope** so automatic
spirit-level gravity alignment can be turned off to always align the horizon
with the display (`0 rad`) at start, after unlock, and after 5 seconds of quiet
holding. [Release notes](releases/v1.13.1.md).

**1.13.0:** introduces a right-edge **Liquid-Glass register selection wheel**
(*Auswahlrad*) docked at the vertical center with a central left-edge icon bulge
(~1 mm rim peek when collapsed; pull left or tap to open, tap outside to
collapse, with custom vector pictograms, folding register cards and horizontal
submenu transitions) and a **Liquid-Glass bottom-center "Set wallpaper" icon
button**; a dedicated **Tilt & Gyroscope** submenu with the **3rd gyroscope axis
("Rotate screen")** and separate **Invert rotation direction** switch (true 1:1
$360^\circ$ angle, drift-free 3D sensor math even during simultaneous tilting
and rotation, 1:1 spirit-level horizon alignment with flat-screen exception,
horizon-rotated X/Y tilt axes in landscape/upside-down postures, lock-screen
rotation blockade with a 2-second post-unlock full X/Y/Z reset, and 5-second
quiet re-alignment), plus restored original default tilt direction; and
**background update downloads** across app switches with an immediate **Install
update** offer in the menu once ready. [Release notes](releases/v1.13.0.md).

**1.12.0:** responsive gyroscope parallax (~36 ms filter time constant on *fast*
and automatic sensor-rate fallback) with a new **Tilt limits** (*Neigungsgrenzen*)
slider (`100%–500%`, up to 5× wider gyroscope range with gimbal-free vertical
angle extraction) and an **Invert tilt direction** (*Neigungsrichtung umkehren*)
switch; sharper normal-distance coral pores, rock relief, foreground *Pocillopora*
shelter corals and 4× anisotropic fish scale detail with direct **Texture
sharpness** / **Detail contours** coupling, zero extra GPU texture cost and full
**Rock colour** slider support; plus isotropic spherical shelter-coral colliders
and horizontal tangential routing that keep large fish (Butterflyfish, Regal Tang
and Pennant Coralfish) swimming smoothly through the lower and middle reef canyon
without shelter-coral hang-ups. [Release notes](releases/v1.12.0.md).

**1.11.0:** bulbous-tip (*Entacmaea*) sea anemone colonies in soft rose and warm
beige tones on flat 2-slab reef rock foundations (left and sunlit foreground
right) with resident female/male clownfish pairs, interactive 4-fish tentacle
deflection and a **Corals & Clams** toggle; a 3-stem *Pocillopora* shelter coral
with double-sized resident *Chromis* damselfish schools and an optional
shelter-fish shadow toggle; 3D fish-to-fish collision avoidance and exact
right-cliff clearance; expanded $\pm 55^\circ$ horizontal camera rotation; and
major shadow-pipeline, shader and GPU/CPU optimisations (hardware `DEPTH16`
`PCF` for moving fish alongside precomputed soft EVSSM reef shadows, lighter
triplanar/caustic/fish shaders and halved background variant compilation) that
reduce measured battery use below 10%/h on a Galaxy S24 Ultra.
[Release notes](releases/v1.11.0.md).

**1.10.0:** natural **Actio = Reactio** fish biomechanics and smooth gliding
(fin-first propulsion and steering, center-of-mass spine pivoting without inward
curve drift, active asymmetric turn strokes, synchronous 3D labriform
pectoral-fin rowing, and a passive hydrodynamic dorsal pennant on the Pennant
Coralfish), traveling-wave fin flex with orbital reef swell and coral wake
eddies, visible sunlit marine snow particles, two new sliders (*Current & fluid
mechanics* and *Drifting particles*), backlit fin/tentacle translucency and wet
eye highlights with fluorescence unchanged, S24 Ultra battery meter support for
newer firmware, and lighter dynamic-shadow, water-light and per-fish GPU/CPU
work. Phone battery savings have not been measured.
[Release notes](releases/v1.10.0.md).

**1.9.1:** less work per frame for the same picture: shared surface-detail
calculations, no discarded shader work, fewer engine calls per fish and shorter
collision checks. Phone battery savings have not been measured.
[Release notes](releases/v1.9.1.md).

**1.9.0:** precomputed reef shadows, lighter per-frame work, compressed fish
textures and a new expert dialog with optional energy settings. Phone battery
savings have not been measured. [Release notes](releases/v1.9.0.md).

**1.8.5:** more efficient soft-shadow preparation, filtering and projection,
preserving shadow resolution and distance-based softness.
[Release notes](releases/v1.8.5.md).

**1.8.4:** moving caustics on rocks and corals without the blue reflective rim
around their bases. Fish keep their wave-shaped reflections.
[Release notes](releases/v1.8.4.md).

**1.8.3:** more efficient water-light calculations, display timing, texture
transfers and fish route checks, preserving the existing appearance and settings.
[Release notes](releases/v1.8.3.md).

**1.8.2:** adjustable caustic speed, with a calmer 40% default and the previous
speed at 100%. Broader, softer light patches alternate with locally sharp edges.
[Release notes and native preview](releases/v1.8.2.md).

**1.8.1:** finer, livelier caustic light networks across fish and reef, with
wave-shaped reflections. The soft shadows keep their existing behaviour.
[Release notes and native light preview](releases/v1.8.1.md).

**1.8.0:** optional moving water light brings broader, wandering reflections;
distance-softened shadows become wider and fainter farther from their caster.
Enable either switch in **Settings**; both start off. No ray tracing.
[Release notes](releases/v1.8.0.md).

**1.7.1:** gentler fish fluorescence. For the new markings, 100% now matches
the previous 6%; contours and soft fades stay the same. If you lowered your
slider to 6%, return it to 100% after updating for the new normal fish strength.
[Release notes](releases/v1.7.1.md).

**1.7.0:** fluorescent light follows the main fish colour boundaries with soft
inward fades, yellow and turquoise centre-line accents, and cool white
anemonefish stripes. The striped reef fish keeps its existing pattern.
[Release notes and native comparisons](releases/v1.7.0.md).

**1.6.0:** finer fluorescent fish markings, nine individually rooted
Acanthastrea variants, darker brain coral with subtle green edges, and four
layouts that move all 231 regular reef colonies while preserving occupied
fish shelters. [Release notes and native comparisons](releases/v1.6.0.md).

**1.5.1:** the camera shortcut is now a Refresh button for immediate coral
redistribution. Camera reset and sliders remain under **Settings > Camera**.
[Release notes](releases/v1.5.1.md).

**1.5.0:** camera changes wait for Android's final wallpaper selection; outer
reef colonies, four even coral layouts, clearer organ pipes, scrolls, scale
columns and antlers, and refreshed native species portraits.
[Release notes](releases/v1.5.0.md).

**1.4.2:** clearer fish fin attachments, corrected bannerfish and blue tang
texture marks, and gentler shading in small recesses.
[Release notes and native before/after images](releases/v1.4.2.md).

### Earlier Highlights in Detail

- New in **1.6.0**: Refresh now moves the foreground reef, clams and optional
  extra growth as well as distant corals. Nine Acanthastrea variants stand as
  single polyps in each reef region. Fine fish markings are more visible, and
  darker brain coral keeps its glow along narrow green borders.
  [Release notes and native comparisons](releases/v1.6.0.md).
- New in **1.5.1**: tap the Refresh icon beside **Set wallpaper** to choose a
  different prepared coral layout. Camera fine controls moved into Settings;
  gestures in the app preview still work. [Release notes](releases/v1.5.1.md).
- New in **1.5.0**: camera edits appear in Ocean and Android's wallpaper
  preview but reach the active wallpaper only after **Set wallpaper** is
  confirmed. The coral menu can pick another of four balanced layouts; outer
  colonies place each coral form on both sides. All 22 portraits were captured
  again from the current models. [Release notes](releases/v1.5.0.md).
- New in **1.4.2**: local colour corrections for the bannerfish and blue tang,
  protection against overly dark fin attachments at high texture-control
  settings, and gentler ambient occlusion with directional shadows retained.
  All eight species were examined. [Release notes](releases/v1.4.2.md).
- New in **1.4.1**: the two additional clams now sit in the far-right tunnel
  view. Texture sharpness and fine contours have much stronger maximum settings,
  including on the rear reef. [Release notes](releases/v1.4.1.md).
- New in **1.4.0**: fine texture contours, adjustable colour
  saturation and improved texture sharpness, plus one-finger rotation and
  two-finger pan/pinch in the app preview. Broad turquoise-orange discs, thin
  brown-beige coral terraces and slimmer scale columns refine existing types;
  five giant clams rest on the existing reef. [Release notes](releases/v1.4.0.md).
- New in **1.3.0**: finer coral shapes, stronger surface relief and finer fish
  scales, plus blue-violet scale columns. The **Detailgrad** control also
  selects simpler or more detailed coral models. **Corals & clams** now offers
  fourteen independently selectable reef types with model portraits.
  [Release notes](releases/v1.3.0.md).
- New in **1.2.1**: a deeply folded Maxima-style clam with a cobalt-blue glowing
  band, plus artistic fluorescent fish markings. The new **Fluorescence** slider
  controls corals, clams, fish and small schools independently of brightness:
  0% off, 100% normal, up to 200% for an exaggerated glow.
  [Release notes](releases/v1.2.1.md).
- New in **1.2.0**: six additional coral forms double the visual variety from
  six to twelve, joined by three giant clams with bright, striped mantles that
  pulse subtly within their shells. **Fish species** and **Corals & clams** menus
  introduced individual fish and coral switches, expanded to fourteen reef
  types in 1.3.0.
  Eye icons open small portraits rendered from the actual models.
  **Extra growth** adds twice as many colonies at every enabled step and follows
  your coral choices. Moving light rays reach farther sideways.
  [Choose species and adjust growth](INSTALLATION.md#coral-variety-and-extra-growth).

[Third-party notices](THIRD_PARTY_NOTICES.md) | [License texts](licenses/)

Public downloads do not grant an open-source license to the application or its assets.
