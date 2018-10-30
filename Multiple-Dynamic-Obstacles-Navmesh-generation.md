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

- list of points along  the  concave hull ( doesn't  need to be ordered)

The list of points along concave hull from list of convex obstacle hulls that are intersecting among each other per group, is defined as: {P} - {Y} + {Z}, where P refers to the initial set of all obstacle corner points,  Y refers to the corner points that lie fully enclosed, and Z refers to the (possible) clip intersection points along obstacle edges.

### Proposed algorithm to determine union point set `{P} - {Y} + {Z}`

For the algorithm to work, also note that all generated sets of points {P}, {Y}, and {Z} must be welded by a certain precision threshold to prevent duplicate points over the same position. (not sure if zero weld threshold could suffice as well?).

{Y} can be determined by checking the inverse of which obstacle point lies completely on or outside (early out) any of the given outward facing planes from any other obstacle. If they happen to lie completely enclosed within all planes of a given obstacle, then that point is "enclosed" and belongs to set Y. Mark such points accordingly as "enclosed".

{Z} can be determined by checking along each related obstacle's edges (of enclosed points `Y`) for the following edge corner point combinations and their respective actions:
- Enclosed `Y` point to non-enclosed `({P}-{Y})` point (or vice versa).
  - Run a raycast from non-enclosed point to enclosed point  against all outward facing edges of other obstacles to add nearest point of intersection to set Z. `({P}-{Y})∩<[Y`
- Point `Y₁` to  point `Y₂` Where  both points are enclosed.
  - Run through all obstacles (including self) and check: If both corners lie enclosed within a same obstacle?
     - if Yes, do nothing.
     - else, Run a raycast from any direction against all outward and inward facing edges of all obstacles (including obstacle self due to inward facing edges needed to be checked) and add all exclusively unique points of intersections that do not exist as fully enclosed under condition Y) `{!Y({Y₁∩[]Y₂})}` to set Z. 


Legend:
- `{}` - Set of points satisfying condition (within)
- `∩[`- From (lhs)...Raycast to...(rhs) to get intersections for outward facing edges 
- `∩]` From (lhs)...Raycast to...(rhs) to get intersections for inward facing edges 
- `∩[]` From (lhs)...Raycast to...(rhs) to get intersections for both edges 
- `∩<`- raycast for nearest point only. `<` indicates nearest modifier
- `∩>`- raycast for furthest point only. `>` indicates furthest modifier

___

- Pairwise SAT checks to group intersecting polygons into concave groups.
- If SAT collision detected (note: must check for overlapping, touching doesn't count), add neighbor reference on subject polygon towards target polygon.
- Assign to SAT common incrementing counter ID group (if no ID yet found for either subject polygon or target polygon) to both subject polygon and target polygon. Add Respective shapes to group list.

- For each group:
  - Y = Get List of Added Intersection points among all subject polygons versus their target neighbour(s). Only add such an intersection point if it's doesn't lie fully contained in another neighboring polygon (that isn't target neighbour, if any).
  - Z = For all Points on original convex polygons that lie fully contained in another neighboring polygon (vice versa), and omit them out so that only those points that lie "outside" remain.
  - Add Y + Z together and you've got the point soup of all points that belong to the concave set.


____
________________

### Generating navmesh

Now, form the navmesh's delauney triangulation with both convex set of points and concave set of points with the following conditions to determine concave/convex "holes" respectively:
- If all 3 triangle points happens to have the same obstacle ID and belongs to a concave obstacle (`>=convexLen`), check if triangle  centroid lies inside  the given set of convex obstacle polygons that formed the concave obstacle union, and if so, skip node creation at triangle. 
- If all 3 triangle points happens to have the same obstacle ID and belongs to a convex obstacle (`<convexLen`), then node creation can be skipped as well.