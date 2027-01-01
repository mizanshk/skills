# The camera

The page is always 1440 px wide and 900 px high. `width` says how many of those px the picture shows, so a small number is close. `at` is the middle of the picture and `focus` is what is sharp. Both take `[x, y]`, or a name that read_shot lists under `elements`. No other name works.

"The thing" of a shot is what the person acts on or what changes, with what opens from it. Its box is what is seen of it, not the larger area that takes the click, and comes from read_shot of that shot.

## Which view

In an app or a website, take the first line that fits:

1. The first shot is **Lying**.
2. The last shot is **Rising**.
3. One small thing is acted on, such as a button, a field, or a menu in which one row is picked: **Side**. One thing is sharp and the rest soft, which points at it.
4. Everything else, such as a list, a table, a chart, more than 8 words, or several places that change at once: **Straight**, because a list needs everything sharp.

In a show:

1. A button or another small thing: **Lying close**.
2. The moment people would play again, and the last shot: **Filled**.
3. Everything else, such as its first view or a place with a heading in it: **Leaning**.

Two angled shots in a row differ in their angle: one lies and the other stands, or the second has the other sign of `yaw`.

## How close

The `width` a shot ends on comes from the box of its thing, rounded to tens. When something opens during the shot, the box holds both from the start.

- **Side:** twice the box's width, or 2.1 times its height, whichever is more, from 480 to 1000. A button with its open menu, 150 × 328 together, gets 690.
- **Straight:** 1.25 times the box's width, or 2 times its height, whichever is more, from 480 to 1360. Of a list longer than the window, only the part in the window counts.

The other views have their own `width`.

## The drift

Every shot in which the camera has no other move drifts closer: it begins at 1.06 times its `width` and ends on its `width`, with `"ease": "linear"` and every other value the same. More than 8 % disturbs the reading, and in and out again looks like a mistake.

## The ground and the light

The ground follows the page, and every shot of a video has the same one. Set it once. A dark page and a show get the `center` `#0a0a0a` and the `edge` `#030303`, a light page `#dededb` and `#cfcfcc`. The `falloff` is 0.55 for a dark page, and 0.15 for a light page and for every show.

Each shot has its own spotlight. Lying has a small one, so that the page comes out of the dark. In every other view a small one turns the page grey, so its `size` is 3000.

## Lying, for the first shot

The page lies on the ground, and the camera swings up and back for 2.4 s.

```json
{ "pageAngle": 0, "duration": 2.4, "light": { "at": [480, 520], "size": 640 }, "keys": [
  { "t": 0,   "at": [372, 510], "width": 672, "yaw": -42.7, "pitch": 27.8, "focus": "Topic", "fstop": 2.5, "ease": [0.4, 0.25, 0.5, 1] },
  { "t": 2.4, "at": [620, 510], "width": 860, "yaw": -36,   "pitch": 32,   "focus": "Topic", "fstop": 2,   "ease": "linear" } ] }
```

`focus` is a heading, the title of a card or the word on a button. When its middle lies right of x 720, mirror these values: both `yaw` get a plus, and every x becomes 1440 minus x.

Both the picture at 0 s and the one at 2.4 s show an edge of the page with ground beyond it, a corner if the text lies near one, and the whole text, readable. If not, move both `at` and the light towards the text by the same amount, or change both `width` by 100: less for small letters, more for a long heading.

## Side, for one small thing

The page stands upright. `yaw` is 24 when the middle of the thing lies right of x 720. `pitch` is 6 when the thing is taller than 300 px. `fstop` is 1.6 from a `width` of 900, because far away everything looks sharp.

```json
{ "pageAngle": 90, "duration": 3, "light": { "at": [720, 450], "size": 3000 }, "keys": [
  { "t": 0, "at": "Topic", "width": 510, "yaw": -24, "pitch": 8, "focus": "Topic", "fstop": 2, "ease": "linear" },
  { "t": 3, "at": "Topic", "width": 480, "yaw": -24, "pitch": 8, "focus": "Topic", "fstop": 2, "ease": "linear" } ] }
```

**Two actions in one shot,** such as a menu and the row picked in it: less than 300 px apart, the camera stays on the middle of both and drifts. Otherwise it goes from the first to the second in 1.3 s with `smootherstep`, while the page rests, with the focus, and nothing drifts.

## Straight, for what is read as a whole

