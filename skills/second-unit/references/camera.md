# Keys for each kind of scene

Opened at step 5. Find the view of the scene, copy its keys, and put in the scene's own aim, width and times.

## The views

| View | `pageAngle` | `yaw`, to either side | `pitch` | `fstop` |
|---|---|---|---|---|
| Flat on the ground | 0 | 30 to 40 | 28 to 40 | 2 |
| From the side | none | 16 to 32 | 4 to 10 | 2 |
| Straight on | none | 0 | 0 | 8 |

- Each view keeps its `fstop` in every scene of the video, so that its blur looks like one lens. The one exception is a scene in which the focus moves and the camera stands still: see The change of focus.
- `yaw` below 0 looks from the left, above 0 from the right. Look from the side on which the thing lies, so that it is the near and larger part.
- From the side, take a `yaw` of 24 or more for a thing that is taller than wide, such as a side panel or a menu. A wide thing at that angle is too small at its far end.
- `focus` names the thing the scene is about. What is far from it goes soft, and that is what shows where to look.
- `pageAngle` belongs to the scene and not to a key, so no move leads from a flat view to another kind. 90 is upright, 0 flat on the ground.
- Never lean the page back halfway. At a `pageAngle` of 45 to 60 and a `pitch` of 30 to 40 the two angles cancel each other, and the page is seen nearly straight on.

## What holds for all of them

- The page is 1440 × 900 page px. `at` and `focus` are the name of an element as read_shot gives it, or `[x, y]` in page px. Take the name wherever there is one: a site can load with other content the next time and shift by 30 px.
- `width` is how many page px the picture is wide. The examples are for a 16:9 video. For another shape, put in the widths of step 4 and read the last part of this file.
- Standing still is two keys with the same values.
- When the video comes back to a view, also after a scene in between, the focus is on the thing on which it was left. Anywhere else, it seems to have jumped.
- A move of the camera takes 0.8 s. It takes 1.2 s when the width more than doubles or halves, or when an angle changes by 8° or more. A change of focus takes 0.8 s. The key at which either starts has `"ease": "smootherstep"`, so that it starts and stops gently.
- The last key has the scene's last second as its `t`. Film each scene with `seconds` set to its planned length, so that keys and scene end together.
- `keys` is replaced as a whole. Give every key of the scene. In a video with several scenes, `scenes` has one entry for each, and `{}` for one that stays.
- When the aim would put more than half of the picture beside the page, move it inward until half is left. From the side and straight on, a quarter is the limit.

## The ground and the light, once for the video

```json
{ "about": "Dark ground, light falls off",
  "change": { "field": { "center": "#0a0a0a", "edge": "#030303" }, "look": { "falloff": 0.55 } } }
```

`falloff` darkens the page with the distance from the scene's `light`. A scene without a `light` of its own gets a bright spot that follows the focus, and a pale page goes grey around it. So every scene names one:

- Flat on the ground: `"light": { "at": [x, y], "size": 640 }`. `at` is the centre of the thing in the scene's first picture, so that the light stays when the focus moves. `size` is three quarters of the scene's largest width.
- From the side, straight on and a title page: `"light": { "at": [720, 450], "size": 3000 }`, which lights all of the page evenly.

## Flat on the ground

For the first scene, and for cards, pictures, a chart or a grid with colour. The page lies on the ground, and the camera looks across it from one corner. The examples change scene 1 of a video with three scenes.

```json
{ "about": "Cards flat on the ground",
  "change": { "scenes": [ { "pageAngle": 0, "light": { "at": [640, 420], "size": 640 }, "keys": [
    { "t": 0,   "at": "Lesson cards", "width": 860, "yaw": -36, "pitch": 32, "focus": "First lesson", "fstop": 2, "ease": "linear" },
    { "t": 3.5, "at": "Lesson cards", "width": 860, "yaw": -36, "pitch": 32, "focus": "First lesson", "fstop": 2, "ease": "linear" }
  ] }, {}, {} ] } }
```

Look at the still, and change it until all three are so:

