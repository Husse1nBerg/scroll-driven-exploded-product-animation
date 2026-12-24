# Scroll-Driven Exploded Product Animation with Google Flow and GSAP

Make a product turn, open and come apart into its components as someone scrolls down the page. You need two AI-generated images, one short AI video and a single HTML file.

### ▶ [See the live animation](https://husse1nberg.github.io/scroll-driven-exploded-product-animation/)

Works on desktop and on phones, in portrait and landscape. It loads about 10 MB of images, so give it a few seconds before you scroll.

[![Preview of the folding phone turning, opening and coming apart](media/preview.gif)](https://husse1nberg.github.io/scroll-driven-exploded-product-animation/)

This guide uses that folding phone as the worked example. Swap in your own product at step 1.

## Contents

- [How it works](#how-it-works)
- [What you need](#what-you-need)
- [Step 1: Generate the start and end images](#step-1-generate-the-start-and-end-images)
- [Step 2: Animate between them](#step-2-animate-between-them)
- [Step 3: Turn the video into frames](#step-3-turn-the-video-into-frames)
- [Step 4: Build the scroll page](#step-4-build-the-scroll-page)
- [Step 5: Make it fit phones](#step-5-make-it-fit-phones)
- [Step 6: Test it](#step-6-test-it)
- [Step 7: Put it online](#step-7-put-it-online)
- [Troubleshooting](#troubleshooting)
- [Variation: an interior walkthrough](#variation-an-interior-walkthrough)

## How it works

1. An image model makes two pictures: the product **assembled** and the product **exploded**.
2. A video model fills in the motion between them.
3. The video is split into still images, 192 in this example.
4. The page loads all the stills and draws one at a time on a `<canvas>`. Your scroll position decides which one.

**Why not scrub the video itself?** Moving a `<video>` to an exact time makes the browser decode from an earlier keyframe, which often stutters. Drawing a loaded image avoids that, and it plays backwards just as smoothly.

## What you need

| Tool | Used for |
|---|---|
| [Google Flow](https://labs.google/fx/tools/flow) | Generating the two images and the video. Needs a Google account; plans, credits and availability vary by country. |
| [ffmpeg](https://ffmpeg.org/download.html) | Splitting the video into images. [ezgif](https://ezgif.com/video-to-jpg) works in the browser if you can't install it. |
| A text editor or an AI coding tool | Editing the page |
| [GSAP and ScrollTrigger](https://gsap.com/) | Linking the animation to the scroll. Loaded from a CDN, so there is nothing to install. |

## Step 1: Generate the start and end images

Open Google Flow, start a new project and set it to generate **images** in **landscape 16:9**.

### Start frame: the assembled product

Replace `[YOUR PRODUCT]` and generate:

```text
High-end studio product photograph of [YOUR PRODUCT], fully assembled and intact, floating dead center against a seamless matte light-grey studio background. Straight-on view, perfectly level camera, soft even studio lighting, one subtle soft shadow directly beneath the product, photorealistic, ultra sharp, high detail. Keep the product small enough in frame that there is generous empty space on every side. No text, no watermark, no hands, no props, no brand logos. Landscape 16:9.
```

![Start frame: a closed black folding phone on a grey background](media/start-frame.jpg)

### End frame: the exploded product

Use **exactly the same product description** as before:

```text
High-end studio product photograph of the same [YOUR PRODUCT] as a clean exploded view: the outer casing separated and every major internal component pulled apart and floating in an organized, evenly spaced arrangement along one axis, like a technical teardown render. Same straight-on view, same perfectly level camera, same soft even studio lighting, same seamless matte light-grey studio background, one subtle soft shadow beneath. The core body of the product stays in the exact center at the same size, with the parts spreading outward around it. Photorealistic, ultra sharp, high detail. No text, no watermark, no hands, no props, no brand logos. Landscape 16:9.
```

![End frame: the phone separated into its internal parts](media/end-frame.jpg)

*These two pictures are the first and last frames of the finished clip.*

### Filling in `[YOUR PRODUCT]`

Be specific about material, colour and shape, so both images show the same object. For a product like this one, you could write:

```text
a matte black book-style folding smartphone with a rounded pill-shaped camera housing in the top left corner
```

### Why the prompts are worded this way

| Wording | What it does |
|---|---|
| "dead center", "perfectly level camera" | Keeps the camera still, so only the product moves |
| "generous empty space on every side" | Leaves room for the parts to spread out |
| "seamless matte light-grey background" | Gives a plain backdrop that is easy to extend on tall screens |
| "same… same… same…" in the end frame | Stops lighting and angle from drifting between the images |
| "core body stays in the exact center at the same size" | Stops the product jumping or changing scale |

### Check before you continue

- [ ] The background colour and shadow match
- [ ] The product is the same colour and size in both
- [ ] Nothing important touches the edge
- [ ] There is no unwanted text or logo. Models can add logos even when told not to, so look closely.

Regenerate until the pair matches. A mismatch here shows up as flicker or warping in the video. If your image tool accepts a reference image, give it the start frame when you make the end frame.

## Step 2: Animate between them

1. In the same project, switch the prompt box from images to **Video**, then choose **Frames**.
2. Add the assembled image as the **start frame**.
3. Add the exploded image as the **end frame**.
4. Pick a model that accepts **both** a start and an end frame. Not all of them do, and the list changes, so check [Flow's supported features](https://support.google.com/flow/answer/16352836).
5. Choose landscape and the longest length offered. This example has 192 frames, which is 8 seconds at 24 frames per second.
6. Describe the motion and generate. The simplest version is:

```text
Animate everything in between frame 1 and frame 2.
```

For more control, spell it out:

```text
Locked-off camera, no zoom and no cuts. The product slowly rotates and opens, then smoothly separates into its individual components, which drift outward and settle into the final exploded arrangement. One continuous, slow, even motion. Lighting and background stay constant.
```

7. Generate a few versions and keep the best. Watch for parts that melt, appear from nowhere or change shape.
8. Download the clip at the highest resolution offered. Name it `clip.mp4`.

Button names in Flow change from time to time. Google's current steps are in [Create videos in Google Flow](https://support.google.com/flow/answer/16353334).

> **Tip:** The visitor controls the speed, so slow and even motion works best. Fast bursts feel jumpy when scrubbed.

## Step 3: Turn the video into frames

### Option A: ffmpeg (recommended)

Put `clip.mp4` in your project folder, open a terminal there and run:

```bash
mkdir frames
ffmpeg -i clip.mp4 -fps_mode passthrough -q:v 2 frames/frame-%03d.jpg
```

- `-fps_mode passthrough` saves each original frame once. On older ffmpeg versions, use `-vsync 0` instead.
- `-q:v 2` is high JPEG quality. The scale runs from 2 (best) to 31 (worst).
- `%03d` numbers the files `001`, `002`, `003` and so on.

You should now have `frames/frame-001.jpg` onwards. **Count them**, because you need the number in step 4.

### Option B: ezgif (no installation)

1. Open [ezgif.com/video-to-jpg](https://ezgif.com/video-to-jpg) and upload the clip.
2. Set the frame rate to match your clip. A higher number only adds duplicates.
3. Convert, download the zip and unpack it into a `frames` folder.
4. Rename the files to `frame-001.jpg`, `frame-002.jpg` and so on.

ezgif compresses heavily: in this project, ffmpeg kept roughly three times the detail.

### Keep the download small

Visitors download every frame. To save half of them and shrink each one, run this **instead of** the command above:

```bash
ffmpeg -i clip.mp4 -vf "fps=12,scale=960:-2" -q:v 4 frames/frame-%03d.jpg
```

| Change | Effect |
|---|---|
| `fps=12` | Half the frames of a 24 fps clip. Scroll smoothing hides most of the difference. |
| `scale=960:-2` | Smaller images. Fine for a small panel, softer at full screen. |
| `-q:v 4` | Smaller files with a slight quality loss |

## Step 4: Build the scroll page

### Quick way: reuse this page

1. Download this repository with **Code → Download ZIP**.
2. Replace the images in `frames/` with yours, using the same naming.
3. In `index.html`, set the frame count:

```js
const COUNT = 192; // your number of frames
```

4. Change the title and text in the `<header>` and `<footer>`.
5. Reset the framing values, as described in [step 5](#step-5-make-it-fit-phones).

### With an AI coding tool

Give it your `frames` folder and this prompt:

```text
Build a scroll-linked image sequence on a canvas from the images in /frames, so the animation plays frame by frame as I scroll and reverses when I scroll back.

- Use GSAP and ScrollTrigger with scrub: 1
- Keep the canvas sticky and full screen inside a 500vh section
- Preload every frame before enabling the scrub, and show the first frame as a poster until then
- Keep the product fully visible in portrait and landscape
- Keep the same frame when the phone is rotated
- Under prefers-reduced-motion, show one still image and don't load the rest

Show me when it's done.
```

### The parts that matter

**A tall section with a sticky screen.** The section is five screens tall, and the canvas stays put while you scroll through it. A taller section makes the animation slower.

```css
.stage  { height: 500vh; position: relative; }
.sticky { position: sticky; top: 0; height: 100vh; overflow: hidden; }
```

**Load everything first.** Otherwise a fast scroll shows frames that aren't there yet.

```js
Promise.all(Array.from({ length: COUNT }, (_, i) => loadFrame(i))).then(start);
```

**Connect the scroll to a frame number.** GSAP animates a plain number from the first frame to the last, and each change repaints the canvas.

```js
const proxy = { f: 0 };
gsap.to(proxy, {
  f: COUNT - 1,
  ease: 'none',
  onUpdate: () => paint(proxy.f),
  scrollTrigger: {
    trigger: '#stage',
    start: 'top top',
    end: 'bottom bottom',
    scrub: 1
  }
});
```

- `ease: 'none'` keeps the motion in step with the scroll.
- `scrub: 1` takes one second to catch up, which feels smooth. `scrub: true` follows your finger exactly.

**Respect reduced motion.** Visitors who turn off animations get a single still image, and the page skips loading the sequence.

## Step 5: Make it fit phones

A widescreen frame that fills a tall phone screen loses most of its width. Shrinking the whole frame to fit makes the product tiny. This page does something in between: it stays close at first, then **zooms out as the product gets wider**.

![Four moments in portrait: closed, opening, open and exploded, all fully visible](media/portrait.jpg)

Two lists in `index.html` control it. Each pair is `[frame number, pixels that must stay visible]`, measured around the centre of the source image:

```js
const NEED_W = [[0,330], [53,330], [61,450], /* … */ [191,1280]];
const NEED_H = [[0,500], [130,560], [150,720], [191,720]];
```

**These values fit this phone only.** To set your own:

1. Start safe by showing the full frame throughout. For 1280 × 720 images, that is:

   ```js
   const NEED_W = [[0,1280], [COUNT - 1, 1280]];
   const NEED_H = [[0,720],  [COUNT - 1, 720]];
   ```

2. Open a frame where the product is narrow. Measure from the centre of the image to the product's furthest edge, double it, and add about 10%.
3. Do the same for a few more frames, especially just before and after the product changes width.
4. Enter them in order. The page blends smoothly between them.

The empty space above and below is filled by stretching the backdrop's edge colours. That is why a **plain background** matters. The fill samples the right side of the frame at the top and the bottom-right corner, so keep those areas free of parts, or adjust the `extend()` function.

The page also remembers your place when the phone is rotated, because turning it changes the page height.

## Step 6: Test it

Open `index.html` in a browser, or run a small local server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

- [ ] It plays forwards and backwards without blank frames
- [ ] Nothing is cut off in portrait or landscape
- [ ] Rotating the phone keeps the same frame
- [ ] It loads in a reasonable time on mobile data
- [ ] With reduced motion on, it shows a still image

Test on a real phone too. Browser tools imitate the screen size, not the phone's memory or speed.

## Step 7: Put it online

With GitHub Pages:

1. Create a **public** repository and upload `index.html` and the `frames` folder.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`. Save.
4. After a minute or two, your page is at `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.

Any static web host works as well.

**Share the link, not the HTML file.** If you text someone the file, their phone usually shows a preview that doesn't run scripts, so nothing moves.

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| Only the first frame shows | The images are still loading, reduced motion is on, or a file name is wrong. Look for 404 errors in the browser console. |
| It ends too early or freezes near the end | `COUNT` doesn't match the number of files |
| It moves in small steps | Duplicate frames. Extract again with `-fps_mode passthrough`. |
| Blocky or blurry images | Too much compression. Use ffmpeg with `-q:v 2`, or upscale the clip first. |
| The product warps mid-way | The two images don't match closely enough. Redo step 1. |
| The product is cropped on phones | Increase the `NEED_W` values around that frame |
| Streaks above or below the product | A part or shadow touches the edge of the image. Adjust `extend()`. |
| The page crashes on older phones | Too many large images in memory. Use fewer or smaller frames. |
| The animation starts or stops in the wrong place | The layout moved after loading. Call `ScrollTrigger.refresh()` once it settles. |

## Variation: an interior walkthrough

The same method works for a room tour. Skip the two images, generate one continuous shot from this prompt, then continue from step 3:

```text
Cinematic real estate walkthrough, smooth steady gimbal-style camera gliding forward through a [modern/minimalist/luxury] apartment interior. Warm natural light streaming through large windows, soft golden hour glow. Camera moves slowly from the entryway into the open-plan living room, past a stylish sofa and coffee table, gliding toward the kitchen with clean countertops, then drifting down a hallway into a cozy bedroom with crisp white linens, finishing in a spa-like bathroom with soft ambient lighting. Smooth continuous motion, no cuts, shallow depth of field, subtle lens flare, high-end architectural photography style, 4K, realistic textures, airy and inviting atmosphere, slight handheld float for organic feel.
```

A clip this short may not reach every room. Shorten the route, or generate several clips and join them.

## What's in this repository

```text
index.html    the page: styles, layout and script
frames/       the 192 images
media/        pictures used in this guide
```

## Credits and disclaimer

The phone is an **AI-generated concept**, not a real product or a real teardown. This project is not affiliated with, sponsored by or endorsed by Apple. Apple and iPhone are trademarks of Apple Inc.

Animation by [GSAP](https://gsap.com/), used under its [standard license](https://gsap.com/standard-license).
