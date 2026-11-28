# Qwebgpu

Open [plague.local:8443](https://plague.local:8443/) to play on the LAN. The Arch service reloads open tabs after edits. [Service setup](../README.md#running-qwebgpu).

For a separate loopback-only session, stop the service first or choose a different port.

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory Qwebgpu
```

For the loopback command above, open `http://127.0.0.1:8000/`. If the browser
blocks autoplay with sound, click the opening frame or press a key to start the
clip with its soundtrack. The server reads the
September 1994 retail files from `Qwebgpu/MS-DOS`, a symlink to the
repository's `MS-DOS` directory. On a fresh tab, `BQUAR1DK.AVI` plays
before the startup screens. Use the manual to enter the three-digit
response if copy protection is enabled. Press a key or tap the animated title to reach the main menu. Use Up/Down
or W/S to select and Enter or Space to activate. The mouse highlights a row
on hover and opens it on click. Load opens the five retail save
slots. Enter selects a slot, Y/N answers the restore prompt, and Escape leaves
the slot list. **New Game** loads the Core and fades from WAIT.IMG into the
cab. A key or click dismisses the retail welcome text. Escape opens the
menu and Resume returns to the cab. **Quit Game** plays `BQUAR2DK.AVI` and returns to the
logo and title sequence. Space, Escape, or a click on the video skips it.
Reloading the same tab retains the opening video's play state and a
successful manual response. If an AVI is absent from the game directory,
startup or restart continues without that clip.

## Configuration

The served [config.json](config.json) contains the default settings. Set
`"copyProtection": true` and reload the page to enable the original manual
challenge; it is disabled by default. When enabled, `COPY.IMG`, `COPYFONT.SPR`
and `PW.ENC` are required in the selected game folder. This setting does not
modify the DOS executable or its disassembly.

Set `"demo": true` to use the shareware files from `Qwebgpu/QDEMO`
(linked to `DEMO/`); `"demo": false` retains the retail SKIPIT path.
Demo mode plays `lakeshore.mp4` first while loading the Core assets in the
background. The red `QTITLE.GIF` screen shows the current filename and the
percentage of startup jobs completed before entering the
same native driving loop as SKIPIT using demo data. The demo uses WASD or the arrow keys to drive and J or Z for its power-60 jump. Press N to engage nitro. The demo starts with three charges. Each press sets the cab speed to 600 and requires 40 driving ticks before the next charge can fire.
Both modes use the same world-space asphalt on Core road tiles 0–2, with color sampled from the original unmarked pavement. Wear, aggregate and narrow cracks vary across cell boundaries. Chase view displays the live navigation CRT face-on at the lower right.
The demo starts at full display resolution. Minus and plus step between 320×200 and monitor resolution. P pauses until the
next key press. Escape opens the
Y/N exit prompt. Y plays the original credits for 180 retraces and N
resumes driving. The title and credits use the demo's nine-unit DAC fade.
The existing night cubemap uses the purple from SKIPIT Core palette entry
81 (six-bit DAC 8, 4, 10), independently of the optional HD skyline key.
The map uses the demo overlays' palette without the still-unrecovered palette
overrides. Demo Core loads the original mine, wall gun, muzzle flash, tracer and missile assets. Fixed hazards use QDEMO’s four-phase scanner and its own placement and sprite tables. Demo engine audio, other actors, player weapons, fares and the
original menu are not yet ported; demo shading and other renderer differences
also need work. This is not yet demo parity.
The demo jump and gravity updates use QDEMO's rate-adjusted movement table
(`floor(12*i/rate)`, minimum one for nonzero entries), evaluated at the browser's
fixed 35 Hz step; retail uses a different vertical-motion path.
The power-60 jump also seeds QDEMO's rate-adjusted landing counter; the browser
consumes that counter at touchdown and preserves its residual power. The queued
QDEMO landing sound remains part of the unported audio path.
The native path does not run an executable or use an emulator, DOS4GW or
retail game files. [Driving comparison](../disassembly/QDEMO/README.md#shared-driving-code).
The demo path ignores `developerMode` and `copyProtection`; those settings
continue to apply to retail. `demo` takes precedence over the earlier
`shareware` setting when both are present.

Set `"fileUpload": true` and reload to show a **Select game folder** link.
The link opens the optional folder picker. A selected folder replaces the
served files for that session. Choose **Use served files** to return. The
upload option is disabled by default.

The web server must follow the symlink for the chosen `MS-DOS` or `QDEMO` directory. Anyone
who can reach the server can request files from that directory, including
save files; bind it to a trusted interface or restrict access. With folder
selection enabled, the browser reads the selected files through its local
file API. The menus and intro use the original 320×200
framebuffer with 4:3 display correction. Gameplay fills the browser viewport.

The included Qwebgpu service blocks `MS-DOS`, `graphics` and all but a small
HD allowlist in demo mode. The allowlist contains the shared taxi, monitor,
license plate and night cubemap, plus optional PNG replacements named
`QTITLE`, `SKY`, `CAB`, `LDOOR35` and `KFLOOR`. Only supply replacements
you have permission to distribute; an allowed filename is not a rights check.
The taxi and monitor are CC BY 4.0, and the sky is CC0 (see their attribution
below). Review the plate and all other files and their rights separately
before publishing. A generic static server, including the example above,
does not enforce these restrictions. This is not a distribution license or a
complete public-deployment audit. The included service only accepts
private-network clients; restart it after server changes.

The OVH deployment at `https://www.lakeshoretechnical.com/qdemo/` uses the
separate loopback-only `qdemo.service` and an nginx reverse proxy. Its
`QDEMO` directory contains the demo files; `MS-DOS`, the retail graphics
export and the retail `KSKY.png` replacement are excluded. Only the
demo-specific HD replacements and shared taxi, monitor, plate and night
cubemap are served. Deployment is a snapshot, not an automatic sync from
this repository. Run `./deploy.sh` from the repository to deploy manually.
It reads the SSH username, password and IP from the first three lines of
`~/.ovhcloud`, requires a previously trusted SSH host key, and expects the
nginx route and enabled user service to be installed already. It forces demo
mode in the deployed configuration without changing the local config, copies
only allowlisted HD assets, restarts the service, and retains the previous
snapshot outside the public web root. The service files are in
`services/qdemo/`.

### HD IMG replacements

Place a PNG in `Qwebgpu/HD` using the exact stem of the original IMG.
For example, `HD/KSKY.png` replaces `KSKY.IMG` in the Core when you start
a New Game. Both `.png` and `.PNG` work. Reload the page after adding an
image. The renderer uses the original IMG when a replacement is unavailable.

Match the original framing. The skyline uses the top half of its image, and
cockpit and door PNGs use alpha for their windows. Screen overlays keep
their original positions. Sprite banks and the floor texture atlas continue
to use their retail assets.

The [graphics export](graphics/) contains the 43 retail IMG rasters and 90 individual floor tiles. The [IMG format notes](../README.md#img) describe dimensions, tile numbering and palettes.

### Night sky and clouds

The renderer recognizes a nearly uniform color across the top of an HD sky
PNG. It keys out pixels of that color, including small variations in the Core's
purple fill, to reveal a star cubemap and moving volumetric clouds. The
black buildings wrap around the horizon. Each viewing ray selects a bearing
and elevation in the silhouette, keeping each rooftop at a fixed angle as the
camera turns or pitches. Both the retail IMG and the HD PNG use this mapping. The
key color tints the stars, atmosphere, clouds, and ambient lighting on city
surfaces. Districts without a keyed PNG take their tint from the retail palette.

The same six 2048 × 2048 cubemap faces are shared by all districts. The local
WebP stores a grayscale reprojection of Greg Zaal and Jarod Guest's 8K
night panorama so the renderer can apply each district's tint. [Qwantani Night (Pure Sky)](https://polyhaven.com/a/qwantani_night_puresky), [CC0 license](https://polyhaven.com/license).

The cloud pass ray-marches a 3D density texture through a layer above the
city. A world-space wind moves the density, and clouds obscure the stars as
they pass in front of them. Shallow views use less cloud opacity, and the
cloud highlights remain visible overhead as the sky darkens.

### Driving and display controls

| Input | Behavior |
| --- | --- |
| W, S or Up, Down | Apply forward thrust or brake. Holding S through a stop engages reverse. Release both to coast. |
| A, D or Left, Right | Turn the wheel left or right. Steering acts on signed speed and centers on release. |
| Alt | Suppress steering input and let the wheel center, as in the original keyboard path. |
| Enter | Sound the retail cab horn once. |
| F1, F2, F3 | Look out of the left window, through the windshield, or out of the right window. F2 restores the default dashboard framing. Both side views are level. |
| Z | Trigger the original hover impulse to hop over obstacles. |
| Mouse | Click the driving view to capture the pointer. The browser uses raw relative movement when available, falling back to ordinary pointer lock. Click again after returning from settings or a lost capture. Look up to 100° left or right and 45° up or down in the cockpit. In chase view, move horizontally or vertically to orbit the cab. Continuing upward after the boom reaches the cab's bottom moves the camera closer and tilts it toward the sky; moving back reverses this without changing the saved zoom. The camera stays pointed in its world direction when the cab turns, then smoothly follows the cab after two seconds without mouse movement, only while the cab is moving. |
| F | Toggle between cockpit and chase. New Game starts in the cockpit. Entering chase requests mouse capture for unlimited horizontal orbit; returning to the cockpit centers and levels the view. |
| V | Toggle the two white headlights. New Game starts with them on. |
| Mouse wheel | Zoom continuously in chase view, including while the pointer is captured. Roll forward to move closer. The distance is remembered when switching views. |
| M | Open the city map. Click a colored bay or use the arrow keys to select one. M or Escape returns to driving. |
| C or ] | Advance CD music to the next track, wrapping to track 02. C matches the DOS next-track control. |
| [ | Select the previous CD track. |
| P | Pause or resume CD music. |
| Tilde / backquote | Open Settings from the main menu or while driving. Tilde, Escape or Close returns to the game. |
| Minus, plus | Step the actual render resolution. Both the main keyboard and keypad work. The selected dimensions appear briefly. |
| Escape | Open the options menu. Resume retains position, wheel angle, momentum, camera and resolution. |

The lowest mode is 320×200. Widescreen steps include 640×360, 1280×720,
1920×1080 and 2560×1440 when they fit the display. Gameplay defaults to the
display's native pixel dimensions, subject to the device's texture limit.
Open Settings with tilde to set horizontal FOV from 60° to 120° in one-degree
steps. The default is 109° to frame the windshield and dashboard monitor. The 64° setting uses the retail projection. The zoom wheel controls the
chase boom independently. It shortens when it crosses a wall or deck, but
ignores geometry entirely above the cab so overhead gantries do not pull it in.
At minimum zoom it sits just above the modeled cab bottom; at maximum zoom
its unobstructed boom reaches 600 world units.

Settings also offers xBR-style texture upscaling from 2× to 4×, FXAA and
texture contrast-adaptive sharpening. Each starts off and is saved separately.
Texture processing applies to world materials and the taxi's base-color maps,
including at native gameplay resolution. The scaler uses a single-pass 45°
corner rule, not the full xBRz algorithm; taxi upscaling applies when the
texture is magnified. FXAA applies to the gameplay render only. None of these
effects filter the title, menus, map, video or fallback Wayfinder canvas.
An upper-right counter shows submitted render frames per second, averaged over
one second. Static menus may show zero; it is not a GPU completion or display
refresh measurement. Gameplay targets 60 FPS, but the counter does not
guarantee that the GPU or display presents every submitted frame.

The accepted exterior size is restored: the supplied GLB measures approximately
181.26 long, 68.29 wide and 61.65 high, including its sign. The temporary
20-unit modeled-eye calibration made the car too small beside street signs and
has been removed. These are replacement-model proportions, not recovered DOS
exterior dimensions. The HD cockpit retains its seat alignment and proportions.

Both retail and demo now present architecture at a uniform 2.3× scale on X, Y
and Z, with the Z=20 street plane fixed. Wall materials retain their original
proportions and floor texture coordinates retain their original repeat counts.
MAP cell origins, walls, raised floors, roof caps and wall lights use the same
transform. Antenna and rooftop assemblies scale their sprite dimensions along
with the spacing between pieces; shifting only their bases had created gaps.
Street lamps, stop signs and vehicles keep their accepted dimensions, while
their map positions follow the enlarged district. The camera follows that
placement and chase obstruction uses the displayed geometry. BSP depth ordering
converts the eye position back to original BLK coordinates on every axis.

This is an HD presentation adjustment. The decoded BLK records and simulation
collision/support tables retain the DOS values. Missile and tracer positions,
hit checks, damage and timing retain their existing simulation rules; a cab's
attached impact blast follows the rendered cab when it is on a raised floor.
Chase orbits the fitted model's vertical center. Car-to-wall contact sweeps the
fitted body's oriented box, converting its dimensions back through the 2.3×
world scale. It covers the complete wall segment, including short segments
between the former probes, and advances the cab to the point of contact.
Retail floor support uses the center and the fitted body's four corners;
demo floor support keeps its original center query. The former 120-unit wall
and 100-unit floor offsets extended far beyond the visible car after scaling.
Projectile obstruction and projectile-to-cab hit rules remain independent.
The two white beams originate at the front faces of the GLB headlamp lenses and
follow the cab heading in either view. They illuminate indexed roads, walls and
placed sprites. The lenses and their depth-tested halos are visible from the front.
Beam range is 850 world units. The lighting model has no headlight shadow map.
The rear lenses have a dim running glow and become solid red with a brighter
glow and road spill while the brake/reverse key is held.

The taxi hides its wheel and hub assemblies while preserving the accepted model
fit. Collision bounds use the visible geometry, so hidden wheels cannot collide
with a curb beneath the hover body. A baby-blue glow follows the cab and lights the
ground below it. The model uses its 28 embedded images at their supplied
resolution, including the 2048-pixel maps. Materials use their base color, metallic, roughness
and normal inputs. Window glass blends over the interior and street. The renderer
generates mipmaps for distant views and uses anisotropic filtering.
Chrome reflects a 128-pixel world cubemap centered on the cab. Settings controls
its face-update rate from Off to 60 updates per second; the default is 20 to
reduce rendering work. Off uses sky reflections and skips reflection draws and
uniform uploads. Enabling or changing the setting refreshes one face per presented
frame for six frames, then returns to the selected update rate. Mixed old/new
faces can appear during that refresh; later updates can lag during fast movement.
Reflections do not include the cab or clouds.

The model is *FREE 1950s American Taxi (based on Checker)* by Libau Media. The
port applies placement and uniform scale at load time. [Original model](https://sketchfab.com/3d-models/free-1950s-american-taxi-based-on-checker-d1b10defaed94a1094419e84ca9b0bf1) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

If `HD/cars/taxi/commodore_64__computer_full_pack.glb` is present, its monitor
alone is fitted to the passenger dashboard, facing the passenger with a
10-degree turn toward the driver.
Its housing is shortened to fit inside the cab. Its rectangular
screen displays the Wayfinder arrows and text using `WAYP2.SPR` and the
district palette, without the original circular background, and with
animated CRT-style scanlines and glow. The monitor is placed inside the cab,
and its screen is dark from behind. The monitor is from *Commodore 64 ||
Computer (Full Pack)* by dark_igorek. [Original model](https://sketchfab.com/3d-models/commodore-64-computer-full-pack-1f43612fa2d54041bbe2bdff8164c2cd) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Driving sound uses the installed `ENG7.VOC` loop and `IMPACT.VOC` sample.
Engine pitch follows the SKIPIT playback step in both directions. The browser
reduces engine gain relative to impacts; the original mixer's gain behavior
remains unresolved.
The impact sample uses the original indexed-effect rate calculation. The
head-on wall response requests the impact cue at `0x26489`. Missing or
unreadable driving samples are reported on entering the cab. Other original
effects and speech are not yet implemented; gameplay audio is not 1:1.

The city map assembles the four `KEMOMAP*.ZZZ` images and stamps the district's
`BAYn.DAT` locations using `MAPICONS.SPR`. The cab marker follows the heading
table in SKIPIT. Arrow keys select the nearest eligible bay within the chosen
90° sector; clicking a visible colored icon also selects it. The upper 160
lines scroll in single-pixel steps. The fixed
instrument strip shows the selected bay type, district and relative distance
using the retail map font. The selection carries into the cockpit Wayfinder,
which uses the eight direction lamps, type labels and range digits from
`WAYP2.SPR`. With the CRT model, the instrument is on its screen in both
views; without it, the cockpit uses the separate Wayfinder overlay. Manual
map waypoints are supported, but passenger-driven and other original
destination modes are not yet simulated.

Gameplay targets **60 presentations per second** with one full-detail path.
Three workers prepare the map and lookup tables, world geometry and materials,
and cockpit art concurrently. A separate short-lived worker parses each HD GLB
and assembles its fitted geometry before transferring the arrays for GPU upload.
The GPU clips, projects, textures and
depth-tests the world, draws repeated blocks as instances, applies the district
wall material's backface, transparency and collision flags, and draws the
taxi from `HD/cars/taxi/taxi.glb`. Installations without the GLB use the retail-art cabin and exterior box. The browser renders the full finite MAP rather than SKIPIT's 49-cell neighborhood, grouping shared geometry into frustum-culled instances. Distant surfaces retain the dark palette and haze, while illuminated surfaces, emitters and halos remain visible. A separate 35 Hz fixed step runs
the keyboard driving equations. DOS used a measured frame-rate divisor there.
The intro and wrapper videos retain their own media clocks.

### Driving fidelity and engine state

The original initializes its driving variables at `0x1AD00` and updates them at
`0x1AD98`. Its steering input and centering rates are respectively 1000 and
1536 per frame-rate divisor. These are the high words of overlapping 32-bit
loads at `0x1AF1E` and `0x1AFD4`; an earlier reading reversed them. It
also maintains rotational displacement and rate at DS:1340C and DS:13428,
with a separate skid flag and previous displacement. The browser now carries
those variables through the steering, damping and thrust calculations. It
does not yet reproduce all the game-state events that can affect them, and
its fixed 35 Hz step replaces the original measured divisor. Handling,
including impacts, terrain effects and hover landing interactions,
is therefore not established as 1:1.
Hover ascent samples reverse-facing overhead floors at the cab center using
the original 50-unit clearance. On touchdown,
the browser applies the retail landing displacement sequence to the driver’s eye. Other vertical effects and their event triggers remain incomplete.

The district actor scanner now activates mine-family MAP markers and the four
directional wall-gun blocks and five missile-launcher block types in KCITY. Mines use the retail XY and Z overlap,
district damage word, jump impulse, blast frames and pair of explosion cues.
Unarmoured cab health starts at 400 and is visible in the console. Directional
guns fire ETRACERS sprites on their sweep and burst schedule. Demo tracers apply
3 damage to an unarmoured cab; the retail tracer callback queues its hit reaction
without subtracting hull. The previous added 10-point retail penalty is removed.
Missile walls
alternate their two retail firing positions and headings, play FIREBELC.VOC,
and use directional EMISSILE sprites. A head-on missile impact follows the cab for its twelve blast frames. KCITY missiles deal 70 unarmoured damage. The browser uses
its existing wall sweep for projectile obstruction. Tracer centers stay at world
Z=-20 in demo and Z=-16 in retail, at DOS scale 192 (half the gun's 384).
Missiles launch at Z=-16 and add four per update while below zero. Both games'
logical hit checks accept absolute projectile Z >= -25 and strict XY offsets
inside ±48; those checks do not use the replacement model's bounds or the camera.
Tracers check cab contact before wall obstruction; missiles check obstruction
first. A projectile can therefore register a hit outside the visible mesh.
The original contact region is retained instead of bending shots toward the
replacement body. The complete damage, death,
shared actor scheduling and other weapon paths remain open.

The inaccessible backs of one-sided facades render opaque black below their
existing roofline, with depth occlusion and no lighting, haze or emission.
Street-facing artwork and authored two-sided walls retain their textures.
Missing roofs over inaccessible building volumes are closed with opaque black
caps inferred from the solid one-sided facades. Streets, courtyards, masked
openings and authored two-sided walls are excluded from the inferred boundaries.
Detached panels with free endpoints do not enclose a building and generate no
roof caps. Corner fills continue only from boundaries that reach a MAP cell edge;
interior roof outlines stop at their authored endpoints.
Upper roof caps are clipped to footprints enclosed by walls that reach the road
plane. Elevated sign panels and gantries cannot extend black roofs across the
drivable opening between their supports; stacked building walls retain their
upper rooflines over the solid footprint.
The caps participate in depth occlusion but receive no textures, light, haze or
emission, and do not change collision or floor support. The hover light is
evaluated on the receiving floor.

SKIPIT loads per-district collision and trigger tables and initializes a
128-byte district state array with district-specific values at `0x45340`.
Its save routines serialize 104 address/size ranges, including an array of 50
124-byte records, and restore runtime references afterward. Qwebgpu instead
keeps browser objects for the current car, loaded district, waypoint and
session; it loads the collision/trigger tables but does not yet implement the
original district state machine or save payload restoration. Resume retains
the browser session, not a complete DOS game state.

The cab collects placed street fixtures in SKIPIT’s 49-cell draw order. Within
each block it uses the BSP and orders placements in each leaf by decreasing
distance. A moving cab can contact an origin less than 50 units to either
side and less than 100 units ahead, or behind when reversing. The first
qualifying placement supplies the page and image in `OBJ%d.DAT`.
Classes 4, 5 and 6 give a quarter-, full- or double-speed sideways push.
Class 7 stops the cab, 8 reverses part of its speed, and 9 changes the
speed accumulator. The next driving tick consumes the selected contact before
the wall sweep. The gameplay view stays with the cab during free look and chase.
If a distributed BSP diverges from the BLK directory, complete blocks keep
their decoded contact order. Each remaining block uses one distance-ordered
leaf. Equal-distance contacts use the DOS sort’s tie ordering. [Placement projection and response](street-contact.js).

Settings saves horizontal FOV, vertical mouse inversion, image processing and separate Sound FX and CD audio
volumes under `qwebgpu.settings` in localStorage for the current browser origin.
Both volumes start at 100%. Sound FX includes the
engine, impacts, menu sounds, voices and AVI audio. CD audio controls the
driving tracks and intro CD music. Changing the Sound FX slider plays the menu
click as a preview. Driving pauses while Settings is open.

Expand **Developer console** in driving Settings to see the current position, MAP word and block variant, camera,
render size and district draw counts. `map` prints nearby cells; `walls` lists
the current block's wall endpoints, material flags, texture availability and
facing. `walls dx dy` inspects a neighboring cell. `floors [dx dy]` reports
floor vertices, material, texture parameters and visible side. `report` prints the current
state, map, walls and floors together; `copy` copies that report and the console log
when clipboard access is available. `help` lists commands, and Escape closes
the console without opening the game menu.

To test from another computer, use HTTPS or forward the loopback server over
SSH. Run this command on the client with your Arch username and host address,
then open `http://127.0.0.1:8000/` on that computer.

```sh
ssh -N -L 8000:127.0.0.1:8000 user@arch-host
```

## Current startup sequence

| DOS entry | Browser implementation |
|---|---|
| `0x47C44` | When enabled in the config, reads the prompt strings and character widths from the player's executable, chooses a record in `PW.ENC`, and draws the three-attempt challenge using `COPY.IMG` and the planar glyphs in `COPYFONT.SPR`. |
| `0x2AFF4` | Shows `GAMETEK.IMG` and plays `EXPLO1.VOC`. |
| `0x2B084` | Shows `IEGLOW.IMG` and plays `HYPNO.VOC`. |
| `0x2B0FC` | Plays `TITLE.FLI` up to four times, starts `QTITLE.VOC` once, and polls for input. |
| `0x2AA7C`–`0x2ADFB` | Draws OPTION.IMG and the selected transparent OPTIONC.SPR overlay at coordinates read from the executable. Cold-start navigation skips Resume and Save. |

If browser autoplay blocks audio, the two splash screens continue silently
after the original 180-retrace no-sound delay instead of waiting for input.
Audio becomes available after a user gesture.
| `0x46FC0`, `0x471B4`, `0x4756C`, `0x4779C` | Opens LOADSCR.IMG, reads the five local save headers and draws their descriptions and prompts with SAVEFONT.SPR and ASKFONT.SPR. |
| `0x2C198` | Fades in WAIT.IMG on entry to the game-loading path. |
| `0x2C0F8`, `0x4289C`, `0x310DC` | Reads the district filenames and spawn from SKIPIT.EXE. New Game selects KCITY, loads the map, block geometry and district table pages, and starts at cell (135, 19). |
| `0x2BB24`, `0x2F828`, `0x3D2C0` | Composes the initial stationary street and cab view, draws the neutral wheel, and overlays the two-line welcome prompt before fading up with the KFLOOR palette. |

## The unattended intro and CD music

Let the title run for four passes. DOS follows it with the DRAKESS stills in
order 4, 2, 3, 6, then plays INTRO.FLI and draws the opening Kemo history over
the retained movie frame. The text comes from SKIPIT.EXE and the glyph masks
come from FONT.SPR. Input during the stills returns to the title. A key during
the title opens the menu.

The local FLI decoder handles COLOR_64, LC, BLACK, BRUN and COPY chunks.
The crawl brightens background pixels using four shade tables. The browser
uses an exhaustive nearest-color match. The DOS executable uses a bounded
palette-tree search, so some glyph pixels can differ.

CD audio is optional. For the split *Hard Rock Cab (Japan)* image in PS1/,
run this PowerShell line from inside the `PS1` folder with FFmpeg on your PATH.

```powershell
foreach ($track in 2..12) { $n = '{0:D2}' -f $track; ffmpeg -hide_banner -loglevel error -n -f s16le -ar 44100 -ch_layout stereo -i "Hard Rock Cab (Japan) (Track $n).bin" -c:a flac "../MS-DOS/track$n.flac" }
```

Track 01 holds PlayStation data. Each of tracks 02 through 12 is stereo
16-bit little-endian PCM at 44,100 Hz with INDEX 01 at 00:02:00 in its own
file. The command preserves every sample, including the pregap, and keeps
existing FLACs. The browser
uses its native FLAC decoder and starts track02.flac at two seconds during
INTRO.FLI. Audio continues through the crawl and stops on return to the title.
New Game starts driving music at track 03. Opening the options menu and
choosing Resume preserves the playhead and pause state. Selecting a track
skips its two-second pregap. The browser-specific previous-track and pause
controls supplement the DOS C key. Missing tracks or playback errors appear
briefly in the game and in both the game and browser developer consoles.

The street renderer uses row-major retail wall art, per-face floor scale and
rotation, and the placed sprites in the fourth BLK group. MAP IDs resolve through SKIPIT's descriptor table. Two cells east of spawn,
MAP ID 0x6E selects BLK record 0x6D, which has eight floors, sixteen wall runs
and ten sprite placements. GPU distance shading uses the district RGB target and the
executable's 64 depth bands. For coplanar surfaces within a block, the renderer reads the retail BSP
and uses the camera's position relative to each split plane to break depth ties.
Overlapping walls in adjacent cells still use the panel-area rule. Animated
materials use the active bank, image and masking flags from the district ANIM
sequences. Wall contact spans a complete BLK run. The cab follows supporting
floors using a center probe and four corner probes. Full airborne motion and
pixel-level parity remain open. [Spawn geometry trace](../README.md#the-structure-east-of-the-new-game-spawn).

The darker street uses the full district sky tint; chrome reflections use a more neutral, subdued version. Core streetlights cast the color sampled from each fixture’s artwork. Stop signs cast red from their electronic lettering. The yellow wall panels add a broad warm spill onto the road and cab, with softer highlights on the cab materials. Red wall and overhead bulbs also add a broader cab-only contribution, leaving the street lighting unchanged. Wall halos follow the side carrying the artwork and fade edge-on. The two Omnicorp sign panels cast a broader red light across the façade and pavement. [Sky palette trace and lighting parameters](../README.md#sky-color-and-street-lighting).

## AVI playback

A module worker reads the game AVI, parses the RIFF stream
lists and `movi` records, and decodes the retail 320×184 TrueMotion RGB555
keyframes. Playback reuses one transferable frame buffer. WebGPU expands
the packed RGB555 into RGB, and the Web Audio clock keeps the picture in
step with the original mono 22,050 Hz PCM. Movie frames can be decoded
independently, so the worker can catch up to the audio clock without
decoding intervening frames.

The two retail AVIs use compression mode 6, delta set 0, and vector table 1.
The decoder supports that profile. A few packets end on the final pixel
pair without the next predictor byte. Playback keeps the available delta
in those cases. The adapted decoder and codebook are distributed under
LGPL-2.1-or-later. [Decoder](vendor/truemotion1/decode.js), [license](vendor/truemotion1/COPYING.LGPLv2.1).

The original DOS launch order is recorded in the
[installer trace and AVI layout](../README.md#installer-generated-batch-files).

## Executing the recovered screen

The browser keeps four 16,000-byte VGA planes and a 256-entry DAC palette.
Its GPU shader fetches the index from the corresponding plane for each
pixel, then looks up the color on the GPU. Startup IMG files are decoded as
indices to preserve duplicate palette entries. Fades update six-bit DAC
components in two half-palette writes per pass.

The [JavaScript sprite blitter](indexed-screen.js) implements the opaque and
transparent DOS routines at `0x234BC` and `0x232CC`. The [startup routines](dos-assets.js)
use 32-bit multiplication for the Watcom random step at `0x537BC` and the
signed AX digit comparison at `0x47F14`.

The [renderer](display.js) calls WebGPU directly. FLI frames
upload from the decoder's linear index array. For game screens the same
shader addresses four VGA planes. Palette fades reuse the index texture.
The browser port runs as local JavaScript modules and requires no build step.

### Production package

Run `npm ci --no-audit --no-fund` and `npm run build` in `Qwebgpu` to generate
`dist/`. The production entry, separate district/AVI/vehicle workers, ESM chunks
and stylesheet have hashed filenames. JavaScript uses esbuild's ES2022 minification with source maps;
the build does not enable unsafe arithmetic transforms. Worker URLs point to the
generated worker filenames. Brotli sidecars accompany the text resources.
Game files and HD assets remain separate from this generated code package.

`../deploy.sh` builds this package and stages it with the existing allowlisted
assets. Both included servers negotiate precompressed `.br` resources and mark
hashed JavaScript/CSS immutable for one year. HTML and configuration remain
uncached. The LAN service continues serving the editable source modules and
blocks npm tooling, dependency directories, tests and the audit dump.
`npm run clean` removes generated output and any interrupted build staging.

`vendor/truemotion1/` is copied byte-for-byte, with its readable decoder,
codebook and `COPYING.LGPLv2.1`; it remains external to the minified bundles.
The renderer and GLB loader have no Three.js dependency. Model loading uses
only the local affine math operations in `model-math.js`.
`taxi-manifest.js` centralizes frozen asset paths, node names and mounting
calibration. The vehicle worker chooses 16-bit indices when every final rebased
index fits; larger meshes retain 32-bit indices. Model coordinates, collision
bounds and weapon placement use the same fitting calculations as before.

Pavement uses a periodic 256×256 R8 noise tile with all nine mip levels, baked
once per district load, and explicit shader gradients. Its world-space noise
scales are retained, with an eight-cell repeat. Gameplay presentation interpolates
the fixed-step cab pose; paused screens use the current pose. The 35 Hz simulation
and phase-locked 60 Hz presentation schedule retain their original arithmetic.
World and taxi texture filters remain in their material shaders; optional FXAA
uses one presentation pass and is bypassed when disabled.

Taxi base-color maps already use hardware sRGB decoding. HD skyline, dashboard,
door and menu replacements still composite in the existing encoded color space;
they do not have the manual linearization described in the audit. Their raw
views are retained so the indexed palette, skyline key and fades keep matching.
The indexed-material sharpening path still needs its linearization helpers.

Display teardown clears its FPS interval and releases its GPU resources on game
exit or startup failure. Existing worker handoff termination, listener abort
controllers, halo depth-write settings and reflection draw/upload gates remain.
The optional dynamic-offset uniform ring and pure-data module consolidation were
not applied.

When the manual challenge is enabled, the player types into the game screen. Enter submits, Backspace moves left,
and another digit at the final position overwrites it. Touching the screen
requests the mobile keyboard. The prompt, advances, bitmap font, key-click
sample and result messages come from the selected installation.

Browser wall time supplies the random seed. The browser schedules redraws
and retraces, so cursor cadence, palette transitions and audio timing can vary
with the device. A DOS framebuffer comparison, complete impact and terrain
physics, and restoring the save payload remain pending. The browser reads the selected save header and leaves the
original file untouched.
