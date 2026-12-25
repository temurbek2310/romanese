<div align="center">

<img src="docs/images/banner.webp" alt="The Course of Empire. Three paintings. One city. Its whole life in a single scroll." width="100%">

<br><br>

**A museum hall you walk through, a painting you fall into, and an empire that rises and burns as you scroll.**

![React 19](https://img.shields.io/badge/React_19-0f0b08?style=for-the-badge&logo=react&logoColor=fbf8ee)
![TypeScript](https://img.shields.io/badge/TypeScript-0f0b08?style=for-the-badge&logo=typescript&logoColor=fbf8ee)
![Vite 8](https://img.shields.io/badge/Vite_8-0f0b08?style=for-the-badge&logo=vite&logoColor=fbf8ee)
![three.js r186](https://img.shields.io/badge/three.js_r186-0f0b08?style=for-the-badge&logo=threedotjs&logoColor=fbf8ee)
![WebGL 2](https://img.shields.io/badge/WebGL_2-0f0b08?style=for-the-badge&logo=webgl&logoColor=fbf8ee)

[**The idea**](#the-idea) &nbsp;·&nbsp; [**The journey**](#the-journey) &nbsp;·&nbsp; [**Run it**](#run-it) &nbsp;·&nbsp; [**Make it yours**](#make-it-yours) &nbsp;·&nbsp; [**How it works**](#how-it-works)

<br>

<img src="docs/images/preview.webp" alt="Animated preview: the camera crosses a museum hall, dives into the painting, passes through noon, storm and moonrise, and returns to the hall in ruins" width="100%">

</div>

<br>

## The idea

Between 1833 and 1836 the American painter **Thomas Cole** painted one imaginary city five times, from wilderness to ruin. He called the series *The Course of Empire*.

This website takes the last three canvases and joins them into **one continuous film that you control with your scroll wheel**. You begin in a quiet museum. You scroll, the camera glides up to the frame, and it doesn't stop: it goes *into* the painting. The harbour starts to move. Then the sky changes.

You don't need to know anything about art or code to enjoy it. Open it, turn the sound on, and scroll slowly.

<br>

## The journey

<img src="docs/images/timeline.webp" alt="Timeline of the experience: the hall, Consummation, Destruction, Desolation, the ruins, and the hall rebuilt" width="100%">

<br>

### I. The hall

A real 3D room: marble floor, columns, busts in their niches, dust in the lamplight. Rest your mouse on the painting and the cursor politely becomes *"Please do not touch!"*

<img src="docs/images/hall.webp" alt="The museum hall with The Consummation of Empire in a gilded frame behind a rope" width="100%">

### II. Noon: *The Consummation of Empire*

<table>
<tr>
<td width="50%"><img src="docs/images/noon.webp" alt="Ships in the marble harbour at noon"></td>
<td width="50%"><img src="docs/images/conqueror.webp" alt="The conqueror in red, riding an elephant"></td>
</tr>
<tr>
<td>A city that has everything, and believes it always will.</td>
<td>The conqueror crosses the bridge. Nobody is looking at the sky.</td>
</tr>
</table>

### III. Storm: *Destruction*

<table>
<tr>
<td width="50%"><img src="docs/images/storm.webp" alt="The same harbour under a storm, burning"></td>
<td width="50%"><img src="docs/images/guardian.webp" alt="The headless statue of a warrior above the burning city"></td>
</tr>
<tr>
<td>Same harbour. Same bridge. An enemy fleet is inside the walls.</td>
<td>The headless guardian still strides forward, defending nothing.</td>
</tr>
</table>

### IV. Moonrise: *Desolation*

<table>
<tr>
<td width="50%"><img src="docs/images/column.webp" alt="One last column standing under the moon"></td>
<td width="50%"><img src="docs/images/ruin.webp" alt="The museum hall in ruins, with the words Every empire believes it is the exception"></td>
</tr>
<tr>
<td>One column stands where the city did. A bird has nested on top.</td>
<td>You step back out, and the museum has fallen too.</td>
</tr>
</table>

Keep scrolling and the hall rebuilds itself around you. The end is the beginning: **the page is a perfect circle.**

<br>

## What's inside

| | |
|:--|:--|
| **A true 3D museum** | Modelled in three.js with a mirrored floor, volumetric fog, soft shadows and drifting dust. |
| **A film under your finger** | Three chapters at 24 frames per second, played forwards or backwards by scrolling. |
| **A dive with no cut** | The film's first frames are aligned to the painting itself, so you never see the switch. |
| **Sound that follows the story** | Noon, storm and night cross-fade as you travel. One click turns it off. |
| **The original paintings** | Open any canvas in full, with its date, size, collection and history. |
| **Fits your machine** | Seven quality levels, chosen automatically while the page loads. |
| **Considerate** | Honours "reduce motion", and shows a clear note where WebGL 2 is missing. |

<img src="docs/images/devices.webp" alt="The site on a desktop, a tablet and a phone, each with its own layout" width="100%">

<br>

## Run it

You need [Node.js](https://nodejs.org) 20.19+ or 22.12+. Then, in a terminal:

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

> [!TIP]
> Best on a large screen with sound on. About 50 MB of film loads first on a computer or tablet; phones get a lighter version.

| Command | What it does |
|:--|:--|
| `npm run dev` | Starts the site on your computer |
| `npm run build` | Checks the code and creates the finished site in `dist/` |
| `npm run preview` | Shows the finished site locally |
| `npm run lint` | Checks code quality |

**Putting it online with GitHub Pages:** in **Settings → Pages**, set the source to **GitHub Actions**. Every push to `main` then builds and publishes the site by itself (`.github/workflows/pages.yml`).

**Anywhere else:** run the build and upload `dist/` (about 90 MB) to any static host. It also works from a sub-folder. It must be served over HTTP(S); opening `index.html` by double-clicking won't work.

<br>

## Make it yours

| To change… | Edit |
|:--|:--|
| Titles, stories, and when each one appears | `public/js/content3d.js` |
| Colours, type and spacing | `public/css/style.css` |
| Phone, tablet and large-screen layouts | `public/css/hero3d-responsive.css` |
| Page title and sharing preview | `index.html` |
| Paintings, film, sound and fonts | `public/assets/` |

Texts are timed in seconds of film, so `at('ch2', 5.9)` means "5.9 seconds into the storm".

**The palette**

| Ink | Paper |
|:--:|:--:|
| ![#0f0b08](https://img.shields.io/badge/%230f0b08-0f0b08?style=for-the-badge) | ![#fbf8ee](https://img.shields.io/badge/%23fbf8ee-fbf8ee?style=for-the-badge) |

Titles are set in **Cormorant Unicase**, everything else in **Geist**.

<br>

## How it works

```mermaid
flowchart LR
    A([Your scroll]) --> B[Timeline<br/>60.68 s]
    B --> C[Camera<br/>through the 3D hall]
    B --> D[Film<br/>24 fps frames]
    B --> E[Texts, card, rail]
    B --> F[Sound<br/>three loops]
    C --> G[[One WebGL canvas]]
    D --> G
```

React draws the page once and steps aside. A plain JavaScript engine then turns your scroll position into a moment on a 60-second timeline, and every part of the page reads from that same clock.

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
- **3D:** [three.js](https://threejs.org), MIT licence. Bust: "Marble Bust 01" by [Poly Haven](https://polyhaven.com), CC0.
- **Fonts:** Cormorant Unicase and Geist, SIL Open Font License. Licence texts are in `public/assets/fonts/`.

The film is an interpretation of the paintings, not a reproduction of them.

<br>

<div align="center">

*Every empire believes it is the exception.*

</div>
