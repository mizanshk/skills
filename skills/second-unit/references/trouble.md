# When something is wrong

| What you see | What to do |
|---|---|
| A click hits nothing, or the wrong thing | Take the whole `target` from look_at_page, and hide a banner that lies on top with `css` |
| `at` or `focus` aims beside the thing | Its name is not under `elements`, or the page was scrolled differently where you measured: take `[x, y]` from read_shot of that shot |
| A scroll does nothing | The page scrolls inside a box of its own: give the `scroll` that box as its `target` |
| The first picture is half loaded | The page builds itself up: a `wait` as the last of the `steps` |
| What the story adds is there before the story begins | The page saved it from the recording before: ask the person for a test account, or how to take it back |
| change_shot says to read the shot first | A scene was filmed since, or the person changed something: call read_shot, and keep what they did |
