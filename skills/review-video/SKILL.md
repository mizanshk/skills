---
name: review-video
description: "Judge a video made in Second Unit from its pictures and say exactly what to change. Use when somebody asks 'is this video good', 'what's wrong with my video' or 'review it', and after every video made with the second-unit skill, before it is called done. Not for making a video (that is second-unit), and not for videos from other tools."
---

# Reviewing a video

This skill judges one video in Second Unit and names the few changes that would help it most. It judges pictures, because a video that is right in its numbers can still be unreadable.

**The measure:** somebody who has never seen the product understands the video with the sound off and can say in one sentence what the product does for them.

## Before you look

1. **Which video and which take.** The open take, unless the person names another.
2. **Who made it.**
   - You made it with second-unit: its plan and the storyboard the person approved are the measure. A scene, a move or a word that the storyboard doesn't show is a finding, however good it looks.
   - Somebody made it by hand: what they wanted is the measure. If the video doesn't show that, ask for it in one sentence first. Never report a choice as a mistake only because second-unit would have chosen differently. A choice is a finding only when it hurts the measure above.
3. **You change nothing** unless second-unit called you, because a review that edits takes the decision away from the person. To test a repair, give it to see_picture as a `change`, which keeps nothing.

## What to look at, in this order

1. see_picture without times: the whole video in small pictures. Write down at once what a stranger would say the product does, because afterwards you know too much.
2. see_picture at the start, the middle and the end of every scene.
3. read_shot, for the keys, the clicks and the seconds. Numbers come last: they explain what you saw and never replace it.

## A fresh pair of eyes

Whoever made the video sees the plan in its pictures. When you can start another agent, give that agent only the pictures in their order: not the plan, not the sentence, not your reasons, and not the product's name unless the pictures show it. Ask four things:

1. What does this product do, and for whom, in one sentence?
2. What do you look at first in each picture?
3. Which picture would you take out?
4. What is the one worst thing, and in which picture?

Its first answer replaces your own in line 1 of the list. Leave out a finding of its that names no picture. After each round of repairs ask a new agent, because one that has seen the video knows too much.

Without another agent, your own sentence from the small pictures stands, and your answer says that nobody else has looked.

## The list, largest damage first

Walk it from the top. A repair high up often replaces the scenes that lower findings are in.

1. **The sentence.** What a stranger says the product does differs from what the maker wanted, or no sentence can be made. The fault is then in the scenes and their order, and no camera repairs it.
2. **A scene that tells nothing new.** Take each scene out in your mind. If the sentence still stands, the scene costs viewers and gives nothing.
3. **Two things in one picture.** The eye lands first on something else than the thing the scene is about, or two things compete.
4. **It can't be read.** Words the scene depends on are too small in the small picture, an edge runs through a word or a row, a menu opens out of the picture, or half of a picture is empty ground.
5. **Nothing says where to look.** The picture is sharp from edge to edge, a pale page lies on a ground of its own colour so that nothing is near or far, or `focus` in read_shot names something else than what happens.
6. **The camera moves while something happens.** The keys on both sides of a click differ, or a move has no reason that fits in one sentence.
7. **It is not the real product.** Something is on screen that users don't get, something from the workshop such as a cookie banner, a toast or a hint that pops up beside the thing, or the data of real people.
8. **The times.** A click comes before the eye has found its place, a result is gone before it is read, nothing happens in the first 2.5 s, or one scene is more than twice as long as its neighbour for no reason.
9. **A join that shows.** More than half of the joins between scenes of the product are hard cuts, so the video is a slide show. Or a scene that goes on from the one before begins on other key values than that one ended on, so the picture jumps. Or a cut leads to the thing just seen, or to a view that looks like the last, and is taken for a fault in the file. Or an action is never followed by its result.
10. **The first and the last picture.** The first is empty or unfinished, though people see it before the video plays. The last doesn't stand still, or it asks for something.

## The answer

Always in this form.

1. **The video and the take.**
2. **What a stranger would say the product does,** in one line, and who said it: another agent, or you.
3. **Findings, five at most,** in the order of the list. Each has:
   - the scene and the second,
   - what is seen there,
   - why it hurts, in one clause,
   - the exact change in values that repairs it, such as "scene 3, key 2: width 1200 to 800, at 'Filters'" or "scene 2: the click at 0.4 to 1.0".
4. **What is good and has to stay,** in one line, so that no repair removes it.
5. **What pictures can't show:** the seconds with a scroll, a fast move or a video, so that the person plays them once and looks for flicker and speed.

- A finding without a scene, a second and a value is an opinion. Leave it out.
- "Nothing to change" is a valid answer.
- When the video was made with second-unit and `../second-unit/SKILL.md` is there, take the values for a repair from its steps. Otherwise take them from another scene of the video where the same thing works.

## Before you say the video is done

Answer each with yes or no. One no means it is not done.

- [ ] Did somebody who doesn't know the plan say the sentence from the pictures alone, or does your answer say that nobody else has looked?
- [ ] Does the eye land first on the thing each scene is about?
- [ ] Can every word a scene depends on be read, with none cut by an edge?
- [ ] Are the keys equal on both sides of every click?
- [ ] Does every scene either go on with the camera exactly where it stood, or cut to another thing in another view, and are at most half of the joins such cuts?
- [ ] Is everything on screen the real product, without a toast, a hint or anybody's real data?
- [ ] Is the first picture complete, and does the last one stand still?
- [ ] Has every finding a scene, a second and a value?
