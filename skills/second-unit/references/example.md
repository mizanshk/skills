# One video, from the sentence to the last scene

Opened at step 3. Brindle is an invented product: a page on which the owner of a small café plans who works when. The person asks: "Make a short video of Brindle that I can post."

## Step 1: the job

A post in a feed, seen by strangers, at most 30 s, plays once. The shape is 1:1 or 16:9, settled at the end of step 3.

## Step 2: the screens

| Screen | Action and result | Words on its controls | Smallest text to read |
|---|---|---|---|
| Week | A click on "Fill the week" fills all 21 slots, after 6 s of working. A click on one slot opens a list of names. | "Fill the week", "Send to team" | 16 px on the buttons, 14 px in the slots |
| Team | Lists six people with their hours. The names are made-up sample data, so nothing has to be asked. | "Add person" | 14 px |
| Availability | Each person's free days as switches. | "Save" | 13 px |
| Reports | Hours for each month as bars. | "Export as PDF" | 12 px |

`css`: `html{scrollbar-width:none} *:focus{outline:none!important} .dev-badge,.toast,.tooltip{display:none!important}`

Brindle shows a toast, "Week filled", after the click. The `css` hides it: the full grid says the same.

## Step 3: a first plan, which is weak

Sentence: "Brindle is the modern way to run your café team."

| # | Scene | Seconds |
|---|---|---|
| 1 | Title: "Scheduling, reinvented." | 3 |
| 2 | Week, whole page, the camera creeps closer | 5 |
| 3 | Team | 4 |
| 4 | Availability | 4 |
| 5 | Week, whole page, straight on, click on "Fill the week" | 4 |
| 6 | Reports | 4 |
| 7 | "Export as PDF" | 3 |
| 8 | Mark, address, "Start free today" | 3 |

What is wrong with it, by the names of the skill:

- **The sentence names nothing a person does.** A stranger can't repeat "the modern way" and mean anything by it.
- **The screen recording.** Every scene is straight on and sharp all over, so nothing says where to look.
- **The slide show.** Seven hard cuts, and none of them has a reason.
- **The tour.** Between scenes 2, 3, 4, 6 and 7 only "and then" fits. Take any of them out, and whatever the video says is still said.
- **The brochure.** Scene 1 praises the product in words that stand on none of its controls. It is also the first scene, so the picture people see before the video plays is an empty ground.
- **The far view.** Scene 5 holds the one click that matters, on a button 180 px wide in a picture 1600 wide.
- **The drift.** The move in scene 2 has no reason that can be said.
- **The end** asks for something.
- Nothing shows what goes wrong without Brindle, so a stranger has no reason to want what follows.

## Step 3 again: the plan that was filmed

Sentence: "With Brindle, a café owner fills next week's rota with one click."

Picture to remember: the week with all 21 slots filled. The grid is one part of the page, 700 px wide, so the shape for this post is 1:1.

Backwards from it: the week is full because the button was clicked. The button matters because filling the week by hand takes 42 clicks, two for each slot.

Two things from a second plan went. A scene of the Team page with everybody's hours failed the first test, because the sentence stands without it. The line "Fill the week" on a title page went in step 7: two scenes of the product allow no line, and at a width of 480 the button says the same words.

| # | Scene | What happens | Join | Distance and view | Seconds |
|---|---|---|---|---|---|
| 1 | Empty week | The grid is empty. A click on Monday morning at 1.0 s opens the names, a click on "Ana" at 2.0 s fills one slot. Twenty stay empty. Then the camera goes to "Fill the week", which is clicked at 4.0 s. | | flat on the ground from the left: yaw -36, pitch 32. Where we are in 1:1, 640, then one control, 480. | 4.6 |
| 2 | Full week | The slots fill row by row, from 0.5 s to 1.7 s. | hard cut | flat on the ground from the right: yaw 36, pitch 32. One part, 880. Standing still. | 3.5 |
| 3 | Mark | The mark of Brindle alone. | hard cut | title page, 900 in 1:1, straight on, standing still | 2 |

How each decision came about:

