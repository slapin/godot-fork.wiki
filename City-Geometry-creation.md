# Legal
Article text is
(C) Copyright 2016 Sergey Lapin <slapinid@gmail.com>
All rights reserved.

All code in this article is CC-0 licensed unless specially noted.
You can use the code for whatever reason without any limitation.

I claim that I'm not author of the used technology algorithms, I just use
the technology to produce working feature. All materials I use are public accessible.
I write this article based on my own experience of feature implementation.
I'm not aware of your country laws. Some used technologies might be patented and require royalty
payment. I'm not responsible for any losses resulted from reading this article or implementing
the mentioned algorithms or features.

I reserve right to use mild language in this article. So if you're considered minor in
your country, don't read below here.

# Prologue
https://www.youtube.com/watch?v=j99vFXPXHHA
[![Generated city demo](http://img.youtube.com/vi/j99vFXPXHHA/0.jpg)](http://www.youtube.com/watch?v=j99vFXPXHHA)

Any life object implementation in CG requires model. The model is life in a form which is set by simple abstract rules.
The model is always a compromise. So it can be as close to life as possible so to fool the viewer enough, but still
will never be able to be 100% correct. The choice of model is task-dependent. Creation of model can be really time consuming, but for many tasks models are really simple.

Lets imagine the modern city. From far away it is just a set of geometric forms, but as we get closer e see more and more details. However geometric shapes still set  the details.

So we can say that city on level0 is a set of geometric forms, which add details as we become closer. This helps us to
set our model. For simplicity of our tutorial, we set our level 0 model as a set of boxes of different sizes on
a flat plane. This is as easy as we can get.

The described method allows for much more complex models, but that requires more complex code, which would be less understandable, but can be easily advanced to more complex shapes and non-flat terrains as soon as simple implementation is ready.

# L-system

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
We might need some non-final symbols in ouputs for some usage, like geometry object generation,
AI, interrior generation, etc. for later passes.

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

Building generation is another multi-step approach. For realistic-looking city you need all kinds of buildings.
So this is most complicated part regarding details. For box-like buildings we need 4 facades and a roof,
which allows us to stylize our buildings from skyscraper-style to a small suburban house. At this stage you might even want to use fully modeled buildings for some special cases. But the approach allows for fully procedural generation of all styles, as long as you dig deeper.

For a building you set up some global parameters - like building dimensions, roof style,
window size, which facade have entry and various style parameters, as many as detailed you want to be.

Each facade can have its individual parameters too, if you want. Then we go into 3 separate things -
facade generation, roof generation and interior generation (which is large topic of its own)

We also can extend this structure to make more complex building with many facades, so the
facade generation can be used to create hexagonal buildings, or triangular ones.

## Facade generation

Here we use L-system-like approach. We start with Facade rect, which we split into Floors.
Then we split floors into window + wall segments in several steps.
Then we farther split windows into window frame and glass and add various details (sills and blinds)
The result is a set of Rect2s. We can draw them on 2D canvas or generate 3D geometry.
The upper-level code will take care of proper facade placement to form a building.
At 3D generation stage we can use different style of geometry and materials, also
we can produce extra geometric details like columns, pillars, add pre-made meshes.

## Roof generation

The simplest case of roof is flat plane, but we also can use pre-made roofs, as for box-style building
we can just scale mesh all we want. The generated roofs will produce more quality though,
also we can add roof details as we want, which can be pre-made.

# Implementation details
TBD

## Roadmap generation

The roadmap is generated as mesh, so we do
```gdscript
extends MeshInstance
```

We configure parameters which we can edit using GUI as we want:
```gdscript
export(Material) var road_material
export(Material) var sidewalk_material
export var road_width = 3.0
export var road_segment_length = 3.0
export var road_dist = 500.0
export(int) var max_minor_road_segments = 3

```
The Path node which we use to setup generic road map layout
```gdscript
onready var cpath = get_node("path")
```

### Utility functions:
This function tests if the point is far enough from the rest of the road
```gdscript
func test_point(pt, p):
        for m in pt:
                if m.distance_squared_to(p) < road_dist * road_dist:
                        return false
        return true
```
Next 2 functions add a triangle and a quad. In recent Godot version this can be done
simpler and faster.
```gdscript
func add_tri(s, pts):
        for h in range(pts.size()):
                s.add_uv(Vector2(pts[h].x, pts[h].z).normalized())
                s.add_vertex(pts[h])
func add_quad(s, pts):
                add_tri(s, [pts[0], pts[1], pts[2]])
                add_tri(s, [pts[0], pts[2], pts[3]])
```
The following 2 functions calculate additional geometry for road segment
which starts at point, have width and follows the direction.
```gdscript
func calc_leftright(p, dir, width):
        var dir_left = dir.cross(Vector3(0.0, -1.0, 0.0)).normalized()
        var dir_right = dir.cross(Vector3(0.0, 1.0, 0.0)).normalized()
        var p1 = p + dir_left * width
        var p2 = p + dir_right * width
        return [p1, p2]
func calc_leftright_joint(p, dir1, dir2, width):
        var dir = dir1.linear_interpolate(dir2, 0.5)
        var dir_left = dir.cross(Vector3(0.0, -1.0, 0.0)).normalized()
        var dir_right = dir.cross(Vector3(0.0, 1.0, 0.0)).normalized()
        var p1 = p + dir_left * width
        var p2 = p + dir_right * width
        return [p1, p2]
```
This function produces geometry for single road segment
using 2 above functions
```gdscript
func draw_road_segment(s, p, r):
        var dir = (r - p).normalized()
        var h1 = calc_leftright(p, dir, road_width)
        var h2 = calc_leftright(p.linear_interpolate(r, 0.5), dir, road_width)
        var p1 = h1[0]
        var p2 = h2[0]
        var p3 = h2[1]
        var p4 = h1[1]
        add_quad(s, [p1, p2, p3, p4])
```
This function produces geometry for road L joint of any angle
```gdscript
func draw_turn(s, p, d):
        var dir1 = (d[0] - p).normalized()
        var dir2 = (d[1] - p).normalized()
        var j1 = calc_leftright(p, dir1.linear_interpolate(-dir2, 0.5), road_width * 1.1)
        var j2 = calc_leftright(p.linear_interpolate(d[0], 0.1), dir1, road_width)
        var j3 = calc_leftright(p.linear_interpolate(d[1], 0.1), dir2, road_width)
        var j4 = calc_leftright(p.linear_interpolate(d[0], 0.5), dir1, road_width)
        var j5 = calc_leftright(p.linear_interpolate(d[1], 0.5), dir2, road_width)
        var left_pts = [j1[0], j2[0], j3[0], j4[0], j5[0]]
        var right_pts = [j1[1], j2[1], j3[1], j4[1], j5[1]]
        var p1 = left_pts[0]
        var p2 = left_pts[1]
        var p3 = right_pts[1]
        var p4 = right_pts[0]
        add_quad(s, [p1, p2, p3, p4])
        var p1 = left_pts[1]
        var p2 = left_pts[3]
        var p3 = right_pts[3]
        var p4 = right_pts[1]
        add_quad(s, [p1, p2, p3, p4])
        j1 = calc_leftright(p, dir2.linear_interpolate(-dir1, 0.5), road_width * 1.1)
        var left_pts = [j1[0], j2[0], j3[0], j4[0], j5[0]]
        var right_pts = [j1[1], j2[1], j3[1], j4[1], j5[1]]
        var p1 = left_pts[0]
        var p2 = left_pts[2]
        var p3 = right_pts[2]
        var p4 = right_pts[0]
        add_quad(s, [p1, p2, p3, p4])
        var p1 = left_pts[2]
        var p2 = left_pts[4]
        var p3 = right_pts[4]
        var p4 = right_pts[2]
        add_quad(s, [p1, p2, p3, p4])
```
The following function is used to sort points
in array to be clockwise order.
```gdscript
func vec_sorter(vec1, vec2):
        if atan2(vec1.x, vec1.y) < atan2(vec2.x, vec2.y):
                return true
        return false
```
The following function produces road intersections
```gdscript
func draw_crossroads(s, p, d):
        var dirs = []
        var js = []
        var fs = []
        var m = []
        for h in range(d.size()):
                m.append(d[h] - p)
        m.sort_custom(self, "vec_sorter")
        var pts = []
        for h in range(m.size()):
                dirs.append((m[h]).normalized())
                js.append(calc_leftright(p + dirs[h] * road_width * 2.2, dirs[h], road_width * 1.1))
                fs.append(calc_leftright(p.linear_interpolate(m[h] + p, 0.5), dirs[h], road_width))
                var p1 = js[h][0]
                var p2 = fs[h][0]
                var p3 = fs[h][1]
                var p4 = js[h][1]
                add_quad(s, [p1, p2, p3, p4])
                var vtri = [p, p1, p4]
                add_tri(s, vtri)
                if h > 0:
                        p1 = js[h - 1][1]
                        p4 = js[h][0]
                        var vtri = [p, p1, p4]
                        vtri.sort_custom(self, "vec_sorter")
                        add_tri(s, vtri)
        var vtri = [p, js[js.size() - 1][1], js[0][0]]
        vtri.sort_custom(self, "vec_sorter")
        add_tri(s, vtri)
```
The following is the bulk of road network code

```gdscript
func _ready():
        # Called every time the node is added to the scene.
        # Initialization here
        if !cpath:
                return

        if !road_material:
                road_material = FixedMaterial.new()
        if !sidewalk_material:
                sidewalk_material = FixedMaterial.new()
        var pointcloud = Array(cpath.get_curve().get_baked_points())
        var extrapoints = []

        for p in range(pointcloud.size() - 1):
                var next_point = pointcloud[p]
                if test_point(extrapoints, next_point):
                        extrapoints.append(next_point)
                for h in range(0, randi() % max_minor_road_segments):
                        var offt = (randf() * road_segment_length + road_dist)
                        var dir = (pointcloud[p + 1] - pointcloud[p]).normalized()
                        var rn = randf()
                        if rn > 0.5:
                                next_point = next_point + dir.cross(Vector3(0.0, -1.0, 0.0)).normalized() * offt
                        elif rn > 0.49:
                                next_point = next_point + dir.cross(Vector3(0.0, 1.0, 0.0)).normalized() * offt
                        else:
                                next_point = next_point + dir * offt
                        if test_point(extrapoints, next_point):
                                extrapoints.append(next_point)
        var tmp = []
        var tdst = road_dist * road_dist
        for p in range(extrapoints.size()):
                for d in range(extrapoints.size()):
                        if p != d:
                                var hd = extrapoints[p].distance_squared_to(extrapoints[d])
                                if hd < road_dist * road_dist:
                                        tmp.append(d)
                                else:
                                        if tdst >= hd:
                                                tdst = hd
        for p in tmp:
                extrapoints.remove(p)
        var pcon = {}
        for p in extrapoints:
                pcon[p] = []

        for p in extrapoints:
                var tc = TestCube.new()
                add_child(tc)
                tc.set_scale(Vector3(0.1, 0.1, 0.1))
                tc.set_translation(p)
        var ptd = {}
        for p in extrapoints:
                ptd[p] = 0
        var mesh = Mesh.new()
        var road = SurfaceTool.new()
        road.set_material(road_material)
        road.begin(VS.PRIMITIVE_TRIANGLES)
        var count = 0
        while extrapoints.size() > 0:
                #print("sz: ", extrapoints.size())
                for p in extrapoints:
                        var dist = 10000000
                        var idx = - 1
                        if ptd[p] > 3:
                                extrapoints.remove(extrapoints.find(p))
                                continue
                        for r in extrapoints:
                                if p == r:
                                        continue
                                if ptd[r] > 3:
                                        continue
                                var hd = p.distance_squared_to(r)
                                if hd < dist:
                                        dist = hd
                                        idx = extrapoints.find(r)
                        ptd[p] += 1
                        ptd[extrapoints[idx]] += 1
                        if not extrapoints[idx] in pcon[p]:
                                pcon[p].append(extrapoints[idx])
                        if not p in pcon[extrapoints[idx]]:
                                pcon[extrapoints[idx]].append(p)

                count = count + 1
                if count > 100:
                        break
        for h in pcon.keys():
                        if pcon[h].size() == 2:
                                draw_turn(road, h, pcon[h])
                        elif pcon[h].size() == 1:
                                draw_road_segment(road, h, pcon[h][0])
                        elif pcon[h].size() == 3:
                                draw_crossroads(road, h, pcon[h])
                        elif pcon[h].size() == 4:
                                draw_crossroads(road, h, pcon[h])
        road.generate_normals()
        road.index()
        road.commit(mesh)
        set_mesh(mesh)
```
This road algorithm is simple and flexible, the result is very interesting but it leaves a lot for improvement,
also it gets slow very quickly.

I've come up with another approach. which gives better results and easier to use with city generation as whole.
The main reason for that is that it avoids geometric operations. It uses only 2D and produces 3D geometry only as last step.



## Facade generation

TBD

## Making building

TBD

## Combining into city

TBD
