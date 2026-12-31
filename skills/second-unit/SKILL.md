---
name: second-unit
description: "Direct a short video of a real, running web page with Second Unit: story, scenes, camera, timing, words and sound. Use whenever somebody wants a video, film, promo, demo, launch video, product video, teaser or clip of a site or a web app, also when they don't name Second Unit. Not for drawn or mocked interfaces, videos with a voice or actors, the text of the post, judging a video that exists (that is review-video), or how the tools are called."
---

# Directing a video of a web page

Second Unit films a real, running web page through a camera. Its tools say how they are called. This skill says what to show, in which order, how close and how long.

**The look:** the page is seen from an angle through an open lens, with one thing sharp and the rest soft, and in some scenes it lies flat on a dark ground. The sharp thing shows where to look, and no screen recording looks like it.

**The goal:** somebody who has never seen the product understands the video with the sound off, can say in one sentence what it does for them, and watches to the end.

## One rule above the others

**One thing at a time: either the page changes, or the camera moves, or words are read, and everything else stands still.** A viewer sees the video once.

## How these videos fail

| Name | How it looks | Fixed in |
|---|---|---|
| The screen recording | Every scene straight on and sharp from edge to edge. Nothing says where to look. | step 5 |
| The tidy sheet | A pale page on a pale ground, turned a little. Nothing is near or far. | step 5 |
| The tour | Feature after feature in the order of the menu. Nobody can say what it was about. | step 3 |
| The slide show | Every scene is cut hard from the one before, each at another pace. | step 5 |
| The drift | The camera creeps through every scene and moves during clicks. | step 5 |
| The far view | The whole page from start to end. On a phone its 14 px text is under 4 px tall. | step 4 |
| Too close from the start | A control fills the first picture. Nobody knows which page it is on. | step 4 |
| The brochure | Words beside the product, or a slogan between every two scenes. | step 7 |
| The better product | Confetti, drawn screens, a tidier list than users get. | step 2 |

## The steps

### 1. Name the job

| Where it plays | Longest | It opens on |
|---|---|---|
| A card or the top of a page: small, silent, repeating | 6 to 20 s, one idea | the product |
| A post, seen by strangers | 15 to 30 s | what goes wrong without the product, for at most 4 s |
| A launch, seen by strangers | 30 to 60 s, one feature from beginning to end | the same |
| An update for people who use the product | 15 to 25 s | what is new, at once |

- When the person has not said where it plays, take the post, and say so in step 9. A launch video for a feed is a post.
- Never add a scene to reach a length. People leave at the first one that tells them nothing new.
- What goes wrong is shown on a real screen, such as an empty list. When no screen shows it, open on the product.
- An update never praises the product or presents it as new: its viewers use it.

The shape of the picture changes every width, so decide it here, by the first line that fits:

```
A place with a fixed shape, such as a card or the top of a page → the shape nearest to that place
A full-height phone format, such as a story → "9:16"
A post in a feed → "1:1" or "16:9", settled at the end of step 3
Everything else, such as a launch on a site or a talk → "16:9"
```

**Done when** one line names the place, the viewer, the longest length, whether it repeats, and the shape or the two that remain.

### 2. Look at the product

For every screen, also those behind clicks, write down:

- one action and its result,
- the words on its controls, because the video takes its own words from them,
- the px size of the smallest text the viewer has to read, from the page's CSS. Without the code, count 14 px.

Collect one `css` text for every film_scene. It hides what belongs to the workshop: cookie banners, development badges, prototype controls, scrollbars (`html{scrollbar-width:none}`) and focus rings (`*:focus{outline:none!important}`). It also hides every toast, hint and tooltip, by the class names in the page's code: they pop up beside the thing a scene is about and take the eye from it.

Never film confetti: the product praises itself there.

Never record a look that the person may want to change. Blur, light, angle and camera moves come from the keys, because those are the rows in the side panel. What is recorded with the page has no row there. When the page draws such a look itself, as a theme does, let it follow a CSS custom property and give the person a row for it with `controls` in change_shot: the page is filmed again when they let go of it. If that takes a line in their code, ask first. If it can't be done, say in step 9 which scenes the panel can't change.

