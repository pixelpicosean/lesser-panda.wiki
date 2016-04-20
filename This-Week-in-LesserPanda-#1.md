Covering the week of 2016-04-13 to 2016-04-20.

## Samples Repo

Since LesserPanda laces of document and I don't have much time work on it yet, a samples repo may be helpful to new comers. The samples repo is a simple game project without a index page, you still need to make small changes to launch other samples than the default one.

Currently the default sample is **Tilemap** with collision debug display.

## Tilemap

This weeks major task is to improve the `Tilemap` module, and the progress is good so far. Now it's possible to load maps generated from [Tiled][Tiled], and be able to collide.

Change highlights:

- Tiled map importor
- Collision maps will be automatically compiled to convex polygons and supported by SAT collision solver

### Tiled map importer

Since the design of [Tiled][Tiled] map is different from built-in Tilemap, you need to do some extra steps to make it work. See inline comments of `tilemap` module for more detailed information.

### Collision map

This may be the most complex thing inside LesserPanda. I've tried 2 different algorithms, and finally got it work.

#### Compile tiles into line segments

And here's the result:
![Tilemap collision v1](http://cl.ly/000E232K462O/lp-tilemap-collision-before.jpg)

#### Compile tiles into convex polygons

This brings optimization and solution of collide issues caused by line segments (from algorithm v1).

And the result is much better:
![Tilemap collision v2](http://cl.ly/000E232K462O/lp-tilemap-collision-before.jpg)
