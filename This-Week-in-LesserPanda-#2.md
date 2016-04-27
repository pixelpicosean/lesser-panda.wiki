Covering the week of 2016-04-21 to 2016-04-27.

This week I've been quite busy on my own projects, so have not done too much on LesserPanda.
But some new ideas come to my mind that may break current designs. Drafts about these
ideas are coming next week.

## New samples and improvement to the old ones

A new tiny box is added to the tilemap, you can press direction keys to
make it move left, right and jump. The box collides with whole tilemap
and you'll get the idea how to creating a tile based platformer.

Although features of Tilemap are not complete, it provides enough functionalities
for simple tilemap based games. Think about "breakout", "falling wizard", you name it.

And a new `Timer` sample is added, which contains everything a `Timer` can do
for now. It is very barebone, I'm coming back to polish it later after
a huge refactor of `Timer` module. There's a [draft](https://github.com/pixelpicosean/lesser-panda/issues/7)
that lists some new methods. And another `Timer` based draft is brewing
in my mind. I believe it will make `Timer` more powerful than ever.

## Re-think about `Actor`

`Actor` is a concept I tried to introduce to simplify the case where
we want to combine a `DisplayObject` with a `Body`. It is expected
to become a game changer that will make better game making experience.
I've tried to use it in my several prjects and find that it dramatically
reduces lines of code. This kind of thing looks like the `PhysicsSprite`
of [Panda.js v2] while in a better enhanced version.

### Why I am Still Not Satisfied

The only advantage of `Actor` is to reduce boilerplate code in my experience
so far, which is of course not what I expected.

### The New Ideas to Save

Can we make `Actor` the first class citizen of LesserPanda like what
[Unreal Engine](https://www.unrealengine.com/) does?

> Yes, of course!

As I am also building a [game editor](https://github.com/pixelpicosean/lesser-panda-editor) for LesserPanda,
if the engine works well with it I'll be happy. After cleaning up the
informations collected from various engines and ideas from the head,
I finally decided to make `Actor` and `Behavior` the first class citizen
and start to extend the whole engine based on them.

### What is Exactly The Design?

First, let's make `Actor` more powerful:

- `Actor` will become the basic element that can be *spawn* and *add* to
a `Scene`.
- More `Actor` lifecycle methods.
- Physics body creation and attach with ease, and will not be added by default.
- `Actor` will automatically activate `Behavior` that attached to it when it is added to a scene and *waked*.
- `Actor` has a `Blackboard` instance for data sharing between `Behaviors`.

And don't forget our `Behavior`:

- `Behavior` will no longer modify the target(`Actor`), instead it will broadcast events from its target.
- `Behavior` can be a collection of *pure functions* and no need to create instance of it.
- A new `Blackboard` class that serves as a data storage and broadcasts property change events.
- [Behavior Tree](https://en.wikipedia.org/wiki/Behavior_tree_(artificial_intelligence,_robotics_and_control)) can be used as a simple `Behavior`.