If a screen shows names, faces, addresses, numbers or messages of real people, stop and ask what replaces them before you film anything: a video is public and can't be called back. This is the only question before step 9. If the person said to go on without asking, take a screen without such data or leave the scene out, and say so. The page's own public content and made-up sample data are no reason to stop. Never sign in, sign up or send anything without a yes.

Each name, face, number and title is the same on every screen, and no title stands twice in a list. When that fails, say so in step 9.

**Done when** each screen has these three, and the `css` text exists.

### 3. Write the story before anything is filmed

To see a weak plan and its repair first, open `references/example.md`.

1. **The sentence.** "With [product], [who] [does what]." For an update: "[Product] now [does what]." One thing, in words a stranger knows.
2. **The picture to remember.** The one picture that proves the sentence, mostly the result of the main action. Choose it first.
3. **The scenes,** written backwards from that picture, one for every 3.5 seconds. Between neighbours you can say "because of this, that". If only "and then" fits, it is a tour.
4. **Five tests for every scene:**
   - Take it out. If the sentence still stands, the scene goes.
   - Could a user reach this state in this order? If not, reorder.
   - Does the viewer get something here? A scene in which the product wants something from them, such as their address or a price, goes.
   - Does the same thing happen elsewhere in the same view? One of the two goes.
   - Is the result of its action seen? What is clicked, typed or asked for happens in the same scene or the next, or the video seems to break off.

For a post in a feed, settle the shape now. If the picture to remember is one part of the page, it is "1:1": at the same width on a phone a square picture is 1.8 times as tall as a 16:9 one. If it needs the whole page, it is "16:9".

**Done when** the shape, the sentence, the picture and a numbered list of scenes that pass all five tests are written.

### 4. Choose how close each scene is

Use three distances and nothing between them: a fourth looks like a mistake.

| Shape | Where we are: the page flat on the ground | One part: a panel, a list, a form | One control |
|---|---|---|---|
| 16:9 | 860 | 700 to 900 | 480 to 600 |
| 1:1 | 640 | 700 to 900 | 480 to 600 |
| 4:5 | 700 | 600 to 720 | 480 to 520 |
| 9:16 | one part | 480 to 506 | 480 to 506 |

Inside its range, a part gets 1.25 times the width of its box.

```
Is it the first scene?
├── Yes → where we are
└── No → Is it the click that leads to the picture to remember?
    ├── Yes → one control
    └── No → one part
```

- Where we are shows a piece of the page with one of its edges and the ground beyond it. That says "a page" and leaves the rest to arrive at.
- The whole page never opens a video: nothing is sharp or soft at its width. It is seen at most once, for a result elsewhere on the page than its click, or as a last look before the end.
- Name the one text of the scene that has to be read, mostly a heading or the words on a control. The `width` is at most 40 times its px size from the side (560 for 14 px), 50 times straight on, and 30 times flat on the ground, where letters are half as tall. Most people see the video about 390 px wide. When the scene has to be wider, aim at a smaller part. Where we are, nothing has to be read.
- The `width` is never under 480, where the picture goes soft.
- Aim at the centre of the thing from the scene's first picture. No edge runs through it, and a menu opens inside the picture.

**Done when** every scene has a distance and a number for its width.

### 5. Choose the views and how scenes join

Walk the scenes in their order. For every scene after the first, name its join before its view, with the second list below. A scene that flows on keeps the view it finds. The first scene, and every scene after a hard cut, gets the view of the first line that fits:

```
A control opens over a picture that the page itself shows at an angle, such as a 3D view → straight on,
    or the control looks bent, as it never does in the product
More than 8 words in a row are read, or rows or columns are compared → straight on
It is the first scene, or it shows cards, pictures, a chart or a grid with colour, and no word under 16 px
    has to be read → flat on the ground, but never in a 9:16 video
Everything else, such as a control, a menu, a form or small text → from the side
```

