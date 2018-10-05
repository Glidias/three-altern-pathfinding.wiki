# Overview

Idea for creating temporary obstacles:  (This idea is something i thought of which works lsightly different from Recast since recast involves rebuilding tiles by re-voxelisation,  and A+ Project for Unity adopts a difference approach with boolean hole cutting per tile, but mine approach is generally a bit similar but geometry triangle-locally focused and doesn't require tiles...though having a bvh tree of triangles to speed up triangle search queries would be good if you need the performance). 

Project start/end points for the edges along given slope/triangular topology of navmesh from given obstacle hovering above. (For sloping surfaces, take note of necessary y=mx+c line formula derivations to determine min/max clamps along x edge direction for the projected blocking edges of obstacle over navmesh surface).

![image](https://user-images.githubusercontent.com/190195/46347113-fa287580-c67c-11e8-8cad-59da7b610348.png)

_(Above) Projected obstacle over topology of navmesh without y=mx+c gradient falloff min/max clamps._

- In general, once you get given set of edge points of obstacle hole projected over bounding triangle node , re-subdivide the node triangle (each one) into a new set of sub-triangles. Some form of delauney triangulation can be used like this: https://travellermap.com/tmp/delaunay.htm to generate triangulation from points as a means of subdividing a given triangle node. But if you have any other ideas to generate a good/better triangulation, do suggest them here. Actually, why not use: https://wanadev.github.io/holes-in ?
- Reconnect the nodes, (neighboring and such) to the newly created sub-triangles, each sub triangle forming a new node within the triangle network of each (old) navmesh triangle..

For realtime navmesh update performance, you'd nee a data structure to maintain connection to old navmesh triangle cache (and how many obstacles are covering over it). If remove/move obstacle,  remove obstacle reference from old navmesh triangle cache, and re-adding it to new set of triangle nodes (create cache upon demand) upon moving. If obstacle list of old triangle cache ends up being empty (ie. all obstacles removed), then old triangle can be restored, then reconnect to neighours accordingly (where neighbours may be subdivided accordginly, refer to navmesh triangle cache if this is so..). If obstacle list of old triangle cache still has obstacles in that list, it needs to re-update it's topology based off the remaining obstacles that are still over that given triangle.
___________

Projected individual convex obstacle region over tri-polygon geometry rules:
-------------------
1. ~~~From a geometric standpoint, any generated node (triangle) whose all 3 vertices belong to blocking obstacle is considered disabled and non-enterable. They are treated as "holes" and such.~~~ (Not necesarily)
2. When iterating through obstacle edges, determine starting 2D raycast direction to ensure it starts from within current tri-polygon in question. However, the actual path  line drawn must still follow the clockwise/anti-clockwise directional convention flow of the given obstacle, and the raycast direction (whether it runs along the conventional obstacle edge line drawin direction or reverse of it for each obstacle line segment) is merely done to ensure raycasting is conventionally done from within each given triangle to get the boundary edge clip (if any). The gradient slope (if any) is projected along the 2D raycast line along the given 3D triangle in question.
3. Clip points while tracing the boundary edge of the hovering obstacle over the navmesh triagnle, happen due to 2 cases. The 1st case is due to gradient falloff in relation to obstacle ceiling proximity clearance. And the other 2nd case is when the obstacle crosses over triangle boundary due to raycast.


![image](https://user-images.githubusercontent.com/190195/46400109-3070fe00-c72c-11e8-84e3-9ec50ed4b44a.png)

![image](https://user-images.githubusercontent.com/190195/46400117-3666df00-c72c-11e8-9ac1-57d3262e9b79.png)

![image](https://user-images.githubusercontent.com/190195/46400124-3961cf80-c72c-11e8-85fb-8bc8fdfad8a4.png)

4. If part of/or an entire edge, of an obstacle, is clipped off away (due to either case), then continue on to next available obstacle edge to be drawn. Simply connect the "last previous reference point" (being marked out) to the current starting draw point if needed to avoid gaps/breakages in the path line. If there is no more "next available obstacle edge" to be drawn, then the algorithm is required to "complete the loop", by reconnecting back a new obstacle line to the very "first reference starting obstacle point".

5. But how to determine the correct "last/first reference point" for the reconnecting process? The  first/last marked out reference point must refer to the point variant of similar clip type. (ie. 1st case match 1st case, 2nd case match 2nd case). Thus, one must keep track of both marked points of both cases (either due to gradient falloff vs clip off due to triangle edge boundary) for the given last/first reference point while tracing over the given triangle surface to ensure the matching one can be chosen for reconnection.

![image](https://user-images.githubusercontent.com/190195/46545907-3c121f80-c8fa-11e8-9e7d-a2f61e9b9a1b.png)

_(Above) eg. Tricky edge case._ For the triangle surface up higher above,  let's say if drawing anticlockwise, there is first reference point being drawn up (from green to yellow), under 1st category  case of gradient clamp.  THe last bottom edge obstacle to be drawn is fully clipped away due to gradient clamp (1st case category). To reconnect from "previous reference point" to "first reference point" for closing the loop, the previous reference point chosen along the purple segment line must be from gradient clamp (1st case category as well), as though the last reference point exists outside the bounds of the given triangle on the given infinite plane, and not from where it was clipped within the boundary edge of the triangle (2nd case category). Also note at the bottom rare case, is an unresolvable/incomplete/degenerate edge where only a single edge manages to be successfully drawn due to very steep step gradient. Such edge cases are ignored and no obstacle hole will be projected for such cases in the event only 1 edge manages to be drawn.

![image](https://user-images.githubusercontent.com/190195/46547544-d07e8100-c8fe-11e8-9bfe-e2875350bf93.png)

But how to handle cases where projected obstacle edge used for carving lies completely outside the bounds of current triangle? In such a case, there's no valid clip point of category case-2.  Maybe the "projected hole" could still exist as though spilling out of the triangle bounds ,  and clipping within triangle bounds should occur later on as a seperate process instead of doing it while drawing/marking out obstacle edges? Is it safe to assume that the last projected clip point for such a case (where the entire obstacle line is clipped away due to being completely outside of triangle bounds), could still be chosen from the closest vertex of the triangle found on the inward normal facing direction of the given obstacle edge in 2D?

6. With all given 3D obstacle points forming a complete hole within the 3 main corner points of each tri-polygon node, form up a triangulation from these points to subdivide the existing tri-polygon node. 
7. Such a triangulation if using the delauney method may produce degenerate connecting triangle nodes (zero-area, or extremely thin triangles ) if the 3D obstalce points are clamped to the edge of the current triangle, therefore running along as if it's an edge itself. If kept, degenerate triangles are assigned absolutely zero cost (their respective nodes are costless), no flow fields, and NO pathed navigation portals are generated for such degenerate nodes during funneling. If found within a degenerate triangle and need a flowfield, always take reference from the neighboring triangle with the closest portal. Alternatively, consider removing degenerate triangles? Not too sure. For a edge-to-edge A star graph, this should be considered seriously since there are no benefits whatsoever with maintaining referneces to such triangles since the edges of the triangles are what's important in costing navigation., but for a centroid based graph, should it be kept for coherancy? Hmm... 

Multiple obstacles over original tri-polygon reference node:
1. Keep track of a list of all obstacles that affect given tri-polygon. (their positions/size,specs, etc.)
2. Anytime an obstacle is moved/removed from within that given tri-polygon, recalculate all obstacle points of all obstacles.
3. To do this, first collect all groups of obstacles that happen to be intersecting against each other in 2D. These obstacles will have to be merged together as a series of outline points. But how should this be formed up? Hmm... Refer to: https://github.com/wanadev/holes-in/blob/master/lib/extruder.js  . Other libraries being used in conjunction with above holes-in, https://github.com/mikolalysenko/cdt2d and https://github.com/junmer/clipper-lib for union merging and subtracting obstacles from main bounding polygon. `cdt2d` is the slowest library though compared to delaunator which is the fastest https://github.com/mapbox/delaunator, but `cdt2d` supports exterior/interior holes automatic generation (into the triangulation itself) via setting bounding edges for a full contrained delauney triangulation approach.
 