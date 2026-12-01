# Solar system simulation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23988621.svg)](https://doi.org/10.5281/zenodo.23988621)

A 3D simulation of the solar system moving through absolute space, in a web page that runs in the browser, with its folder `data` (no installation, no server; it works offline).

**Live demo:** [https://ovidiu-bidian.github.io/solar-system-simulation/solar-system-simulation.html](https://ovidiu-bidian.github.io/solar-system-simulation/solar-system-simulation.html)

## What it shows

The Sun is not still. It moves around the center of our galaxy at about 230 km/s, towards the constellation Cygnus,
at about 60 degrees to the plane of the planets' orbits. The planets do not move on closed ellipses through space:
they follow the Sun, so their real paths are long spirals. The simulation draws these paths as trails, in an absolute
space around the Sun's path, over one revolution of Neptune (about 165 years).

What is real in the simulation (as known today):

- the motion of the Sun through absolute space: speed and direction;
- the orbits of Mercury, Venus, the Earth, Mars, Jupiter, Saturn, Uranus, Neptune and Pluto: real orbital elements
  (JPL, J2000), real periods, Kepler's laws, real sizes of the celestial bodies;
- the orbit of the Moon around the Earth, with its main disturbances by the Sun (Meeus, from ELP-2000/82);
- the rotation axes of the celestial bodies, their surface maps, the light of the Sun, the eclipses of the Sun and of
  the Moon;
- the constellations: the real directions, brightness and colors of their stars (Hipparcos catalogue), among them
  the constellations from which the motion of the Sun was determined (Hercules, Lyra, Columba, Cygnus, Sagittarius,
  Vela and those of Herschel's seven stars of 1783).
- the Milky Way: NASA's map of the glow of our galaxy, in its real place on the sky (brightest towards Sagittarius,
  the center of the galaxy, with its dark dust lanes);
- the stars' own small movements seen from the Earth: the stellar aberration (Bradley, 1728: every star shifted
  towards the direction of the Earth's motion on its orbit) and, for 16 near stars, their parallax (a yearly ellipse)
  and their proper motion (Hipparcos, new reduction, van Leeuwen 2007).

What is not real (visual aids) is listed in the program, in Help → About: for example the minimum apparent size of
the celestial bodies, so that they can be seen from far away, the spin of the bodies (one turn every 10 seconds; in the eclipse views the Earth turns at its real speed, adjusted
to the simulation's), the black umbra of a total eclipse of the Sun, drawn at least 20% of the whole dark spot (in
reality about 1 - 2%), the
background stars, placed at random, the stellar aberration and the parallax shown magnified (with their buttons), the
Copernican theory supporters' parallax (shown only for comparison), and the Moon's trail, drawn as a part of a compressed spiral around the Earth's
trail: an eighth of a loop, from the Moon to the Earth's trail 100 Earth-Moon distances behind it (its real path, one loop about 3.6 AU long and only 0.0026 AU wide, would be just a line beside it).

## The ideas behind the simulation

The simulation is built on a few principles, defined by Ovidiu Bidian in 2026 and written down in the requirements:

- **Real paths through absolute space.** Every motion is computed in one fixed space, the absolute space, through which
  the Sun travels at its real speed and direction. The paths of the planets and of the Moon are not drawn; they come
  out of the real orbits combined with the Sun's motion, as the spirals of their trails. The camera can stay at rest
  in this space, travelling with the Sun ("absolute space" mode), or follow a celestial body ("celestial body" mode).
- **Two reference systems for every view.**\
  The view's own system is where the camera moves: for a celestial body,
  the body's frame (its center, its rotation axis, and its equator from the node where the ecliptic crosses it going
  north, on the Earth the vernal equinox).\
  The camera's head system works like a camera on a pan/tilt head: +x is the
  direction the head faces (forward), +y the tilt axis (left), +z the pan axis (up). Both are drawn on the screen: the
  ecliptic and the equatorial axes of the body, with the equatorial plane, and, in the replay of a camera log (a test
  aid), the head of the recorded camera.
- **A camera path.** Each view moves the camera on a defined path in its own system; for example, the pole view moves
  it on a circle C around the body, tilted to the equator by the C angle.