- **Flat on the ground** gives the video its depth: the page lies on a dark ground, the camera looks across it on a diagonal, and its near and far ends are soft. Such a still needs three things: an edge or a corner of the page with ground beyond it, something with colour near the camera, and the thing itself sharp. A page without colour looks like a grey slab here, so film it from the side.
- Straight on is never two product scenes in a row, and at most a third of them. When the tree gives more, aim at a smaller part with fewer words. A heading or a button is no reason for it: a few words stay readable at an angle.
- The ground (`field`) is near black in every scene, title pages too, and a little lighter only where a dark page would lose its edge. On its own pale colour a page shows no edge, and a pale title page between dark scenes is a flash. The light falls off only in the flat view. In the others a pale page turns a dirty grey.
- `focus` is the thing the scene is about.

Most scenes go on from the one before without a join that anybody sees, and a hard cut is a chosen moment. Name the join of every scene after the first, by the first line that fits:

```
A wait or a scroll of more than 1 s is left out before it → a hard cut
It is on another screen, and no click in the video leads there → a hard cut
What has to be read can't be read in the view the scene before ends on → a hard cut
Everything else → it keeps that view and flows on
```

- **It flows on.** While the scene stays under 8 s and the next thing needs no `steps`, it is the same scene, and the camera or the focus moves there. Otherwise it is a new scene that begins on the exact picture on which the last one ended: the same page in the same state, and a first key with every value of the last key before it. When a click opens another screen, the scene of the click lasts until that screen stands, and the new scene begins on it with those same values: the page changes under a camera that stands still, as it does for a user. Two states that each prove something, such as an open menu and the list it leaves behind, stay two scenes, so that the storyboard shows both.
- **Count them.** With three or more scenes of the product, at most half of the joins between them are hard cuts. A title page between two of them counts as one. When there is room for another, spend it on the flat view of a scene with colour: it is worth more than one more scene from the side. When the tree gives more, film the scenes before in the view that the next ones need, or take a scene out.
- **A hard cut** goes to another thing, in a view of another kind or from the other side, which is the sign of `yaw`. Cut to the thing just seen, or to a view that looks like the last, it is taken for a fault in the file. When the tree asks for that, give both scenes one view and let them flow. With a song, a hard cut sits on a beat. Exception: equal things, such as three filters, keep one view, at most three times and each time shorter.
- Never speed anything up. The `steps` of the scene after a hard cut do the waiting. A scene begins about 4 s after its last step is over, so what a click sets off sooner than that is done before the scene begins: put that click in `during`.

Inside a scene the camera arrives first and stands still. Then the thing happens and its result is read. Only then the camera moves again.

- No click lies between two keys that differ, at any angle, or the eye chases the button and misses what the click does.
- A move changes the width by at least 10 % or an angle by at least 8°. A smaller one is felt as unrest and not seen as a move. The keys every new scene comes with creep like that, so replace them.
- Going closer, going sideways and a new `focus` are one move between the same two keys. Two in a row look like a correction.
- One move in a scene. A second one only leads back to the whole page after a click.
- The camera never moves in the first second of the video. Nothing has given it a reason.
- **The change of focus.** When the next thing is already in the picture and the width is 900 or less, the camera stays and only `focus` goes there. It is the first choice before the camera moves.

Now open `references/camera.md` for the angles and the keys to copy.

**Done when** every join is named, and every scene has its keys with their times.

### 6. Set the times

| What | How long |
|---|---|
| A scene | 2 to 5 s. Up to 8 s only when a second thing happens that belongs to the first. |
| The first picture, before anything happens | at most 2.5 s |
| Start of a scene to its first click | at least 1.0 s: the eye needs 0.3 s, the cursor 0.7 s |
| The camera's arrival to a click | at least 0.6 s, so the cursor sets off after the camera stands |
| A change of focus | 0.8 s, and it arrives at least 0.3 s before anything happens there |
| After a click, nothing to read | 0.6 s |
| After a click, something to read | 1 s to find it and a quarter second for each word, at least 1.5 s |
| Click to click in a row | 1.0 s |
| Typed text | one or two words: typing runs at three times a person's speed and can't be slowed. Longer text goes into `steps`. |

Something on the page moves in the first second of the video, or it looks like a still. The cursor gliding to a click at 1.0 s does that. Without clicks, start a scroll or a hover at 0.4 s.

