<div align="center">

<a href="https://temurbek2310.github.io/romanese/"><img src="docs/images/hero.webp" alt="The Course of Empire: the same city at noon, in the storm and in ruins. Three paintings. One city. Its whole life in a single scroll." width="100%"></a>

<br><br>

**A museum you walk through. A painting you fall into. An empire that rises, burns and goes quiet, at the speed of your own hand.**

<a href="https://temurbek2310.github.io/romanese/"><img src="docs/images/enter.webp" alt="Enter the hall: open the live site" width="260"></a>

<sub>Best on a large screen, with sound. Scroll slowly.</sub>

<br>

[The idea](#the-idea) &nbsp;·&nbsp; [The journey](#the-journey) &nbsp;·&nbsp; [The details](#the-details) &nbsp;·&nbsp; [Run it](#run-it) &nbsp;·&nbsp; [Make it yours](#make-it-yours) &nbsp;·&nbsp; [How it works](#how-it-works)

</div>

<br>

## The idea

In the 1830s the American painter **Thomas Cole** painted one imaginary city five times, from wilderness to ruin. He called the series *The Course of Empire*.

This website takes the last three canvases and joins them into **one continuous film that you play by scrolling**. You begin in a quiet museum. The camera glides up to the frame, and it doesn't stop: it goes *into* the painting. The harbour starts to move. Then the sky changes.

You don't need to know anything about art to enjoy it, or about code.

<img src="docs/images/preview.webp" alt="Animated preview: crossing the hall, diving into the painting, noon, storm, moonrise, and back out into the ruined hall" width="100%">

<br>

## The journey

<img src="docs/images/1-hall.webp" alt="I. The hall, 0 to 9 seconds. A museum at night. One painting, four lamps, and a rope you are about to fly over." width="100%">

<img src="docs/images/2-noon.webp" alt="II. Noon, 9 to 22 seconds. A city that has everything, and believes it always will." width="100%">

<img src="docs/images/3-storm.webp" alt="III. Storm, 22 to 33 seconds. Same harbour. Same bridge. The enemy is inside the walls." width="100%">

<img src="docs/images/4-moonrise.webp" alt="IV. Moonrise, 33 to 43 seconds. One column stands where the city did. A bird has nested on top." width="100%">

<img src="docs/images/5-ruins.webp" alt="V. The ruins, 43 to 61 seconds. You step back out, and the museum has fallen too." width="100%">

Keep scrolling and the hall rebuilds itself around you, until you are standing exactly where you began. **The page is a circle.**

<br>

### The whole film, in one picture

All 837 frames you scroll through, each squeezed to a single sliver of colour and laid side by side. You can watch the light leave the city.

<img src="docs/images/barcode.webp" alt="A strip of colour made from 837 film frames: pale gold at noon, dark green and ember in the storm, blue mist, then dusk" width="100%">

<br>

## The details

<table>
<tr>
<td width="50%" valign="top"><img src="docs/images/hall.webp" alt="The opening screen in the museum hall"><br><b>A real 3D room</b><br>Mirrored marble, fog on the floor, dust in the lamplight. Point at the painting and the cursor says <i>“Please do not touch!”</i></td>
<td width="50%" valign="top"><img src="docs/images/conqueror.webp" alt="The conqueror riding an elephant, with chapter thumbnails below"><br><b>A film under your finger</b><br>24 frames for every second. Scroll back and time runs backwards.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/images/guardian.webp" alt="The headless guardian above the burning city"><br><b>Sound that knows where you are</b><br>Noon, storm and night cross-fade as you travel. One click turns it off.</td>
<td width="50%" valign="top"><img src="docs/images/column.webp" alt="The last column under the moon, with the painting card at top right"><br><b>The originals, always close</b><br>Open any canvas in full, with its date, size, collection and story.</td>
</tr>
</table>

<img src="docs/images/devices.webp" alt="The site on a desktop, a tablet and a phone, each with its own layout" width="100%">

**It adapts to you.** Phones and tablets have their own layouts, and phones load a lighter film. Seven quality levels fit the hall to your machine while the page loads. “Reduce motion” is respected, and a browser without WebGL 2 gets a clear note instead of a blank page.

<br>

## Run it

You need [Node.js](https://nodejs.org) 20.19+ or 22.12+.

```bash
git clone https://github.com/temurbek2310/romanese.git
```

```bash
cd romanese
```

```bash
npm install
```

```bash
npm run dev
```

Open **http://localhost:5173**, wait for the counter to reach 100, and press **Enter**.

| Command | What it does |
|:--|:--|
| `npm run dev` | Starts the site on your computer |
| `npm run build` | Checks the code and creates the finished site in `dist/` |
| `npm run preview` | Shows the finished site locally |
| `npm run lint` | Checks code quality |

<details>
<summary><b>Put it online</b></summary>

<br>

**Putting it online with GitHub Pages:** in **Settings → Pages**, set the source to **GitHub Actions**. Every push to `main` then builds and publishes the site by itself (`.github/workflows/pages.yml`).

**Anywhere else:** run the build and upload `dist/` (about 90 MB) to any static host. It also works from a sub-folder. It must be served over HTTP(S); opening `index.html` by double-clicking won't work.

</details>

<br>

## Make it yours

The whole look rests on two typefaces and two colours. Everything else comes from the paintings.

<img src="docs/images/type.webp" alt="Type and colour: Cormorant Unicase for titles, Geist for everything else, paper #fbf8ee and ink #0f0b08" width="100%">

| To change… | Edit |
|:--|:--|
| Titles, stories, and when each one appears | `public/js/content3d.js` |
| Colours, type and spacing | `public/css/style.css` |
| Phone, tablet and large-screen layouts | `public/css/hero3d-responsive.css` |
| Page title and sharing preview | `index.html` |
| Paintings, film, sound and fonts | `public/assets/` |

Texts are timed in seconds of film, so `at('ch2', 5.9)` means “5.9 seconds into the storm”.

<br>

## How it works

<img src="docs/images/how-it-works.webp" alt="Your scroll moves one clock, a timeline of 60.68 seconds, which drives the camera, the film, the words and the sound" width="100%">

**React 19** and **TypeScript** draw the page once and step aside. From then on a plain JavaScript engine built on **three.js** turns your scroll position into a moment in time, and every part of the page reads from that one clock. The hall and the film share a single WebGL canvas, which is why you never see a cut between them. **Vite 8** builds it all.

<details>
<summary><b>Project structure</b></summary>

```
index.html                      page meta, fonts, stylesheets
src/main.tsx                    mounts the page, then starts the engine
src/App.tsx                     the page markup
public/js/hero3d.js             the engine: camera, film, interface, sound
public/js/hall.js               the 3D museum hall
public/js/content3d.js          every text and its timing
public/js/vendor/               three.js r186
public/css/                     desktop and responsive styles
public/assets/                  film, paintings, textures, sound, fonts
docs/images/                    pictures for this README
```

</details>

<details>
<summary><b>For developers: useful switches</b></summary>

| Try | Effect |
|:--|:--|
| `/?q=0` … `/?q=6` | Fixes the quality level (0 is the best) |
| `/?hall=photo` | Shows an earlier hall made from a flat photograph |
| `__hero3d.quality` in the console | Current quality level and render sizes |
| `__hero3d.pose(4.3, 20)` in the console | Freezes the page at 4.3 s of the timeline |
| `__hero3d.pose(null)` in the console | Lets go again |

The engine finds page elements by `id`, class and `data-*` attributes, so keep those when editing `src/App.tsx`. During the build, Vite says the two stylesheets "don't exist at build time". That is expected: they are served as they are.

</details>

<br>

## Credits

- **Paintings:** Thomas Cole, *The Consummation of Empire*, *Destruction* and *Desolation*, 1835–36. Public domain. The originals are at The New York Historical, New York.
- **3D:** [three.js](https://threejs.org), MIT licence. Bust: “Marble Bust 01” by [Poly Haven](https://polyhaven.com), CC0.
- **Fonts:** Cormorant Unicase and Geist, SIL Open Font License. Licence texts are in `public/assets/fonts/`.

The film, and the scenes from it on this page, are an interpretation of the paintings, not reproductions of them.

## Licence

The code is available under the [MIT License](LICENSE).

The licence does not cover the film, sound and pictures in `public/assets` and `docs/images`. Cole's original paintings are in the public domain, and three.js, the Poly Haven bust and the fonts keep their own licences.

<br>

<a href="https://temurbek2310.github.io/romanese/"><img src="docs/images/ending.webp" alt="Every empire believes it is the exception." width="100%"></a>
