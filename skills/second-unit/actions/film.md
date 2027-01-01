# Step 2: film

## Do this

1. **Work out the times** of each shot with the lists below, before you film it.
2. **Film what happens.** For each shot in which the page changes, call film_scene with `replace`, its `seconds`, and the `css` of its still, which also hides a tooltip that only comes up on a click. `steps` bring the page to where the shot begins. `during` holds what happens in the picture, each with `at`, its second in the shot. The last shot and the logo stay as their stills, which hold the page's own motion, and so does the first, except in a show that scrolls.
3. **Set the camera again.** Call read_shot, because filming moves things on the page and can change lengths. Where a length, a time or a place has changed, give change_shot the whole camera of that shot once more: `keys` are always replaced as a whole.
4. **Look at each filmed shot.** Call see_picture with `wait`, and again when it gives up after 40 s, at four times: the start, the action, 0.5 s after it, and the end. The thing is in all four, and the answer is complete at the last. In a show, look at four pictures for each second of the big moment. Each shows what the one before showed, moved on a little. If not, the scroll is too fast: let it go half as far. If all four look the same, it is too slow: let it go twice as far.
5. **Look at the whole video** with see_picture without times. Where three small pictures in a row show the same, leave out the waiting. Where a step of the story is missing, give that shot 0.5 s more rest after its answer.

## Times

- **From the start of a shot to its first click: 1 s.** The eye finds the place, and the cursor needs 0.7 s to get there.
- **From a complete answer to the next action in the same shot: 0.8 s.** Two at once are read as one.
- **From the complete answer to the cut: 1 s.**
- **When the shot ends on its click or its key:** the cut 0.4 s later. A click alone comes at 1.6 s then.
- **Type at most 20 letters.** They take 0.9 s.

Example: a click at 1 s opens a menu in 0.3 s. The next click is at 2.1 s, its answer is complete at 2.4 s, and the shot is 3.4 s long. A shot that comes out under 2 s rests longer. One over 5 s has waiting to leave out, unless it is the last or the big moment of a show.

## Where the answer to a click goes

Take the first line that fits.

1. **It begins within 1.5 s, and a part of it lies in the picture:** it stays in the shot of the click, and no later shot shows it happen again.
2. **It begins within 4.5 s:** the shot ends on its click. The next shot has the same click in its `during` at 1 s, and `"plate": { "from": 1.15 }` in change_shot cuts its start off. `from` is the second at which the answer begins, and `seconds` is the length of the shot plus that.
3. **The page works for longer:** the shot ends on its click. The `steps` of the next shot click and wait for the working time less 4.5 s, so for 1.5 s when the page works for 6. A scene begins about 4 s after its last step, so the answer begins 0.5 s into the shot.

Because of those 4 s, a change that people should see never belongs in `steps`.

## The mouse

People follow the mouse, so it behaves as if one hand moved it through the whole video.

- **Where it goes, it clicks at once.** A `click` brings the mouse there and presses, so it needs no `hover` before it. A `hover` alone is for a thing that answers without a click.
- **No cut between its arrival and its click.**
- **After a cut it is where it was.** When the next shot shows that place, its `during` begins with a `hover` at 0 there.
- **It covers no word that is read.** `cursorKeys` in change_shot moves one stop of it, as a list like `{ "filmed": 1, "at": [1408, 878] }`. The `hover` after the cut goes to the same place.
- **A shot without `during` has no mouse,** so the last shot and the logo have none.

Example, after a shot that ended on the row B1:

```json
"during": [ { "do": "hover", "target": "role=option[name=\"B1\"]", "at": 0 }, { "do": "click", "target": "role=button[name=\"Save\"]", "at": 1 } ]
```

## Sound

The clicks are heard, as set in step 1. No cut and no move of the camera gets a sound.

When the person gives you a song, call set_song and put every cut on a beat, from the first cut to the last. read_shot gives each shot its `music_beats`, the seconds in it on which a beat falls. Make the shot before the cut longer by the first of them, or, when that is over 0.4 s, shorter by the time from its own last beat to the cut. Change only its rest at the end, which never goes under 0.6 s. Then call read_shot again, because all later beats have moved.