- **Automatic and manual control.**\
  The keys and the mouse wheel are the automatic control: they move the camera
  along its path and set an automatic view, which keeps the body at its place on the screen.\
  The mouse is the manual control: it always grabs the image, as on a touch screen, and adds a look relative to the automatic view, kept
  through every movement.\
  The final view is the automatic view plus the manual look: you can look at the sky while
  the camera walks around the body, and the sky then turns on the screen as the automatic view turns. The moves never
  turn what is seen faster than 30 degrees per second; the turns of the picture (north up / south up, switching the
  pan) are made at 90 degrees per second, always one way.
- **One camera move** for Home and for every change of view of the same body: the path first, then the speeds, in 2 to
  4 seconds, from rest to rest, the view turning to the new one all along the way.
- **The way to another body** is a travel in space: the camera goes with the body it leaves and comes slowly behind it
  on its orbit, crosses the distance in between fast on a smooth curve, and arrives going with the new body; the time
  runs all along, the bodies drift on the screen, and the user only watches (3 to 8 seconds by the length; between the
  Earth and the Moon 2 seconds).
- **All the views** are built on these principles: the pole view first, then the tilted meridian view, with the same
  keys for the same jobs in every view (for example W/S tilt the camera's circle and E/C walk on it, in the pole view and
  in the tilted meridian view, and A/D move the camera on its parallel in both); at an M angle of 90 degrees the tilted
  meridian view is the classic view on latitude and longitude, so a separate meridian view is no longer needed; the
  Sun, Moon and Earth locked views are built on the pole view's leveled pan on the body ecliptic, with circle C fixed
  at 38 degrees, turning with the Sun (the Moon, the Earth): the picture is always level and never upside down, the
  body keeps its place on the screen in every movement while it is in view, and the Sun swings up and down only as
  much as the orbit is tilted; absolute space follows them with rules of its own.
- **The pole view** has two pans, both the same at both poles.\
  In the leveled pan the rotation axis stays vertical on the screen, with the north pole at the top, or the south pole at the top when the camera is below
  the equator (the picture turns by 180 degrees only when the camera clearly passes to the other side: a band of
  ±10 degrees). On the Earth, closer than 30 Earth radii, the information panel shows the right ascension and
  declination (J2000) of the view direction instead of its pan and tilt, as a telescope on the Earth gives them: point
  the view at a star and read its catalogue coordinates. A button next to "RA / Dec" switches to "adj. J2000": the
  coordinates adjusted to today's date (the precession of the Earth's axis since 2000). With the body put far from the
  center, the circle's angle follows the look (as far as the picture can stay upright), so the body keeps its place
  near a pole too.\
  In the polar pan the rotation axis swings between the poles: the pole near the camera is at the top while the camera
  goes round it, and the moves are the same at both poles.

## The stars' own motion

