# Solar system simulation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23988621.svg)](https://doi.org/10.5281/zenodo.23988621)

&nbsp;&nbsp;&nbsp;A 3D simulation of the solar system moving through absolute space, in a web page that runs in the browser, with its folder `data` (no installation, no server; it works offline).

**Live demo:** [https://ovidiu-bidian.github.io/solar-system-simulation/solar-system-simulation.html](https://ovidiu-bidian.github.io/solar-system-simulation/solar-system-simulation.html)

## What it shows

&nbsp;&nbsp;&nbsp;For thousands of years people have struggled to understand what they saw in the sky and to explain the movements of
the celestial bodies. Over time there were many astronomical observations, hypotheses and disputes, all trying to
answer one question: "how do the planets, the Sun and the stars move in the sky?"

&nbsp;&nbsp;&nbsp;The main goal of this simulation is to draw the movement of the Sun, the planets and the Moon of our solar system. The
long-sought paths of these celestial bodies are shown as yellow trails through absolute space. "Absolute space" is the
concept defined by Newton and confirmed centuries later by the discovery of the Cosmic Microwave Background (CMB,
1964) and of the Sun's motion relative to it (1977): a universal fixed frame of reference, the CMB frame.\
&nbsp;&nbsp;&nbsp;In this simulation the CMB frame is (and will remain) the absolute space in which the Sun and the planets move. This
is the absolute frame of reference that Einstein (the theory of relativity) declared does not exist. But it exists,
and has existed all along, as Newton defined it centuries ago and as the observations since 1964 have confirmed.

&nbsp;&nbsp;&nbsp;This fixed absolute space is the space in which matter exists, is placed and moves. Light (EM radiation, generally
speaking) is a wave in absolute space; electric and magnetic fields are different states of it. Absolute space (the
absolute frame of reference) is everywhere: it is "the support" of matter.\
&nbsp;&nbsp;&nbsp;Spaceships, satellites (natural and
artificial), we, the Earth, the Sun, the other planets: all move through absolute space.\
&nbsp;&nbsp;&nbsp;By detecting their turns
relative to absolute space (with laser gyroscopes, in which the interference of light changes when the direction
changes in absolute space), submarines can navigate in the depths of the ocean for long periods without any other
source of information about their position (radio waves do not reach them there; it is "complete darkness").

&nbsp;&nbsp;&nbsp;Up to version 4.9 the focus of this simulation was the model of the solar system (the orbits, the tilts, the speeds
relative to each other, etc.), not the movement of the Sun and the planets through absolute space. That came later,
after a long discussion with my good friend, Claude. Up to version 4.9 the trails were drawn in the "galactic view"
(the Sun moving around the center of the galaxy, towards Cygnus). But this view is not correct: it treats the Sun and
the planets as moving in a fixed galaxy, which is not true, since the whole galaxy moves through absolute space. So,
for the main goal of this simulation, consider as real only the trails drawn from version 5.0 on.

&nbsp;&nbsp;&nbsp;Version 5.0 is the first "all in" version (real trails in absolute space, views, speeds, controls, movement, etc.),
and it is heavily tested. Further versions are unlikely (only in case of big bugs or, less likely, some changes to the
views). Use it as a "reference version"; up to it, the software was in development.

&nbsp;&nbsp;&nbsp;What is real in the simulation (as known today):

- the motion of the Sun through absolute space: speed and direction;
- the orbits of Mercury, Venus, the Earth, Mars, Jupiter, Saturn, Uranus, Neptune and Pluto: real orbital elements
  (JPL, J2000), real periods, Kepler's laws, real sizes of the celestial bodies;
- the orbit of the Moon around the Earth, with its main disturbances by the Sun (Meeus, from ELP-2000/82);
- the rotation axes of the celestial bodies, their surface maps, the light of the Sun, the eclipses of the Sun and of
  the Moon;
- the constellations: the real directions, brightness and colors of their stars (Hipparcos catalogue), among them
  Leo and Crater, between which the Sun moves through absolute space (the CMB frame), and the constellations from
  which its other motions were determined (Hercules, Lyra, Columba, Cygnus, Sagittarius, Vela and those of Herschel's
  seven stars of 1783);
- the Milky Way: NASA's map of the glow of our galaxy, in its real place on the sky (brightest towards Sagittarius,
  the center of the galaxy, with its dark dust lanes);
