---
name: second-unit
description: "Make a short video of a real, running web page with Second Unit: one story in 3 to 6 shots, hard cuts and a real lens. Use whenever somebody wants a video, film, promo, demo, launch video, product video, teaser or clip of a site or a web app, also when they don't name Second Unit. Not for drawn or mocked interfaces, videos with a voice or actors, the text of the post, judging a video that exists (that is review-video), or how the tools are called."
---

# A video of a web page

You film one story on a real page: one thing a person does there, from the start to the result. People see it muted, on a phone, while scrolling. Every rule here serves one of three things: they understand it without sound, they can read what matters, and it looks good enough to watch to the end.

## What it looks like

Before you plan, open the seven pictures in [stills/](stills/). Your own stills are measured against them.

- `lying.jpg`: the page lies on the ground, seen across a corner. One row is sharp, and the page is soft behind it and in front of it.
- `side-menu.jpg` and `side.jpg`: the page stands upright, seen from the side. One menu or panel is whole and sharp and fills a third to a half of the picture. A single button stays smaller.
- `straight-close.jpg`: a panel straight on, with every word sharp.
- `straight-whole.jpg`: the whole page, where the last shot ends.
- `leaning.jpg` and `lying-close.jpg`: a page that is a show by itself, from the side and on the ground.

## The rules

**The story**

1. **The page is real.** Film the page people use, in its own colours, with the real mouse cursor. Change nothing on it and draw nothing onto it. Only hide what doesn't belong, such as a cookie banner.
2. **There is one story.** One person does one thing, and something comes of it: "You pick a topic, and the lessons change." If the sentence needs "also", it is two videos.
3. **Each shot shows one step of it,** an action or its result, and nothing is shown twice. A shot without which the story is still clear goes, except the first and the last.
4. **The result comes last and stays longest.** It is what people remember and send on. Only the product's logo can follow it.

**The picture**

5. **Each view has its own job.** At an angle people see where they are and what is pressed, straight on they see a whole. The camera file says which one a shot gets. One view all the way looks plain.
6. **You see at once where to look.** What is sharp is the thing the person acts on or a text people can read, never a place between two things.
7. **No two pictures in a row look alike,** or the cut is taken for a fault. A cut goes to another thing, or shows the same thing from another view or at least a third wider or closer. Two angled shots in a row never have the same angle, and the first shot and the last differ too.

**The movement**

8. **It starts at once.** The first picture is understood in under a second, and it is already moving.
9. **Something always moves, and only one thing moves far.** While the page changes, the camera only drifts closer. It makes a larger move only while the page rests. So no second stands still before the last rest, and nobody has to read while the picture swings.
10. **Only hard cuts, 3 to 6 shots and the logo, 10 to 25 seconds.** A shot is 2 to 5 seconds long. The last one, and the big moment of a show, can be 6.

## The steps

1. **Storyboard:** [actions/storyboard.md](actions/storyboard.md). One still for each shot, and the person's yes. A still takes a minute and a filmed shot several, so nothing is filmed with motion before that yes. If they told you to go on without asking, make and check the stills all the same.
2. **Film:** [actions/film.md](actions/film.md). The motion, the times, the mouse and the sound.
3. **Check:** [../review-video/SKILL.md](../review-video/SKILL.md). Repair what it finds and run it once more. Two rounds are the limit.
4. **Hand over.** Say the story in one sentence, and what the check found and left. Call render when the person wants the file. Its last 1.5 seconds carry a small "Made with Second Unit" tag in the lower right corner, which `"tag": false` leaves out. Ask once which they want, or keep it and say so if they told you not to ask.

Read [examples/planner.md](examples/planner.md), one whole video with all its calls, before your first one. [references/trouble.md](references/trouble.md) helps when a picture or a click goes wrong.

**A change to a video that exists.** Change what the person named and nothing beside it. move_click moves one click. What you want to try goes into a new take with make_take, so that theirs stays as it is. Then do step 3 again.

## Never

1. **Never click what sends, posts, buys, deletes or signs in.** A filmed click is a real click. For a page behind a sign-in, sign_in lets the person sign in themselves.
2. **Never film the names, faces, messages or numbers of real people** without asking what replaces them. Sample data is fine, and so is what a site says in public about its owner.
3. **Never add a shot, a word or an effect after the yes.** An idea of yours is a question.
4. **Never choose a song.** The video has one only when the person gives you the file.
5. **Never say it is done without step 3.** Right numbers can still make a picture nobody can read.
