# Overview

Idea for creating temporary obstacles:  (This idea is something i thought of which works lsightly different from Recast since recast involves rebuilding tiles by re-voxelisation,  and A+ Project for Unity adopts a difference approach with boolean cutting per tile, but mine approach is generally geometry triangle-focused and doesn't require tiles...though having a bvh tree of triangles to speed up triangle search queries would be good if you need the performance)

Project start/end points for the edges along given slope/triangular topology of navmesh from given obstacle hovering above. (For sloping surfaces, take note of necessary y=mx+c line formula derivations to determine min/max clamps along x edge direction for the projected blocking edges of obstacle over navmesh surface).

![image](https://user-images.githubusercontent.com/190195/46347113-fa287580-c67c-11e8-8cad-59da7b610348.png)

-With given edge points of obstacle projected over bounding triangle node and the surrounding points for the bounding triangle node, re-subdivide the node triangle (each one) into a new set of sub-triangles. Some form of delauney triangulation can be used like this: https://travellermap.com/tmp/delaunay.htm to generate triangulation from points as a means of subdividing a given triangle node. But if you have any other ideas to generate a good/better triangulation, do suggest them here. Actually, why not use: https://wanadev.github.io/holes-in ?
- Reconnect the nodes, (neighboring and such) to the newly created sub-triangles, each sub triangle forming a new node within the triangle network of each (old) navmesh triangle..

For realtime navmesh update performance, you'd nee a data structure to maintain connection to old navmesh triangle cache (and how many obstacles are covering over it). If remove/move obstacle,  remove obstacle reference from old navmesh triangle cache, and re-adding it to new set of triangle nodes (create cache upon demand) upon moving. If obstacle list of old triangle cache ends up being empty (ie. all obstacles removed), then old triangle can be restored, then reconnect to neighours accordingly (where neighbours may be subdivided accordginly, refer to navmesh triangle cache if this is so..). If obstacle list of old triangle cache still has obstacles in that list, it needs to re-update it's topology based off the remaining obstacles that are still over that given triangle.
___________

Projected individual convex obstacle region over tri-polygon geometry rules:
-------------------
1. From a geometric standpoint, any generated node (triangle) whose all 3 vertices belong to blocking obstacle is considered disabled and non-enterable. They are treated as "holes" and such.
2. When iterating through obstacle edges, determine starting 2D raycast direction to ensure it starts from within current tri-polygon in question. If Forward direction, will add 3D obstacle end-point at tail of raycast. If Reversed direction, will add 3D obstacle end-point at head of raycast.
3. Clip points whose clipped direction points towards the same original obstacle corner are meant to be connected together over an implicit edge. If the projected implicit blocking edge crosses out of the current node triangle from within it, (ie. t2 < 1), then only a 3D obstacle point needs to be further generated at t2. 

![image](https://user-images.githubusercontent.com/190195/46400117-3666df00-c72c-11e8-9ac1-57d3262e9b79.png)

Otherwise, no further 3D obstacle points need to be generated. 

![image](https://user-images.githubusercontent.com/190195/46400109-3070fe00-c72c-11e8-84e3-9ec50ed4b44a.png)

4. If an entire edge of an obstacle, is clipped off away due to sloped gradient of navmesh surface (whether it's zero , negative or positive), an implicit edge to later connect the remaining clip points (if any) towards both original corners of the obstacle edge, is required. This implicit edge operates on rules similar to that of above.

![image](https://user-images.githubusercontent.com/190195/46400124-3961cf80-c72c-11e8-85fb-8bc8fdfad8a4.png)

5. With all given 3D obstacle points within the 3 main corner points of each tri-polygon node, form up a triangulation from these points to subdivide the existing tri-polygon node. 
6. Such a tiangulation if using the delauney method may produce degenerate connecting triangle nodes (zero-area, or extremely thin triangles ) if the 3D obstalce points are clamped to the edge of the current triangle, therefore running along as if it's an edge itself. Degenerate triangles are assigned absolutely zero cost (their repsective nodes are costless), no flow fields, and NO pathed portals are generated for such degenerate nodes during funneling. If found within a degenerate triangle and need a flowfield, always take reference from the neighboring triangle with the closest portal. Alternatively, consider removing degenerate triangles? Not too sure. For a edge-to-edge A star graph, this should be done, but for a centroid based graph, connecting centroid to centriod ? Hmm... Need to see how to convert or collapse degenerated edged triagles and see if neighboring triangles happen to share the same degenerated edge? 


Multiple obstacles over original tri-polygon reference node:
1. Keep track of a list of all obstacles that affect given tri-polygon. (their positions/size,specs, etc.)
2. Anytime an obstacle is moved/removed from within that given tri-polygon, recalculate all obstacle points of all obstacles.
3. To do this, first collect all groups of obstacles that happen to be intersecting against each other in 2D. These obstacles will have to be merged together as a series of outline points. But how should this be formed up? Hmm... Refer to: https://github.com/wanadev/holes-in/blob/master/lib/extruder.js  . Other libraries being used in conjunction with above holes-in, https://github.com/mikolalysenko/cdt2d and https://github.com/junmer/clipper-lib for union merging and subtracting obstacles from main bounding polygon. `cdt2d` is the slowest library though compared to delaunator which is the fastest https://github.com/mapbox/delaunator, but `cdt2d` supports exterior/interior holes automatic generation (into the triangulation itself) via setting bounding edges for a full contrained delauney triangulation approach.  Then again, for my case, could just generate the triangles, and then, check if all 3 vertex indices of the triangles fall within obstacle related range, and if so, skip/mark them out!

 