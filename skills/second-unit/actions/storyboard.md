# Step 1: the storyboard

It ends with one still for each shot and the person's yes.

## Do this

1. **Open the video.** Call open_video without anything and show the person the page it names. Then call it with the address of the site, which has to be running. Ask for the address if there is none.
2. **Walk through the page.** Call look_at_page for its first screen, then for what lies behind its two or three most important controls. Read the page's code when you have it: it says what moves and for how long. Then find the kind of page in [../references/pages.md](../references/pages.md), which also gives the plan of the shots.
3. **Choose the story.** When the person names one, take it. Otherwise write three, each as one sentence: "You *do this*, and *this* happens." The page from top to bottom is a tour and not a story. The tools click, hover, type and scroll: they can't press and hold, or drag. Each gets one point for every yes:

   - Is the result seen without reading a word?
   - Is what changes large and strong enough for a phone? It covers a quarter of the window, in a colour that stands out from what was there. Pale grey on white is lost.
   - Does it happen within 5 s of the action?
   - Does only this product do it?

   Keep the one with the most points. Of two that are level, take the one that changes more of the window.
4. **Write the shots as a table.** Begin with the last one, the result, and go back from it to the start. The plan gives the order and the views, and [../references/camera.md](../references/camera.md) the `width`. For a range of seconds write 3: step 2 makes it exact.

   | # | What happens | The thing and its box | View | `width` | Seconds |
   |---|---|---|---|---|---|

5. **Show whose product it is.** Its name is readable in one shot, or the video ends on its logo. The logo gets a shot of its own when all three are true:

   - You have the product's code, and the real logo is in it. Take it from the page's header, with its own mark, font, weight and colours. The favicon is often only a part of it. Never draw a logo or set the name in another font.
   - No other shot shows the name large.
   - It is the person's own product, not somebody else's site.

   Its page is [../templates/title.html](../templates/title.html), in the background colour of the product's page, with the fonts and pictures inside the html itself. Nothing in it moves: the lens brings the logo in.
6. **Take the stills.** Call film_scene for each shot, in their order, with its `seconds` and without `during`. The first has `"replace": 1`, because open_video already made scene 1. The logo's page goes in as `html`. `steps` lead to the moment the shot is about, such as the menu open or the finished result. Shots of the same screen are scrolled equally far. Give every one the same `css`:

   ```css
   html{scrollbar-width:none} *:focus{outline:none!important}
   ```

   Add whatever hides cookie banners, toasts and development badges, by their names in the page's code, each with `{display:none!important}`. Hide hints and tooltips too, unless one explains the thing of a shot.
7. **Place the camera.** Call read_shot for the names and the boxes. Then call change_shot once, with the ground, the sound of the clicks and all shots in `scenes`: each with its `pageAngle`, `light`, `duration` and `keys`.
8. **Look, repair, look again.** Call see_picture for each shot at its start and its end, then without times for all of them together. Give it a `wait` only when it says that a shot isn't ready yet. Go on until all of this is true:

   - **Each picture** passes the test at the end of the camera file.
   - **Each picture beside the one of its view** in `stills/`, if there is one, is as close and as sharp.
   - **Each still, for one second:** you know what happens in it.
   - **All of them, as small pictures:** no two in a row look alike, the first and the last differ, not all have the same view, and the product's name can be read in one.

   A page that differs at each load is filmed differently from its still: judge that shot again after filming.
9. **Show them and ask.** Say that the stills are on the video's page, where play shows each for as long as its shot lasts. In the chat, give the sentence, the table without its numbers, the length, and the shape: 16:9, unless they want it square or tall. Then wait for the yes, unless they told you to go on without asking.

## Stop and ask when

- the story needs something that stands under "Never" in the main file, or a sign-in,
- none of your stories gets more than one point. Say so, and ask what they want people to see.
