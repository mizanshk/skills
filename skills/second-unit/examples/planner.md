# One whole video: Brindle

Brindle is an invented product: a page with 270 recipes, each a card with a coloured picture. It runs on `localhost:3000`, from code you can read. The person asks: "Make a short video of Brindle that I can post."

## The page

look_at_page shows a search field, a row of filters and the cards, three in a row. The cards begin at y 790, so every shot is scrolled by 520. Something can be changed, so it is an app. There after the scroll:

- "Diet" is a button of 87 × 44 at x 203, y 147. A click opens a menu under it in 0.3 s. Both together are 150 × 328.
- A click on "Vegan" in it closes the menu, and in 0.3 s "270 recipes" becomes "60 recipes" and all cards are green.
- Each card is 329 × 328. The first one's title stands at x 219, y 402.

## Three stories

- **A.** You pick "Vegan" in the Diet menu, and the whole wall of recipes changes. No word to read, large and in colour, within 5 s, but other products do it too: 3 points.
- **B.** You type "soup", and the list gets shorter. Large and within 5 s, but without reading you can't tell why: 2 points.
- **C.** You open a recipe, and its text stands there. Only within 5 s: 1 point.

A wins.

## The shots

| # | What happens | The thing | View | `width` | Seconds |
|---|---|---|---|---|---|
| 1 | All recipes | the title of the first card | lying | 600 to 760 | 2.4 |
| 2 | "Diet", then "Vegan", and the first card turns green | the button with its menu | side | 730 to 690 | 3.5 |
| 3 | Only vegan recipes, then the whole page | the title of a green card | rising | 760 to 1660 | 5.5 |
| 4 | The logo | the logo | the logo | 960 to 920 | 2.2 |

- **Shot 1.** The title is small, so `at` and the light move towards it, and both `width` are smaller than in the camera file.
- **Shot 2.** A menu in which one row is picked is a small thing, so the view is from the side. 2.1 times 328 is 690. The thing is taller than 300 px, so the `pitch` is 6. The first click is at 1 s and the menu is open at 1.3 s, so the second is at 2.1 s. Its answer is complete at 2.4 s, and the cut comes about 1 s later. The first card and the number of recipes lie in this picture, so the answer stays in it, and no straight shot follows.
- **Shot 3.** Shot 1 had a negative `yaw`, so this one begins with 28. The logo follows, so it rests for 1 s.
- **Shot 4.** The code has the logo, no shot shows the name large, and it is the person's own product.

## The calls

The stills. `…` is the `css` from the storyboard step, which here also hides a badge:

```json
{ "replace": 1, "name": "All recipes", "seconds": 2.4, "css": "…", "steps": [ { "do": "scroll", "by": 520 } ] }
{ "name": "Pick a diet", "seconds": 3.5, "css": "…", "steps": [ { "do": "scroll", "by": 520 }, { "do": "click", "target": "role=button[name=\"Diet\"]" } ] }
{ "name": "Only vegan", "seconds": 5.5, "css": "…", "steps": [ { "do": "scroll", "by": 520 }, { "do": "click", "target": "role=button[name=\"Diet\"]" }, { "do": "click", "target": "role=option[name=\"Vegan\"]" }, { "do": "wait", "seconds": 1 } ] }
{ "name": "Logo", "seconds": 2.2, "html": "…" }
```

The ground and the camera of all shots, in one call:

```json
{ "about": "Camera for all shots", "change": {
  "field": { "center": "#dededb", "edge": "#cfcfcc" }, "look": { "falloff": 0.15 }, "clicks": { "sound": "soft", "volume": 0.25 },
  "scenes": [
    { "pageAngle": 0, "duration": 2.4, "light": { "at": [380, 420], "size": 640 }, "keys": [
      { "t": 0,   "at": [330, 420], "width": 600, "yaw": -42.7, "pitch": 27.8, "focus": "Oat pancakes with plums", "fstop": 2.5, "ease": [0.4, 0.25, 0.5, 1] },
      { "t": 2.4, "at": [470, 430], "width": 760, "yaw": -36,   "pitch": 32,   "focus": "Oat pancakes with plums", "fstop": 2,   "ease": "linear" } ] },
    { "pageAngle": 90, "duration": 3.5, "light": { "at": [720, 450], "size": 3000 }, "keys": [
      { "t": 0,   "at": [365, 310], "width": 730, "yaw": -24, "pitch": 6, "focus": [273, 300], "fstop": 2, "ease": "linear" },
      { "t": 3.5, "at": [365, 310], "width": 690, "yaw": -24, "pitch": 6, "focus": [273, 300], "fstop": 2, "ease": "linear" } ] },
    { "pageAngle": 0, "duration": 5.5, "light": { "at": [720, 450], "size": 3000 }, "keys": [
      { "t": 0,   "at": [640, 430], "width": 760,  "yaw": 28, "pitch": 26, "focus": [650, 430], "fstop": 2, "ease": "smootherstep" },
      { "t": 4.5, "at": [720, 450], "width": 1660, "yaw": 0,  "pitch": 90, "focus": [720, 450], "fstop": 8, "ease": "linear" },
      { "t": 5.5, "at": [720, 450], "width": 1660, "yaw": 0,  "pitch": 90, "focus": [720, 450], "fstop": 8, "ease": "linear" } ] },
    { "pageAngle": 90, "duration": 2.2, "light": { "at": [720, 450], "size": 3000 }, "keys": [
      { "t": 0,   "at": [720, 450], "width": 960, "yaw": 24, "pitch": 0, "focus": [120, 450], "fstop": 1.2, "ease": "smootherstep" },
      { "t": 0.8, "at": [720, 450], "width": 940, "yaw": 10, "pitch": 0, "focus": [700, 450], "fstop": 1.6, "ease": "linear" },
      { "t": 2.2, "at": [720, 450], "width": 920, "yaw": 8,  "pitch": 0, "focus": [700, 450], "fstop": 1.6, "ease": "linear" } ] } ] } }
```

In the first pictures shot 1 was blurred, because its `focus` lay between two cards. On the title of a card it could be read.

The person saw four stills, and in the chat: "You pick 'Vegan', and only vegan recipes are left. Three shots and the logo, 14 seconds, 16:9." They said yes. Then only shot 2 was filmed with motion, and change_shot gave it its camera once more:

```json
{ "replace": 2, "name": "Pick a diet", "seconds": 3.5, "css": "…", "steps": [ { "do": "scroll", "by": 520 } ],
  "during": [ { "do": "click", "target": "role=button[name=\"Diet\"]", "at": 1 }, { "do": "click", "target": "role=option[name=\"Vegan\"]", "at": 2.1 } ] }
```

## The check

In review-video a stranger said from the pictures alone: "Somebody filters recipes, and only the vegan ones stay." It found that the cursor stood on the title of the first card after the second click. One `cursorKeys` put it on the picture of the card. The second round found nothing.
