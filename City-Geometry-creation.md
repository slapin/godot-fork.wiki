# Prologue

Any life object implementation in CG requires model. The model is life in a form which is set by simple abstract rules.
The model is always a compromise. So it can be as close to life as possible so to fool the viewer enough, but still
will never be able to be 100% correct. The choice of model is task-dependent. Creation of model can be really time consuming, but for many tasks models are really simple.

Lets imagine the modern city. From far away it is just a set of geometric forms, but as we get closer e see more and more details. However geometric shapes still set  the details.

So we can say that city on level0 is a set of geometric forms, which add details as we become closer. This helps us to
set our model. For simplicity of our tutorial, we set our level 0 model as a set of boxes of different sizes on
a flat plane. This is as easy as we can get.

The described method allows for much more complex models, but that requires more complex code, which would be less understandable, but can be easily advanced to more complex shapes and non-flat terrains as soon as simple implementation is ready.

# L-systen

Most currently known algorithms for generating cities and plants and various other natural and human-made forms
use abstractions like L-systems to implement their processing.

You can read details about L-system in this wikipedia article: https://en.wikipedia.org/wiki/L-system

The basic idea is you have a sequence of input symbols (with priorities), the output sequence
and a set of rules global and local (applied at the same time) which change symbols.
To implement construction we add meta-data to each symbol which represents the nature for the symbol,
so local/global rules change these together with symbols themselves to produce something useful.
Most implementations look like the following algorithm pseudocode:

```python
input_queue = [A, B, C, C, B, A]
outputs = []
while len(input_queue) > 0:
    # getting item with highest priority
    v = get_highest_prio_item(input_queue)
    # remove item
    input_queue.remove(v)
    # apply global and local rules,
    # get new objects, add final symbols to outputs
    m = grow(v)
    # if any new objects generated, add them back to input queue
    if len(m) > 0:
        for d in m:
            input_queue.append(d)
```

The root of the algoritm is grow() function. This one is responcible for production.
Lets have an example.
lets "W" be a wall. With associated Rect2(0, 0, 100, 100) as metadata.
in Grow code we see that we can fit a floor "F" here at least once. So from grow() we
return 2 objects - "F" and "W", with rects Rect2(0, 0, 100, 2.5) (for "F")  and Rect2(0, 2.5, 100, 97.5)
As W is not final symbol, if the height is less or equal to our floor height, we return single object F
with rect which was associated with remains of W.
Of course you go as deep with your changes as possible. If only final symbols are produced,
we add them to ouputs not returning anything. However we might want to precess them farther if we want.
Simplest case is to never return final symbols, adding them to outputs directly. We can always run multi-step processing, this makes algorithm easier to understand.

The above example is about splitting, it is simplest way to generate building facades and work naturally
by increasing details step by step.

Our model allows us to run production steps in 2D then have separate pass to generate 3D geometry.

Also I need to mention that we will not use L-system for roadmap generation, while it is possible and gives
best results. We will use simple 2D dungeon algorithm for roads, which produce reasonable results.
For roads you need real growth instead of splitting, which requires more complex rules. Also you will need intersection check and ability to merge geometry and produce cross-sections from geometry which is amazingly slow and extremely hard to implement with Godot, so this looks nearly impossible now.

# Roadmap generation

City generation should start with terrain and roadmap generation. As our terrain is simple plain we assume we already have it. To generate roadmap we can use 2 approaches.

1. Use one of passable dungeon algorithm generator. The one which I found easiest to use is
use a grid of NxM, fill it with 0 (0 = empty, 1 = road), start at random location and randomly generate link
to right cell or down cell. Do this row by row. I will use this algorithm and cover this later in implementation details.

2. Use L-system-like algorithm. You apply a set of rules and checks and grow roads at nice points.
Usually you generate a set of high-population areas and connect them with highways, then you add normal roads
inside the areas, and small roads to fill districts.

Regardless of what algorithm you used you have a geometry which covers the area of your city,
inside which you have empty space ("lots") and roads. Now you process this geometry with L-system-like structure,
which splits it. At minimum you split lots so that there are places for buildings (building contrours,
which are square) or replace them with city squares, parks, etc. Also you grow sidewalks, reducing "lot" sizes.
This all you can do or don't depending on your requirements. You can use random here or some other criteria.
For roads you might want to split them into lanes (to aid traffic AI later).

# Building generation

TBD