- the stars' own small movements seen from the Earth: the stellar aberration (Bradley, 1728: every star shifted
  towards the direction of the Earth's motion on its orbit) and, for 17 near stars, their absolute parallax (a yearly ellipse)
  and their proper motion (Hipparcos, new reduction, van Leeuwen 2007).

&nbsp;&nbsp;&nbsp;What is not real (visual aids) is listed in the program, in Help → About: the background stars, placed at random
(the stars of the constellations are real); the look of the Sun (its surface and its explosions, drawn much faster
than in reality); the spin of the celestial bodies (one turn every 10 seconds; in the eclipse views the Earth turns at
its real speed, adjusted to the simulation's); the minimum apparent size of the celestial bodies, so that they can be
seen from far away; the brightness of the Moon in a total eclipse; the black umbra of a total eclipse of the Sun,
drawn twice its real size (in reality only about 100 - 270 km wide); the dark side of the celestial bodies, lit a
little; the Moon's trail, drawn as an eighth of a loop of a compressed spiral around the Earth's trail, from the Moon
to the Earth's trail 100 Earth-Moon distances behind it (its real path, one loop about 5.8 AU long and only 0.0026 AU
wide, would be just a line beside it); the Moon drawn as large as the Earth in the Moon locked view, and the Earth as
small as the Moon in the Earth locked view; the bodies drawn as spheres; the stellar aberration and the parallax
shown magnified (with their buttons), and the Copernican theory supporters' parallax (shown only for comparison); in
the little Universe, the lengths of the velocity vectors and the sizes of the stars. The celestial bodies move on
independent orbits (they do not attract each other).

## The ideas behind the simulation

The simulation is built on a few principles, defined by Ovidiu Bidian in 2026 and written down in the requirements:

- **Real paths through absolute space.**\
  &nbsp;&nbsp;&nbsp;Every motion is computed in one fixed space, the simulation's absolute space (not to be confused with the
  real absolute space, the CMB frame). When the simulation is stopped, the simulation's space is the same as the
  absolute one: the camera moves (or stays still) in this frame of reference. But while the simulation runs, the
  simulation's space moves through the real absolute space with the velocity of the Sun through it. This keeps the
  simulation usable (otherwise the user would have to chase the simulated bodies all the time, which is impossible).\
  &nbsp;&nbsp;&nbsp;In the simulation's absolute space the camera can travel, stay at rest ("absolute space" mode), or follow a
  celestial body ("celestial body" mode).\
  &nbsp;&nbsp;&nbsp;The paths (yellow trails) of the planets and of the Moon are drawn by adding their velocities on their orbits
  (their movement relative to the Sun) to the velocity of the Sun through absolute space. The yellow trails of the Sun
  and of the planets are their paths through absolute space. Stop the simulation and these paths can be inspected:
  they show where each celestial body was in the past.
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
  In the leveled pan the rotation axis stays vertical on the screen, with the north pole at the top while the camera
  is north of the equator and the south pole at the top while it is south of it (the picture turns by 180 degrees
  only when the camera clearly passes to the other side: a band of ±10 degrees). The "Ecl. N up" / "Ecl. S up"
  button (the "U" key) chooses the side of Home: 50 degrees north of the equator, north up, or 50 degrees south of it,
  south up. On the Earth, closer than 30 Earth radii, the information panel shows the right ascension and
  declination (J2000) of the view direction instead of its pan and tilt, as a telescope on the Earth gives them: point
  the view at a star and read its catalogue coordinates. A button next to "RA / Dec" switches to "adj. J2000": the
  coordinates adjusted to today's date (the precession of the Earth's axis since 2000). With the body put far from the
  center, the circle's angle follows the look (as far as the picture can stay upright), so the body keeps its place
  near a pole too.\
  In the polar pan the rotation axis swings between the poles: the pole near the camera is at the top while the camera
  goes round it, and the moves are the same at both poles.

## The stars' own motion

