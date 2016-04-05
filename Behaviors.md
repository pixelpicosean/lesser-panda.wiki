## Motivation

> **D.R.Y**

## What is "Behavior"

In brief a `Behavior` is an isolated block of code that gives an object some abilities like *bounce*, *jump*, *4-way move*. Every behavior works as its own, may or may not combine with others.

## The thought

Since `Behavior` looks like classic `Component`, it may also act like `Component`. 

Some kind of ECS have `systems` and treat target as a holder of component runtime data(the pure ECS style), while the others just create component instances for their target objects(the Unity style).

### Pure ECS system

The pure ECS style can be very performant, its systems are some pure functions which brings robust code. The problem is you need to create systems and add objects with components manually. Also the systems need to be managed during the whole game. This is already supported by LP as `sub-systems`, but may only useful for advanced developers.

### Unity-like components

This is more friendly and supported by almost all the major game engines. My idea of building such a system is inspired by [Stencyl] and [Construct2], both of them have some built-in behaviors which make it possible to create a simple prototype within a few minutes.

### Conclusion

1. Pure ECS for advanced developers and you can create one by hand
2. Behavior system will be self contained and designed to make life easier

## The design

- Behaviors should inherit from `Behavior` class
- `Constructor` only accept one parameter, the settings object
-  It should provides some functions as `actions` to be called
- Behaviors will not be updated at all to make them simpler and more general
