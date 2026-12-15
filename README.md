# nour. — portfolio

An Egyptian desert at golden hour. Someone in sunglasses is hiding behind a rock.
Tap him and he walks out, says hello, and points you to Nour.

Built with React 19, TypeScript, Vite and Motion. The scene and the camel are hand-built SVG.
There are no image files and no WebGL.

## Run it

```bash
npm install
npm run dev            # http://localhost:5173
npm run build          # static site in dist/ (relative paths, deploy anywhere)
npm run build:single   # one self-contained dist-single/index.html
```

## Edit your details

Everything personal is in **`src/config/profile.ts`**:

| What | Where |
| --- | --- |
| Name, role, intro, the نور note | `profile` |
| Email (empty = hidden; LinkedIn becomes the contact) | `profile.contact.email` |
| LinkedIn / Instagram / X | `profile.socials`. **Instagram and X are placeholders: add your handles.** |
| Profile photo | Put a file in `public/` (e.g. `public/nour.jpg`) and set `profile.photo: './nour.jpg'`. It shows in an arched frame beside the intro. |
| Selected work | `projects` (title, optional Arabic title, summary, role, optional link) |
| Project screenshots | `projects[i].images`: `[main, detail]`, e.g. `{ src: './work/yamlbits-1.jpg', alt: '…' }` with files in `public/work/`. Until then each project shows a drawn cover in its own colours (`art`). |
| Experience / education | `experience`, `education`. Add `period` strings when you want dates shown. |
| Capabilities | `capabilities`: each inner array is one line on the page. Keep to about 4–8 lines of roughly 34 characters. |
| What the camel says | `camelLines` |

## How it's put together

```
src/
  config/profile.ts        editable content
  scene/
    layout.ts              responsive compositions (portrait phone, portrait tablet,
                           landscape phone, square, wide), all in px from the viewport
    Landscape.tsx          sky, sun, clouds, pyramids, sculpted dunes, sand wisps
    Rocks.tsx              two-tier sandstone rock + small boulders
    DesertScene.tsx        assembles layers; SceneDirector drives parallax and
                           the crane-up transition (progress 0 = desert, 1 = profile)
  camel/
    CamelHead.tsx          head art (reused by the profile companion)
    CamelArt.tsx           body, neck, tail and a 2-segment rig per leg
    rig.ts                 animation controller: springs, blink/glance/ear scheduling,
                           wave, pacing walk cycle (same-side legs together, like a
                           real camel), talking jaw, sunglasses slide, head shake
  home/
    HomeUI.tsx             state machine: hiding → emerging → talking → ready → leaving
    SpeechBubble.tsx
  profile/
    ProfilePage.tsx        editorial profile, wired to the scroll choreography
    ScrollFX.tsx           Reveal (from a side), MaskReveal, ClipWipe, BlurIn, SplitChars,
                           ScrubWords (reading highlight), ScrubLine, Drift
    Capabilities.tsx       the eight-line "What I work with" section
    WorkSection.tsx        pinned section that scrolls sideways; plates meet in the centre
    Plates.tsx             project images, or drawn covers until you add screenshots
    ProfileSun.tsx         the sun that follows scroll into the top-right corner
    CamelCompanion.tsx     small camel peeking from the bottom edge (CSS-only animation)
  ui/                      top bar, wordmark, social icons, Meet Nour button
  lib/                     springs, easing, tween, hooks (route, reduced motion, size)
```

The camel's controller writes SVG `transform` attributes straight to named groups on every frame,
so animation never re-renders React. The loop stops while the profile is on screen.

Routes are `#nour` for the profile and no hash for the desert, so the site works on GitHub Pages
with no server config. Browser Back/Forward work.

## The profile's scroll choreography

- **The sun** takes over from the desert's sun at the same spot, then slides into the top-right corner and shrinks as you scroll. It's eased out, so it always clears the text. Going back to the desert, the desert's sun starts from wherever this one is.
- **Hero:** the name splits apart, with "Nour" drifting left and "Abdelmoaty" right. The role slides in from the left and the intro from the right. The second paragraph lights up word by word as you read.
- **Selected work:** the section pins and the page travels sideways, smoothed by a light spring and snapped to whole pixels. Each project's two images glide in from opposite sides and fade up as they meet. Motion is purely horizontal: no tilt, no vertical drift, no clipping. The title arrives from the left and the text from the right. A progress line tracks the way through. Progress is measured from the section itself, not the window height, so a phone's toolbar sliding away can't jolt it.
- **Experience:** divider lines draw themselves, organisations come in from the left and descriptions from the right.
- **Education:** each row blurs into focus.
- **What I work with:** eight lines sized so the longest fits the screen. Alternate lines drift in opposite directions and lean with scroll speed, with faint outlined echoes either side. On phones a line slightly wider than the screen slides left in reading order, so every word is shown.
- **Contact:** "Say hello." rises letter by letter. The links lean toward the pointer on desktop. The footer sun sets as you reach the bottom.

## Accessibility and motion

- A skip link, a "Meet Nour" button in the top bar on every screen, and keyboard support for the camel (Tab, Enter).
- The profile heading takes focus after the transition. The bubble text is announced politely.
- `prefers-reduced-motion`: no idle animation, waving, walking, parallax or scroll effects. The camel appears standing, transitions are cuts, the sun starts in the corner, and Selected work is a plain list.
- Short landscape phones also get the plain list, since a pinned sideways section needs height.
- Keyboard focus inside the sideways section scrolls the focused project into view.
- Touch targets are 44px or larger. Nothing depends on hover. The layout respects safe areas and dynamic viewport height.

## Testing

`qa/qa.py` is a Playwright suite (306 checks). It runs at 390×844, 393×852, 430×932, 768×1024, 1024×768,
844×390, 1440×900 and 1920×1080. It covers:

- tap and click on the camel, the wave, the walk-out, bubble sequencing, the CTA position
- Meet Nour, profile sections and links, the companion, returning home, browser Back
- deep links, the top-bar bypass, keyboard-only use, reduced motion, rotating mid-interaction
- the sun never overlapping text at any scroll position, the sideways pin, the page never widening
- no vertical wobble in the sideways section, steady whole-pixel motion, and no jolt when a phone toolbar shows or hides
- every word in "What I work with" becoming readable while scrolling
- horizontal overflow, console errors and failed requests

```bash
pip install playwright && playwright install chromium
npm run build:single && (cd dist-single && python3 -m http.server 5174) &
python3 qa/qa.py http://127.0.0.1:5174/
```

It was run headless in Chromium (desktop and mobile emulation). It has not been run on a physical
iPhone, or in Safari, Firefox or Edge. Give those a manual pass before launch.

## Deploy to GitHub Pages

Push to `main`. `.github/workflows/deploy.yml` builds and publishes `dist/`
(enable Pages → "GitHub Actions" in the repo settings). For a custom domain, add `public/CNAME`.