Keep one pace: no scene is more than twice as long as a neighbour, unless a second thing happens in it.

**Done when** every `during` step has its `at`, and every scene its seconds.

### 7. Decide the words

```
Does it play on a card?
├── Yes → no words. One line only if the video doesn't say its sentence without it.
└── No → at most one line for every three scenes of the product
```

A line

- has 2 to 6 words and stands alone on a title page, never beside or over the product. Nobody reads and watches at once.
- comes before the scene it belongs to and says what is about to happen.
- names the action in the words on the product's own controls, with one word more only when a stranger can't tell what the product is for. No number, no praise, no punchline: they sound like an advert.
- goes if the video says its sentence without it.

The first scene is never a title page: people see the first picture before the video plays, and a line that has yet to appear leaves it empty.

**Done when** every line is written with the scene it comes before.

### 8. Decide the end

```
Does the video repeat?
├── Yes → the last scene ends on the page and the key values with which scene 1 begins
└── No → Can the product's mark (its logo) be taken from its page?
    ├── Yes → a title page with the mark alone
    └── No → the picture to remember, whole
```

The last picture stands still for 1.5 to 2 s and never asks for anything. A video that announces a launch, also as a post, may show one address under the mark, and nothing else. render puts a small "Made with Second Unit" tag into a corner for the last 1.5 s: say so with the storyboard, and leave it out with `tag` when the person doesn't want it. The video never fades in or out.

### 9. Show a storyboard, and stop

The person sees stills of every scene before anything is filmed with its motion. A still is changed in seconds, a filmed scene in minutes.

- Film each scene without `during`. Its `steps` lead to its most telling moment: the word is typed, the menu is open, the result is there. When the page itself moves on, as in a long scroll, they lead to its start, and the chat says the rest. After a step that lets the page glide, add a wait of 1.5 s.
- Each still gets the scene's seconds and one key. A scene in which the camera moves gets the keys of that move, so that play shows it and the yes covers it. In the chat such a scene has two pictures, before the move and after it, because one can't be both.
- Look at all of them together and repair: two that look alike across a hard cut, an edge through a word, more than half a picture empty, a flat view without its three things.
- In the chat, write the sentence of step 3, one row per scene (what happens, how it joins, what the camera does, the words on screen, the seconds), and what you assumed.
- Wait for a yes. A note changes only the stills it names. In the next round, keep every number and mark each still as new, changed or as it was.
- A picture says more about a view than words. When the person gives one, match its side, its height, its closeness, what is sharp and its ground, and name the values you took. When a note about a view is still open after one try, ask for such a picture.
- After the yes the storyboard binds you: the video has no scene, move, angle or word that it doesn't show. An idea you have later is a question to the person, never a change.

If they told you to go on without asking, make the storyboard, repair it, and go on.

**Done when** the person has said yes to the stills, the joins, the moves and every word.

### 10. Film, direct, review, then add sound

Film each scene in which something happens again in its place, with `replace`. A title page and a page that stands still are done. Now `steps` lead to its start, which for a scene that flows on is the state in which the scene before ends, and `during` holds what happens. A scroll moves the page by at most the height of the picture in a second, its `seconds` say how long it takes, and no second scroll begins before it is over: faster than that, the eye sees a flicker and no page. When the way is too long for the scene, show less of it. Keep its `css`, then replace its keys. Hide the cursor in a video without clicks.

Then review the video with `../review-video/SKILL.md`. Repair what it finds and review again, three rounds at most.

Only then open `references/sound.md`: the video has to work without sound first.

## Working with the person

- **Speak plainly.** The names in this skill are for you. Say "the camera never stops moving", not "the drift".
- **A yes is needed for** the storyboard of step 9, each word on screen that is new or changed, and the song.
- **A note changes only the moment it names.** Everything after it stays as it was, to the number.
- **"As before" means the exact earlier values.** Before every round of notes, keep what read_shot gives for each scene you will change.
- **Several versions** differ in story, order or distance, never only in a colour.
- **"A video like that one"** means its length, pace and sort of scenes, never the same scenes.
- **The version they like stays.** Try a new idea with make_take, which leaves the open take alone.
