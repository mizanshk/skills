# Which kind of page is it?

```
Does something fill the window that moves by itself or while you scroll (3D, a video, a drawing)?
├── Yes → a show
└── No → Can you change something on the page that stays changed?
    ├── Yes → an app
    └── No → a website, also when it answers the mouse
```

An app or a website with a show in one part, such as a picture that opens to the whole window, stays what it is. Only the shots of that part get the views of a show, and the last shot still rises.

Each plan below is the longest version. Leave out a shot when the one before it already shows what it would show.

Where something moves by itself, choose the second at which a shot begins with a `wait` as the last of the `steps`, so that nothing bright or busy lies behind words that are read. One `wait` takes at most 20 s, and several can follow each other.

## An app

The story is one task, and people want to see how little it takes.

1. **Lying, 2.4 s.** The part of the page where the task begins.
2. **Side, 2 to 4 s.** The action: a click and the row picked in what it opens, or a word that is typed and the Enter key. Often the answer begins in this picture, and then the last shot follows at once.
3. **Side, 2 to 4 s.** A second action somewhere else on the page, if the task has one. A task with more than two is too long: take a shorter way to the result.
4. **Straight, 2 to 4 s.** What changes, when it lies outside the picture of the action or comes later.
5. **Rising, 6 s.** The result, then the whole page.

## A website

The story is what a visitor finds: you arrive, you come closer, and there is the best part that answers a visitor, such as a picture that opens or a detail that follows the mouse.

1. **Lying, 2.4 s.** The top of the page.
2. **Side, 2 to 4 s.** The first thing that answers: a `hover` on a card, a menu that opens.
3. **Straight, 3 to 4 s.** The way to the best part, when it isn't on the first screen: one `scroll` of at most 900 px in 2 s that ends on it, at `width` 1360, or the click.
4. **Straight, 3 to 5 s.** The best part answers: it opens, plays or follows the mouse.
5. **Rising, 6 s.** The best part at rest, then the whole page.

A text longer than eight words is never what a shot is about: nobody reads it in a video.

## A show

Examples: a house you walk into by scrolling, a product that turns. The page has a light of its own, so it always fills the picture, with no ground around it.

The story is still one thing a person does: "You open the doors, and you are inside."

1. **Leaning, 3 to 4 s.** The place before anything happens, and the first bit of the way.
2. **Lying close for a button, otherwise leaning, 2 to 4 s.** What starts it: the click on its button, or the scroll that leads to the moment. Leave it out when the moment begins within the first 900 px without a click.
3. **Filled, 4 to 6 s.** The moment people would play again, such as doors that open, in one piece.
4. **Lying close, 2 to 3 s.** Something small and alive, if there is any: a thing that answers a click or a `hover`, a number that counts.
5. **Filled, 5 to 6 s.** Where you arrive.

How the way is filmed:

- **Measure it first.** Call look_at_page with one `scroll` step to each of 12 places, evenly from the top of the page to its end, and then to a few more around the best one. One `scroll` goes 20,000 px at most, and several can follow each other. Note what is seen and what can be clicked at each place. When the page stops before its end, click what is there and go on.
- **Each scrolling shot is one stretch of the way.** Its `steps` scroll to where it begins and wait 1 s. Its `during` has one `scroll`, from 0.5 s until 1.3 s before the cut: it starts and stops softly, and no cut may fall into it.
- **Scroll slowly:** 200 px a second, or 500 on a page that is longer than 20,000 px. A shot of 6 s covers 840 px then, or 2,100. Of a longer moment, take the best part.
- **A cut leaves something out:** the next shot begins at least 900 px further on, or a third closer.
- **Leave out what is dark or empty.** When the picture is nearly black or one plain surface for over half a second, such as a door that stays closed after its click, end the shot before it and begin the next after it.
- **A show that moves by itself needs no `scroll`.**