- **Scene 1** is the first scene, so it is where we are: the page flat on the ground, 640 wide in a square picture. It looks from the left, because Monday's column lies there, and aims near that corner so that an edge of the page and the black ground beyond it are in the picture. The grid's coloured row of days lies near the camera and is soft. It shows what goes wrong on a real screen, in under 4 s: one slot by hand, twenty to go. The cursor that glides to the first click is what moves in the first second, and the first action comes well before 2.5 s.
- **The button** is on the same screen, and its 16 px words can be read in the same view at 30 times their size, 480. So it flows on: it is the same scene, and the camera moves there. A change of focus would be the first choice, but the button is too small at 640. It is the click that leads to the picture to remember, so the camera arrives at one control, and the focus goes with it. Had the words been 14 px, they could not be read flat at any allowed width. The button would then be seen from the side, in a scene of its own after a hard cut.
- **Scene 2** is the same screen again, but Brindle works for 6 s before the slots fill, and that wait is left out. So it is a hard cut, and its `steps` do the click and wait 1 s. A scene begins about 4 s after its last step is over, so this one begins 5.5 s after the click and the first slot fills at 0.5 s. Had Brindle worked for less than 4 s, the week would have been full before the scene began. The click would then stand in `during`. A hard cut goes to another thing than the one just seen: from the button to the grid. Both views are flat, so this one looks from the other side. The filling plays and is over, so the camera stands at the width that shows all of the grid, 1.25 times its 700 px, and doesn't move. At 880 the ground takes nearly half of the square picture, which is the limit.
- **Scene 3** ends a video that plays once, and the mark can be taken from Brindle's page. It is a post and no launch, so no address stands under it.
- **No product scene is straight on.** Only the title page is. The `fstop` is 2 in both flat views.
- **The video is 10.1 s long.** The limit was 30 s, and no scene was added to come nearer to it. Its scenes are 4.6 s and 3.5 s, so neither is twice as long as its neighbour.

The ground and the light, once for the video:

```json
{ "about": "Dark ground, light falls off",
  "change": { "field": { "center": "#0a0a0a", "edge": "#030303" }, "look": { "falloff": 0.55 } } }
```

The times of scene 1, from the table of step 6: clicks at 1.0 s and 2.0 s, 0.6 s after the second one, a move of 0.8 s, 0.6 s from the arrival to the click at 4.0 s, and 0.6 s after it.

```json
{ "about": "Stand, go to the button, stand",
  "change": { "scenes": [ { "pageAngle": 0, "light": { "at": [330, 300], "size": 480 }, "keys": [
    { "t": 0,   "at": [420, 380],      "width": 640, "yaw": -36, "pitch": 32, "focus": "Monday morning", "fstop": 2, "ease": "linear" },
    { "t": 2.6, "at": [420, 380],      "width": 640, "yaw": -36, "pitch": 32, "focus": "Monday morning", "fstop": 2, "ease": "smootherstep" },
    { "t": 3.4, "at": "Fill the week", "width": 480, "yaw": -36, "pitch": 32, "focus": "Fill the week",  "fstop": 2, "ease": "linear" },
    { "t": 4.6, "at": "Fill the week", "width": 480, "yaw": -36, "pitch": 32, "focus": "Fill the week",  "fstop": 2, "ease": "linear" }
  ] }, {}, {} ] } }
```

Scene 2 as it was given to film_scene:

```json
{ "name": "Full week", "seconds": 3.5,
  "css": "html{scrollbar-width:none} *:focus{outline:none!important} .dev-badge,.toast,.tooltip{display:none!important}",
  "steps": [ { "do": "click", "target": "Fill the week" }, { "do": "wait", "seconds": 1 } ] }
```

## Step 9: what the person was shown

Four stills in the studio: the first and the last picture of scene 1, whose keys let play show the move between them, and one each for scenes 2 and 3. In the chat: the sentence, the shape, the table of three scenes with their joins, "No words on screen", and three things assumed: it is for a post in a feed, it plays once, and it has no song.

The person asked to see scene 2 from lower down, which took the pitch from 38 to the 32 in the table above. The still was shown again marked as changed, and the other three as they were. After the yes nothing was added.

## Step 10: the review

The review with review-video began with what a stranger would say: "You press one button and the week's rota is full, for somebody who plans shifts." That says what the sentence of step 3 says. It had one finding, a slot cut by the right edge in scene 2, repaired by moving the aim 40 px to the right. The second round had nothing to change.