&nbsp;&nbsp;&nbsp;On the Earth, in the pole view's leveled pan, closer than 30 Earth radii, the information panel has four more rows.\
&nbsp;&nbsp;&nbsp;"Stellar ab." shows the stellar aberration: every star is seen shifted towards the direction in which the Earth moves
on its orbit (at most 20.5"); its button magnifies it (x62.5 to x250), and in a year each star draws a short line near
the ecliptic, an ellipse between, a circle at the ecliptic poles.\
&nbsp;&nbsp;&nbsp;"Parallax" shows, for 17 near stars, their absolute parallax, a yearly
ellipse around their place (magnified x4000 to x20000), and "Proper m. / yr" their own motion across the sky, seen in
their yellow trails; the other stars stay at their places, the reference against which the near ones move. A last row
gives, for the star nearest the cross, its catalogue parallax and the parallax the supporters of the Copernican theory
would measure (the Sun and the stars fixed): it is not real, only a comparison, as explained in Help → About.

## Walk in the sky

&nbsp;&nbsp;&nbsp;In absolute space mode the camera is not tied to any celestial body: it stays at rest relative to the Sun, so it
travels with the Sun through absolute space at 369.82 km/s ("Cam speed" in the information panel), and moves
in other directions only when the user moves it. Here it looks around and moves among the trails of the planets, with the real
constellations behind them: Leo and Crater, the direction in which the Sun moves through absolute space (the CMB
frame); Cygnus, the direction of the Sun's motion around the center of the galaxy (a part of its motion through
absolute space); Hercules (lambda Herculis) and Lyra (Vega), near the solar apex found by Herschel in 1783 (the
Sun's motion relative to the nearby stars); Columba, the antapex; Sagittarius, towards the center of the galaxy;
Ursa Major and Ursa Minor, Centaurus and Crux, Carina, Octans.
The Sun comes from Pisces, near Pegasus, so all the trails run opposite Leo and Crater, the direction the Sun goes to.

https://github.com/user-attachments/assets/19783658-fc2d-42d6-8254-af1aef09c45a

## Sun rotation around planets

&nbsp;&nbsp;&nbsp;Seen from a planet, the Sun seems to turn around it: once a year around the Earth (yes, the Sun rotates around the Earth),
once in about 29.5 years around Saturn (yes, the Sun rotates also around Saturn, everything depending on the chosen reference system).
This is the motion people saw for thousands of years, and it is only relative (to the chosen reference system): in absolute space
the planet does not stand still at the center, it follows the Sun along its path through absolute space.

&nbsp;&nbsp;&nbsp;In these two videos the camera travels with the planet (the reference celestial body): around the Earth in its
tilted meridian view, around Saturn in its pole view.\
&nbsp;&nbsp;&nbsp;Around the Earth, the camera looks towards Crater, between Leo and Virgo, the direction in which the Sun moves through
absolute space: the Sun turns around the Earth, while all the trails point to the same place in Crater, where the Sun
goes.\
&nbsp;&nbsp;&nbsp;Around Saturn, the camera looks towards Canis Major and Columba: the Sun, with the inner planets around it, makes a
full turn around Saturn, while their trails, twisted around the Sun's path, stretch back along it, towards the
direction from which the Sun comes.

https://github.com/user-attachments/assets/9f28254e-a979-4981-94b1-470e8981a526

https://github.com/user-attachments/assets/fce8dac8-4a5e-4c90-8160-306a4fbcbc6d

## Example: the planets seen from Saturn

&nbsp;&nbsp;&nbsp;The camera travels with Saturn through absolute space (Saturn is the reference celestial body: in front, with its wide
yellow trail). Far away, near the ecliptic, between Gemini and Taurus, the Sun moves along its path, and the inner
planets follow it: their yellow trails twist around the Sun's path, the spirals they draw in absolute space. The zoom
screen (the "T" key) shows
the Sun and the planets near it, with their names in its corner.

https://github.com/user-attachments/assets/16b5ebf1-a650-484b-a7b2-f2d4c4004283

## Example: the retrograde motion of planets

&nbsp;&nbsp;&nbsp;Seen from the Earth, a planet usually moves in one direction against the stars, but from time to time it stops,
moves backwards and then turns again: a loop on the sky. An outer planet (Mars, Jupiter, Saturn, ...) does it while the
Earth overtakes it on its inner orbit; Mercury and Venus while they overtake the Earth. The simulation shows it
without any special code: it follows only from the real orbits and speeds of the planets: the retrograde motion is an apparent motion,
from the differences of their speeds and positions. In the video the camera travels with
the Earth (the reference celestial body, in its tilted meridian view), looking towards Gemini, Taurus and Orion, where several
planets make their loops; the zoom screen follows Saturn and Mars.

https://github.com/user-attachments/assets/f78d9761-1280-4703-bc28-aa1b04c2a08e

## Eclipses of the Sun and of the Moon

&nbsp;&nbsp;&nbsp;The eclipses are not drawn on purpose: they follow from the real orbits of the Earth and of the Moon and from the
real sizes of the Sun, the Earth and the Moon. For every point of a surface the simulation computes how much of the
disk of the Sun is covered by the other body, so the shadows have a dark center (umbra) and a soft edge (penumbra).\
In the first video (the Earth as the reference celestial body, its eclipse view, which comes by itself, see below)
the shadow of the Moon crosses the Earth: an eclipse of the Sun, total only in the small spot of the umbra; then the
camera turns to the Sun, and the zoom screen shows the Moon passing in front of it.\
In the second video (the Moon as the reference celestial body, its lunar eclipse view) the Moon enters the shadow of
the Earth and turns copper red: it is lit only by the sunlight that the atmosphere of the Earth bends into its shadow,
mostly red; then the camera turns to the Sun, and the zoom screen shows the Earth passing in front of it, as seen
from the Moon.

https://github.com/user-attachments/assets/e1605348-8801-4676-9251-07eb32b3744b

https://github.com/user-attachments/assets/b59556f4-34de-483e-aba8-5e2b42c5cbfd

&nbsp;&nbsp;&nbsp;**The eclipse views.** In the Sun locked view of the Earth, with the camera within 50 000 km of it, an
eclipse of the Sun is shown by itself when it comes: from 1 hour (of the simulation's time) before the Moon's
penumbra touches the Earth, the simulation slows to 30 min/s, the Earth turns at its real speed adjusted to it, and
a text at the top announces the eclipse; at any speed the simulation never steps over it, and afterwards the speed
chosen comes back.\
&nbsp;&nbsp;&nbsp;The lunar eclipse view does the same in the Sun locked view of the Moon (within 32 000 km), for
the eclipses whose red umbra reaches the Moon. A view starts only when at least 40% of the shadow will be on the
side the camera sees: walk the camera towards the Sun's side with E or C. In a total eclipse of the Sun the umbra on
the Earth is black; so that it can be seen, it is drawn twice its real size (in reality it is only about 100 - 270 km
wide).

## How to use it

&nbsp;&nbsp;&nbsp;Open the [live demo](https://ovidiu-bidian.github.io/solar-system-simulation/solar-system-simulation.html) (Edge, Chrome or Firefox),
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
- the "Ecl. N up" button, at the right end of the information panel's first line (or the "U" key), chooses which
  pole of the ecliptic is up on the screen: its north ("Ecl. N up", at the start) or its south ("Ecl. S up");
- the little Universe: on the Earth, in the pole view, closer than 30 Earth radii, the "LU" button opens a view of its
  own, in light years: the Sun and the near stars with parallax at their real places in space, with their velocity
  vectors (their proper motion and their absolute velocity, through absolute space); the time stops while it is
  open; Esc or its "x" button goes back;
- the Home key, and every choice of a celestial body or a view in the menu, bring the camera to the view's Home
  position in one smooth move of 2 to 4 seconds, or on the way to another body (see above);
- Help → Controls lists the keys and the mouse controls of the current camera mode.

## Requirements

The simulation was built from written requirements, kept in this repository and updated with every version:
- `Requirements/requirements_EN.req.txt`, English; as a page:
  [requirements_EN.html](https://ovidiu-bidian.github.io/solar-system-simulation/Requirements/requirements_EN.html)
- `Requirements/specificatii_simulare_RO.req.txt`, Romanian, mirrored line by line; as a page:
  [specificatii_simulare_RO.html](https://ovidiu-bidian.github.io/solar-system-simulation/Requirements/specificatii_simulare_RO.html)

&nbsp;&nbsp;&nbsp;Open the pages from these links: GitHub shows an .html file in the repository only as text, and saving its page there
saves GitHub's page, not the file (to download the file itself: "Download raw file" on that page). The pages' links to
the architecture and to the tests are not part of this repository.\
&nbsp;&nbsp;&nbsp;The versions are the git tags: `v_X` for the simulation and `specs_v_X` for the requirements at the same level. Each
tag carries the list of its changes.

## Background

&nbsp;&nbsp;&nbsp;This simulation is for scientific and educational purposes. It is also a support software for the book
"Marea greșeală a „marelui” Einstein" by Ovidiu Bidian (Artpress, ISBN 978-973-108-587-6).\
&nbsp;&nbsp;&nbsp;To cite it: Ovidiu Bidian, *Solar system simulation*, Zenodo, 2026, https://doi.org/10.5281/zenodo.23988621
(this DOI always leads to the latest version; each version has its own DOI on Zenodo).

&nbsp;&nbsp;&nbsp;The software was written by Claude Code (Anthropic) under the direct and close requirements and supervision of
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