1. **An edge or a corner of the page is in the picture, with ground beyond it,** and the ground takes up a tenth to a half of the picture. Without an edge the page is a pattern, and with more ground it is a small thing far away. Move the aim towards the nearest corner, or look from the other side.
2. **Something with colour lies between the camera and the thing,** where it is soft: a picture, a coloured card, a chart. A page of grey text on white has nothing to go soft, so film it from the side.
3. **The thing is sharp.** Where its words have to be read, the width is at most 30 times their px size, 600 for a heading of 20 px. Where we are, they need not be read.

What the ranges are for:

- A `yaw` under 30 loses the diagonal. Over 40, lines of text run so steeply that they are hard to read. When the focus goes along a line that is read meanwhile, take about 22, with an `fstop` of 1.5: more of the line is sharp at a time, and the change can still be seen.
- A `pitch` under 28 squeezes the letters flat. Over 40 the view gets flatter.
- At `fstop` 1.4 the blur takes over the picture. 2 keeps the depth and leaves more to read. Only the change of focus goes down to 1.5.
- These values suit pale pages with coloured parts. On a dark page, see on the still whether the edge can be told from the ground. If it can't, make the ground lighter until it can.
- In a 9:16 picture the page is a narrow band under a black half. Film a 9:16 video from the side, also its first scene.

## Going closer, flat on the ground

One move: aim, width and focus change between the same two keys. The angles stay.

```json
{ "about": "Closer to the second lesson",
  "change": { "scenes": [ { "pageAngle": 0, "light": { "at": [640, 420], "size": 640 }, "keys": [
    { "t": 0,   "at": "Lesson cards",  "width": 860, "yaw": -36, "pitch": 32, "focus": "First lesson",  "fstop": 2, "ease": "linear" },
    { "t": 1.0, "at": "Lesson cards",  "width": 860, "yaw": -36, "pitch": 32, "focus": "First lesson",  "fstop": 2, "ease": "smootherstep" },
    { "t": 1.8, "at": "Second lesson", "width": 520, "yaw": -36, "pitch": 32, "focus": "Second lesson", "fstop": 2, "ease": "linear" },
    { "t": 4,   "at": "Second lesson", "width": 520, "yaw": -36, "pitch": 32, "focus": "Second lesson", "fstop": 2, "ease": "linear" }
  ] }, {}, {} ] } }
```

## A scene that flows on

The new scene begins on the picture on which the scene before ended. Here scene 2 goes on from the example above.

- Its `steps` bring the page to the state in which that scene ends: the same steps, then what happened in its `during`.
- It has the same `pageAngle` and the same `light`.
- When a click has opened another screen, take `[x, y]` for `at` and `focus` in its first key, because the names of the last screen are gone. The same goes for a name on the same page that vanishes, such as an entry of a menu that has closed.
- Before a click that opens another screen, choose the last key for both screens: at its aim, width and focus the next one has to show its heading, whole and sharp. Try it with see_picture on both.
- When the cursor is in the picture at the join, the new scene has a `hover` at 0 in its `during`, or the cursor vanishes there. Then put it on the spot where it stood, with the first of the scene's `cursorKeys`.
- Its first key has every value of that scene's last key, and the scene before ends with two equal keys.
- Then look at the last picture of one and the first of the other with see_picture. A difference of a few px is seen as a jump.

```json
{ "about": "Goes on where scene 1 ended",
  "change": { "scenes": [ {}, { "pageAngle": 0, "light": { "at": [640, 420], "size": 640 }, "keys": [
    { "t": 0, "at": "Second lesson", "width": 520, "yaw": -36, "pitch": 32, "focus": "Second lesson", "fstop": 2, "ease": "linear" },
    { "t": 3, "at": "Second lesson", "width": 520, "yaw": -36, "pitch": 32, "focus": "Second lesson", "fstop": 2, "ease": "linear" }
  ] }, {} ] } }
```

The other examples change scene 2 of a video with three scenes.

## From the side, standing still

For a click and its result in the same place. The click is at 1.0 s.

```json
{ "about": "From the left, on Send",
  "change": { "scenes": [ {}, { "light": { "at": [720, 450], "size": 3000 }, "keys": [
    { "t": 0,   "at": "Send to team", "width": 560, "yaw": -20, "pitch": 7, "focus": "Send to team", "fstop": 2, "ease": "linear" },
    { "t": 3.5, "at": "Send to team", "width": 560, "yaw": -20, "pitch": 7, "focus": "Send to team", "fstop": 2, "ease": "linear" }
  ] }, {} ] } }
```

