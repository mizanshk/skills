# Sound

Opened at step 10, after the video has passed its review without sound. Sound never repairs a video, and most people see it muted.

## The song

```
Has the person given a song file?
├── No → the video has no song. Never choose one yourself. Go on to the clicks.
└── Yes → Have they said at which second of the song to begin?
    ├── Yes → that second is `start`
    └── No → ask. If they leave it to you, `start` is 0, and say so.
```

- `at` is the second of the video where the product's answer begins: the first scene after what goes wrong. In a video that opens on the product it is 0. Before that the video is silent, so the song marks the turn.
- Leave the fades as set_song makes them. The song then ends with the last picture.
- The times of step 6 are set before the song is there, and the song moves only the hard cuts. A scene that flows on has no cut to hear, so it waits for no beat.

## Hard cuts on a beat

Every hard cut of step 5 sits on a beat, or the video and the song seem to run apart. They are few, because most scenes flow on.

1. Call read_shot. Each scene has `music_beats`, the seconds of that scene on which a beat falls. The first number is how long after the cut the first beat comes. The distance between two numbers is one beat.
2. For each scene that begins with a hard cut, look at its first number.
   - If it is 0, the cut is on a beat.
   - If it is at most half a beat, make the scene before it longer by that number.
   - If it is more than half a beat, make the scene before it shorter by one beat minus that number.
3. Change the `duration` of the scene before and the `t` of its last key by the same amount. Only its last standing-still stretch changes, and the values of its last key stay, so a scene that flows on from it still fits.
4. Never make that stretch shorter than step 6 allows. If shorter would break it, make the scene longer by the first number instead.
5. Start with the earliest hard cut and call read_shot again after each, because every change shifts the beats of the scenes after it.

## The clicks

```json
{ "about": "Clicks can be heard", "change": { "clicks": { "sound": "soft", "volume": 0.25 } } }
```

A click is never louder than the song, and 0.25 stays under a song at its usual volume of 1. Use the same value in a video without a song, so that a click is a tick and not an event.

## Before the file is made

In a video that repeats, the small tag that render puts into the last 1.5 s makes the last picture differ from the first. Tell the person this before you render, and ask whether to leave the tag out.