The block of Side with `"yaw": 0, "pitch": 0, "fstop": 8`.

## Rising, for the last shot

The page lies on the ground with the result on it. The camera begins close on words of the result, or on a clear edge in it when it has none, rises for 4.5 s while it goes back, and ends when the whole page stands straight in the picture, with its edges showing. It rests for 1.5 s, or for 1 s when the logo follows. For a list of cards, and elsewhere with another first `at` and `focus`:

```json
{ "pageAngle": 0, "duration": 6, "light": { "at": [720, 450], "size": 3000 }, "keys": [
  { "t": 0,   "at": [640, 430], "width": 760,  "yaw": 28, "pitch": 26, "focus": [650, 430], "fstop": 2, "ease": "smootherstep" },
  { "t": 4.5, "at": [720, 450], "width": 1660, "yaw": 0,  "pitch": 90, "focus": [720, 450], "fstop": 8, "ease": "linear" },
  { "t": 6,   "at": [720, 450], "width": 1660, "yaw": 0,  "pitch": 90, "focus": [720, 450], "fstop": 8, "ease": "linear" } ] }
```

Its first `yaw` has the other sign than the first shot's, so that the two never look alike.

## Leaning, for a place in a show

The page stands upright and still fills the picture. What counts is sharp and the rest soft, which gives the scene depth.

It is the block of Side with `at` `[720, 440]`, `width` 1110, `yaw` -22 and `fstop` 1.2. `focus` and the light's `at` are what people should look at. When that lies right of x 720, `yaw` is 22. A place with words in it gets `width` 950 and `fstop` 1.4. When ground shows at a side, take a smaller `width`.

## Lying close, for a small thing in a show

The page lies on the ground, and the camera is low and near.

It is the block of Side with `pageAngle` 0, `yaw` 32 and `pitch` 22, and with `focus` and the light's `at` on the thing. The `width` is three times the thing's, at least 480. `at` is its middle, 24 px further up. `yaw` is -32 when the shot before was seen from the same side.

## Filled, for the big moments of a show

The page fills the picture, because here the whole scene counts: the block of Straight, aimed at `[720, 450]`, with a `width` from 1440 to 1360. The last shot drifts the other way, to end on the whole page, and rests as Rising does.

At `width` 1440 a 16:9 picture cuts 45 px off the top and the bottom, so move `at` when something there counts. With words at the page's left or right edge, the `width` stays 1440.

## The logo, after the last shot

A hard cut, then 2.2 s in which the lens brings the logo into focus. Its three keys are the last scene of the call in [../examples/planner.md](../examples/planner.md), for a logo about 440 px wide.

## Square and tall

For another shape than 16:9, call read_shot after the stills and then change_shot with `{ "about": "Square picture", "change": { "shape": "1:1" } }`, before you place the camera. Such a picture is too tall for the whole page. The widest one without ground above and below has the `width` 900 at 1:1, 720 at 4:5 and 510 at 9:16.

- **Rising** ends there, on the result. **Filled, Leaning and the logo** begin there, and the logo is at most half as wide.
- **Lying** ends at 640 at 1:1 and at 700 at 4:5. At 9:16 the first shot is from the side.
- **In "How close"** the height of a box counts times 1.2 at 1:1, times 1 at 4:5 and times 0.6 at 9:16.

## The test: is it a good picture?

Look at each picture alone and large. All of this holds, or you make the repair after the colon.

1. **The thing is sharp, and its words are easy to read:** `focus` on its middle, then `fstop` 0.4 higher.
2. **The thing is whole, and no edge cuts a word that is read.** A menu shows its first row too, and a tenth of the picture stays free around it: `at` closer to its middle, then `width` a tenth larger.
3. **No ground shows, or a clear piece of it,** from a tenth to a third of the picture. A thin strip looks like a mistake, except around the whole page at the end, so this counts for more than the free tenth: `width` a tenth smaller, or `at` away from that side.
4. **No half of the picture is one plain surface:** `at` towards what stands next to the thing.
5. **The colours are as strong as on the page,** except in Lying: `light` at the thing with `size` 3000.
6. **At an angle, something in front of the thing or behind it is clearly soft,** or the page only looks crooked: `fstop` 0.4 lower, down to 1.2, then `yaw` 6 further from 0.

Change one value at a time. When an angled picture still fails after three changes, film the shot straight on: a calm picture is better than a bad angle.
