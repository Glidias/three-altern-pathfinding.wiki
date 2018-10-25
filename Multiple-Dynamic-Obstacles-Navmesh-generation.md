### Preparation

Among all obstacles being generated within a given region, provide either exact bounding boxes of those points or use fixed/pre-set conservative bounding boxes per obstacle for quick early out checks.

Then, group these obstacles accordingly by individial convex hull IDs , (obstacles that don't intersect with any others), and also concave hull IDs. (obstacles that intersect among others forming a union concave hull group ID each)

### Groups

0: an individual obstacle that doesn't intersect with others (early out AABB doesn't intersect with others, if intersects with others, add to neighbours of obstacle)
Second pass check polygon intersects failed against neighbours in order to confirm it exist as individual obstacles. All individual standlalone obstacles form list of non-intersecting convex obstacles of length of `convexLen`.

If during second pass detected intersection , this will belong to third pass...

third pass (for confirmed intersecting obstacles), these must be combined into a single concave obstacle union group (HOW?) with unique concave set IDs  (among contiguous set of intersecting objects), starting from `convexLen` onwards.

____________

1: A Concave set is a union of intersecting convex obstacles which consist of: 

- **a.** ordered list of points along concave hull 
- **b.** the given triangulation constrained within the concave hull itself

To generate list of ordered points along concave hull from list of convex hulls that are intersecting among each other per group, first get the entire union outline point set as defined: {P} - {Y} + {Z}, where P refers to the initial set of all obstacle corner points,  Y refers to the corner points that lie fully enclosed, and Z refers to the (possible) clip intersection points along obstacle edges with enclosed corner points. After the set is retrieved, sort the points in clockwise/anti-clockwise order using the method described in: https://stackoverflow.com/questions/6989100/sort-points-in-clockwise-order to get the outline shape (wait, does the method work for concave polygons?). But first, how to determine the union outline point set?

### a. Proposed algorithm to determine union point set `{P} - {Y} + {Z}`

For the algorithm to work, also note that all generated sets of points {P}, {Y}, and {Z} must be welded by a certain precision threshold to prevent duplicate points over the same position. (not sure if zero weld threshold could suffice as well?).

Note that i'm not too sure if the methods in this proposed algorithm does work and is 100% foolproof in generating a concave union polygon of their intersecting convex hulls. (I'm just picking this off intuitively from mental/paper visualisation). It's a simple method using some basic dot product in/out checks and line intersection raycasts. Below are the given methods.

{Y} can be determined by checking the inverse of which obstacle point lies completely on or outside (early out) any of the given outward facing planes from any other obstacle. If they happen to lie completely enclosed within all planes of a given obstacle, then that point is "enclosed" and belongs to set Y. Mark such points accordingly as "enclosed".

{Z} can be determined by checking along each related obstacle's edges (of enclosed points `Y`) for the following edge corner point combinations and their respective actions:
- Enclosed `Y` point to non-enclosed `({P}-{Y})` point (or vice versa).
  - Run a raycast from non-enclosed point to enclosed point  against all outward facing edges of other obstacles to add nearest point of intersection to set Z. `({P}-{Y})∩<[Y`
- Enclosed point `Y₁` to enclosed point `Y₂`
  - Run through all obstacles (including self) and check: If both corners lie enclosed within a same obstacle?
     - if Yes, do nothing.
     - else, Run 2 raycasts from both directions against all inward facing edges of all obstacles (including obstacle self due to inward facing edges needed to be checked) and add all exclusively unique points of intersections (that must also NOT exist as fully enclosed under condition Y) `{!Y({Y₁∩]Y₂}⊕{Y₂∩]Y₁})}` to set Z. For the XOR `⊕` (used for handling matching edge intersection cases), if both or a combination of points happen to have the same welded point position from both directions , they will cancel themselves out and will not be added to set Z as well.

Legend:
- `{}` - Set of points satisfying condition (within)
- `⊕` - Exclusive OR (XOR) operator
- `∩[`- From (lhs)...Raycast to...(rhs) to get intersections for outward facing edges 
- `∩]` From (lhs)...Raycast to...(rhs) to get intersections for inward facing edges 
- `∩[]` From (lhs)...Raycast to...(rhs) to get intersections for both edges 
- `∩<`- raycast for nearest point only. `<` indicates nearest modifier
- `∩>`- raycast for furthest point only. `>` indicates furthest modifier
____

### b. Constrained triangulation within concave obstacle hull outline

To generate triangulation of listed outline points of concave hull above, use the delauney triangulation method which also provides a convex hull of the triangulation. Then, mark out all points that happen to be on the generated convex hull of delauney triangulation as "convex". After this, triangles that lie outside the concave hull will be omitted by determining the outlying convex edges, and is  determined intuitively with the following approach:

- For any given triangles whose any exact ===2 points are marked as convex, and their point index difference along the list of points along concave hull happens to be greater than 1, those triangles can be omitted from the concave hull triangle list. (if ===1 point being convex only or all ===3 points are convex, then triangle still is kept.)

________________

### Generating navmesh

Now, form the navmesh's delauney triangulation with both convex set of points and concave set of points with the following conditions to determine concave/convex "holes" respectively:
- If all 3 triangle points happens to have the same obstacle ID and belongs to a concave obstacle (`>=convexLen`), check if triangle  centroid lies outside the given concave set of convex polygons from polygons, and if so, skip node creation at triangle. 
- If all 3 triangle points happens to have the same obstacle ID and belongs to a convex obstacle (`<convexLen`), then node creation can be skipped as well.