On the Earth, in the pole view's leveled pan, closer than 30 Earth radii, the information panel has four more rows.
"Stellar ab." shows the stellar aberration: every star is seen shifted towards the direction in which the Earth moves
on its orbit (at most 20.5"); its button magnifies it (x62.5 to x250), and in a year each star draws a short line near
the ecliptic, an ellipse between, a circle at the ecliptic poles. "Parallax" shows, for 16 near stars, their yearly
ellipse around their place (magnified x4000 to x20000), and "Proper m. / yr" their own motion across the sky, seen in
their yellow trails; the other stars stay at their places, the reference against which the near ones move. A last row
gives, for the star nearest the cross, its catalogue parallax and the parallax the supporters of the Copernican theory
would measure (the Sun and the stars fixed): it is not real, only a comparison, as explained in Help → About.

## Walk in the sky

In absolute space mode the camera is not tied to any celestial body: it stays at rest relative to the Sun, so it
travels with the Sun through absolute space at about 230 km/s ("Cam speed" in the information panel), and moves
in other directions only when the user moves it. Here it looks around and moves among the trails of the planets, with the real
constellations behind them: Cygnus, the direction in which the Sun moves around the center of the galaxy;
Hercules (lambda Herculis) and Lyra (Vega), near the solar apex found by Herschel in 1783; Columba, the antapex;
Sagittarius, towards the center of the galaxy; Ursa Major and Ursa Minor, Centaurus and Crux, Carina, Octans.
All the trails run towards Vela, opposite Cygnus: the direction from which the Sun comes.

https://github.com/user-attachments/assets/38069d98-4ba8-4d3d-9f91-202c3ee40b27

## Sun rotation around planets

Seen from a planet, the Sun seems to turn around it: once a year around the Earth (yes, the Sun rotates around the Earth),
once in about 29.5 years around Saturn (yes, the Sun rotates also around Saturn, everything depending on the chosen reference system).
This is the motion people saw for thousands of years, and it is only relative (to the chosen reference system): in absolute space
the planet does not stand still at the center, it follows the Sun along its path through the galaxy.

In these two videos the camera travels with the planet (the reference celestial body).
Around the Earth, the camera looks towards Vela, the direction from which the Sun comes: the Sun turns around the Earth, while all
the trails run away towards the same point in Vela.
Around Saturn, the camera looks towards Centaurus and Crux: the Sun, with the inner planets around it, makes a full turn around Saturn
while their trails, twisted around the Sun's path, always run towards Vela.

https://github.com/user-attachments/assets/fe950ab0-0b5a-400a-bdfb-dbfdb159049a

https://github.com/user-attachments/assets/cd1e935e-f72b-4811-be28-34aad8edef6b

## Example: the planets seen from Saturn

The camera travels with Saturn through absolute space (Saturn is the reference celestial body). Far away, at the
top of the picture, the Sun moves along its path towards Cygnus, and the inner planets follow it: their yellow
trails twist around the Sun's path, the spirals they draw in absolute space. The zoom screen (the "T" key) shows
the Sun and the planets near it, with their names in its corner.

https://github.com/user-attachments/assets/e03716b3-45bc-4b04-a848-d7cda1d23848

## Example: the retrograde motion of Mars

Seen from the Earth, Mars usually moves in one direction against the stars, but for about two and a half months, while the Earth
overtakes it on its inner orbit, it stops, moves backwards and then turns again: a loop on the sky. The simulation
shows it without any special code: it follows only from the real orbits of the Earth and of Mars. The picture under
the video was traced from it (the Earth as the reference celestial body, one dot every 2 seconds).

https://github.com/user-attachments/assets/8ba0c998-d300-4b44-9d25-85f9814e0080

<img width="1764" height="800" alt="Mars_retrograde_path" src="https://github.com/user-attachments/assets/b9d2a074-0685-43c6-bd57-42c6907c9050" />

## Eclipses of the Sun and of the Moon

The eclipses are not drawn on purpose: they follow from the real orbits of the Earth and of the Moon and from the
real sizes of the Sun, the Earth and the Moon. For every point of a surface the simulation computes how much of the
disk of the Sun is covered by the other body, so the shadows have a dark center (umbra) and a soft edge (penumbra).\
In the first video (the Moon as the reference celestial body, Earth locked view) the shadow of the Moon crosses the
Earth: an eclipse of the Sun, total only in the small spot of the umbra.\
In the second video (the Earth as the reference celestial body, Moon locked view) the Moon enters the shadow of the Earth and turns copper red: it is lit
only by the sunlight that the atmosphere of the Earth bends into its shadow, mostly red. In these two views the other
body is drawn larger (or smaller) than real, so that it can be seen, but its place and its shadow stay real.

https://github.com/user-attachments/assets/a889ed82-bb39-40ba-ba99-891f224d293e

https://github.com/user-attachments/assets/79f34e43-c585-4be8-be82-ed102b1a7f6d

**The eclipse views** (v_4.1). In the Sun locked view of the Earth, with the camera within 50 000 km of it, an
eclipse of the Sun is shown by itself when it comes: from 1 hour (of the simulation's time) before the Moon's
penumbra touches the Earth, the simulation slows to 30 min/s, the Earth turns at its real speed adjusted to it, and
a text at the top announces the eclipse; at any speed the simulation never steps over it, and afterwards the speed
chosen comes back. The lunar eclipse view does the same in the Sun locked view of the Moon (within 32 000 km), for
the eclipses whose red umbra reaches the Moon. A view starts only when at least 40% of the shadow will be on the
side the camera sees: walk the camera towards the Sun's side with E or C. In a total eclipse of the Sun the umbra on
the Earth is black; so that it can be seen, it is drawn at least 20% of the whole dark spot (in reality it is only
about 100 - 270 km wide).

## How to use it

Open the [live demo](https://ovidiu-bidian.github.io/solar-system-simulation/solar-system-simulation.html) (Edge, Chrome or Firefox),
or download the whole simulation (on GitHub: Code -> Download ZIP, or the zip of a release), unpack it, and open
`solar-system-simulation.html` from the unpacked folder (Edge or Chrome). The page needs its folder `data` next to it
(the textures and three.js); without it, the start screen says so.

- the menu (upper left) chooses the reference system: absolute space, or a celestial body that the camera follows;
  each celestial body has several views (tilted meridian, pole view, Sun locked; on the Earth also Moon
  locked, on the Moon Earth locked);
- the information panel (upper right) shows the data of the celestial body; "Start/Stop" and "-" / "+" set the motion
  and the speed of the simulation; the reference axes button (or the "J" key) chooses which axes of the celestial
  body are drawn: both, none, the equatorial ones or the ecliptic ones;
- the "T" key opens the zoom screen, a telescope that follows the mouse: 4× to 20× ("+" / "-"), with the stars and the
  celestial bodies magnified (from far away the Sun up to 80% of its height), the names along the axes and, from 7.6×,
  the Moon's spiral around the Earth's trail; while it is on, the mouse stays in the picture (Esc frees it), and with
  Shift held the telescope moves 10 times slower, for fine aiming;
- Shift + drag turns the view 10 times slower too, to put a star exactly at the center (on the Earth, near it, the
  information panel then shows its right ascension and declination; near the celestial poles, at Polaris or Sigma
  Octantis, only this fine aiming gives a meaningful right ascension);
- in the Sun locked view of the Earth or of the Moon, near it, the eclipses come by themselves (see "Eclipses of the
  Sun and of the Moon");
- the Home key, and every choice of a celestial body or a view in the menu, bring the camera to the view's Home
  position in one smooth move of 2 to 4 seconds, or on the way to another body (see above);
- Help → Controls lists the keys and the mouse controls of the current camera mode.

## Requirements

The simulation was built from written requirements, kept in this repository and updated with every version:
- `Requirements/requirements_EN.req.txt` (as a page: `Requirements/requirements_EN.html`): English
- `Requirements/specificatii_simulare_RO.req.txt` (as a page: `Requirements/specificatii_simulare_RO.html`): Romanian,
  mirrored line by line

The pages' links to the architecture and to the tests are not part of this repository.

The versions are the git tags: `v_X` for the simulation and `specs_v_X` for the requirements at the same level. Each
tag carries the list of its changes.

## Background

This simulation is for scientific and educational purposes. It is also a support software for the book
"Marea greșeală a „marelui” Einstein" by Ovidiu Bidian (Artpress, ISBN 978-973-108-587-6).

To cite it: Ovidiu Bidian, *Solar system simulation*, Zenodo, 2026, https://doi.org/10.5281/zenodo.23988621
(this DOI always leads to the latest version; each version has its own DOI on Zenodo).

The software was written by Claude Code (Anthropic) under the direct and close requirements and supervision of
Ovidiu Bidian: the requirements, the review of every version and the tests are his.

## Credits

- [three.js](https://threejs.org/) (MIT license): 0.187.0, shipped in `data/three` (newer versions can be tried from About)
- Surface maps of Mercury, Venus, the Earth, the Moon, Mars, Jupiter, Saturn and its rings, Uranus and Neptune:
  [Solar System Scope](https://www.solarsystemscope.com/textures/), CC BY 4.0
- Map of Pluto: NASA / JHUAPL / SwRI (New Horizons, PIA11707), public domain
- Stars and constellation lines: [d3-celestial](https://github.com/ofrohn/d3-celestial) by Olaf Frohn (BSD 3-clause),
  from the Hipparcos catalogue
- Milky Way: NASA Goddard Space Flight Center, Scientific Visualization Studio,
  [Deep Star Maps 2020](https://svs.gsfc.nasa.gov/4851) (from the Hipparcos, Tycho and Gaia catalogues)
- Orbital elements: JPL; orbit of the Moon: J. Meeus, Astronomical Algorithms

## License

MIT (see `LICENSE`), for the code and the requirements. The surface maps and the star data keep their own
licenses (see Credits above).