When a menu opens in the scene, film_scene lists what appears under `there_at_the_end`. Aim at the middle between the control and the open menu, and choose the width so that both boxes fit with a quarter of room.

## The change of focus

For a next thing that is already in the picture, at a width of 900 or less, in any view that isn't straight on. Take an `fstop` of 1.5 and a `yaw` of about 22 to either side. At 2.2 the change is hard to notice when the video plays, even if it is clear on two stills, and at a `yaw` of 36 only a few words are sharp at a time. The two middle keys differ only in `focus`. The focus arrives at 2.0 s, and the click on the second thing comes at 2.3 s or later.

```json
{ "about": "Focus goes to Publish",
  "change": { "scenes": [ {}, { "light": { "at": [720, 450], "size": 3000 }, "keys": [
    { "t": 0,   "at": "Post editor", "width": 800, "yaw": 22, "pitch": 7, "focus": "Title field", "fstop": 1.5, "ease": "linear" },
    { "t": 1.2, "at": "Post editor", "width": 800, "yaw": 22, "pitch": 7, "focus": "Title field", "fstop": 1.5, "ease": "smootherstep" },
    { "t": 2.0, "at": "Post editor", "width": 800, "yaw": 22, "pitch": 7, "focus": "Publish",     "fstop": 1.5, "ease": "linear" },
    { "t": 4,   "at": "Post editor", "width": 800, "yaw": 22, "pitch": 7, "focus": "Publish",     "fstop": 1.5, "ease": "linear" }
  ] }, {} ] } }
```

## A click whose result is elsewhere on the page

```
Does the result stay on the page once it is there?
├── Yes → stand close on the control, click, wait 0.6 s, move back to the whole page, stand until it is read
└── No, it plays and is over (rows that fill one by one, a chart that draws itself)
        → stand at the width that shows control and result together, and don't move
```

The first case, with the click at 1.0 s. On the way back the focus goes to the result. The page stays upright, because the scene began from the side, and a scene that ends like this has a `yaw` of 16 to 18.

```json
{ "about": "Click, then the whole page",
  "change": { "scenes": [ {}, { "light": { "at": [720, 450], "size": 3000 }, "keys": [
    { "t": 0,   "at": "Fill the week", "width": 520,  "yaw": 16, "pitch": 6, "focus": "Fill the week", "fstop": 2, "ease": "linear" },
    { "t": 1.6, "at": "Fill the week", "width": 520,  "yaw": 16, "pitch": 6, "focus": "Fill the week", "fstop": 2, "ease": "smootherstep" },
    { "t": 2.8, "at": [720, 450],      "width": 1600, "yaw": 16, "pitch": 6, "focus": "Week grid",     "fstop": 2, "ease": "linear" },
    { "t": 5,   "at": [720, 450],      "width": 1600, "yaw": 16, "pitch": 6, "focus": "Week grid",     "fstop": 2, "ease": "linear" }
  ] }, {} ] } }
```

## The whole page, as a last look

The flat view at a width of 1500, with a wider light. The page lies on the ground with black on three sides. It is a scene of its own after a hard cut, or the end of a move back in a flat scene.

```json
{ "about": "The whole page on the ground",
  "change": { "scenes": [ {}, { "pageAngle": 0, "light": { "at": [720, 450], "size": 1100 }, "keys": [
    { "t": 0, "at": [720, 450], "width": 1500, "yaw": -36, "pitch": 32, "focus": [720, 450], "fstop": 2, "ease": "linear" },
    { "t": 3, "at": [720, 450], "width": 1500, "yaw": -36, "pitch": 32, "focus": [720, 450], "fstop": 2, "ease": "linear" }
  ] }, {} ] } }
```

## Straight on

Only for more than 8 words in a row that have to be read, for rows or columns that are compared, for a control over a picture that the page itself shows at an angle, and for a title page. The whole page is equally sharp here, so `focus` and `fstop` do nothing.

```json
{ "about": "Straight on the price table",
  "change": { "scenes": [ {}, { "light": { "at": [720, 450], "size": 3000 }, "keys": [
    { "t": 0, "at": "Plans", "width": 800, "yaw": 0, "pitch": 0, "focus": "Plans", "fstop": 8, "ease": "linear" },
    { "t": 4, "at": "Plans", "width": 800, "yaw": 0, "pitch": 0, "focus": "Plans", "fstop": 8, "ease": "linear" }
  ] }, {} ] } }
```

## A title page

A title page is a scene filmed from `html`. Its page is 1440 × 900 like every other.

- Width 1420, straight on, standing still. The page's own ground then fills the picture, and its edge stays outside.
- The words are 5.5 % to 7.8 % of the width tall: about 80 to 110 px at 1420.
- The ground is the near black of the video and the words are nearly white, in the font of the product's own CSS. The mark keeps its own colour. When it is dark, take the version the product shows on a dark ground, or set it in white.
- Each word fades in over 0.3 s, 0.12 s after the one before, and nothing moves. Use this for every line of the video. Letters appear one by one only where somebody types in the product.
- It lasts 2.5 s with up to four words and 3.5 s with five or six. Its first picture shows no word yet, so look at it at its last second.

```html
<!doctype html>
<html><head><meta charset="utf-8"><style>
  html, body { margin: 0; width: 1440px; height: 900px; }
  body { display: grid; place-items: center; background: #0a0a0a; color: #f2f2f0;
         font: 600 96px/1.1 system-ui, sans-serif; }
  span { opacity: 0; animation: appear 0.3s ease-out forwards; }
  span:nth-child(1) { animation-delay: 0.2s; }
  span:nth-child(2) { animation-delay: 0.32s; }
  span:nth-child(3) { animation-delay: 0.44s; }
  @keyframes appear { to { opacity: 1; } }
</style></head>
<body><p><span>Fill</span> <span>the</span> <span>week</span></p></body></html>
```

```json
{ "about": "Title stands still",
  "change": { "scenes": [ {}, { "light": { "at": [720, 450], "size": 3000 }, "keys": [
    { "t": 0,   "at": [720, 450], "width": 1420, "yaw": 0, "pitch": 0, "focus": [720, 450], "fstop": 8, "ease": "linear" },
    { "t": 2.5, "at": [720, 450], "width": 1420, "yaw": 0, "pitch": 0, "focus": [720, 450], "fstop": 8, "ease": "linear" }
  ] }, {} ] } }
```

The last page of a video that plays once is the same page with the mark in place of the words and without the animation, so that the picture is whole from its first moment. Take the mark from the product's own page: its SVG, or its image by the address the page uses. Never redraw it. The address of a launch video stands under the mark, in small letters.

## The end of a video that repeats

Film the last scene so that it ends on the page as scene 1 shows it at its start. Give it scene 1's `pageAngle` and `light`, and its last two keys the values of scene 1's first key, 1.5 s apart. The jump back to the start is then not seen.

## A video without clicks

```json
{ "about": "No cursor", "change": { "cursor": { "hidden": true } } }
```

## Tall and square pictures

Set the shape before the first scene, `{ "about": "Square picture", "change": { "shape": "1:1" } }`. The height of the picture in page px is the width times the number below. The page is 900 tall, so a picture wider than the third column shows ground above and below the page.

| Shape | Height = width × | The page fills the height up to a width of | Where we are, flat on the ground | The whole page |
|---|---|---|---|---|
| 16:9 | 0.5625 | 1600 | 860 | 1500 flat on the ground, 1600 from the side |
| 1:1 | 1 | 900 | 640 | 1000 from the side |
| 4:5 | 1.25 | 720 | 700 | 1000 from the side |
| 9:16 | 1.78 | 506 | one part from the side, 480 to 506 | none |

- A flat view in a square or 4:5 picture has more ground above and below. At 880 in a square it takes nearly half, which is the limit.
- From the side, the whole page is never wider than 1000 in a square or 4:5 picture: at 1600 about half of the picture would be empty ground. At 1000 the picture shows 1000 of the page's 1440 px, so move the aim sideways until its edge runs through a gap and not through a word.
- A 9:16 video has two distances, both between 480 and 506. Say where we are with the part that carries the product's name or the heading of the page.
- A title page stands at the width in the third column, 1420 for 16:9, so that its ground fills the picture. Its words are 5.5 % to 7.8 % of that width tall and fit inside it: at 506 they are 28 to 39 px tall in a column in the middle of the page.
- After a change of shape, choose every width again and look at every scene with see_picture.
