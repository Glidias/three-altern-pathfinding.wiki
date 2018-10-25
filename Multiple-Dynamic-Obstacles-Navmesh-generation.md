Among all obstacles being generated within a given region, provide either exact bounding boxes of those points or use fixed/pre-set conservative bounding boxes per obstacle...

Then, group these obstacles accordingly by individial convex hull IDs , (obstacles that don't intersect with any others), and also concave hull IDs. (obstacles that intersect among others forming a union concave hull group ID each)

### Groups

0: an individual obstacle that doesn't intersect with others (early out AABB doesn't intersect with others, if intersects with others, add to neighbours of obstacle)
Second pass check polygon intersects failed against neighbours in order to confirm it exist as individual obstacles. All individual standlalone obstacles form list of non-intersecting convex obstacles of length of `convexLen`.

If during second pass detected intersection , this will belong to third pass...

third pass (for confirmed intersecting obstacles), these must be combined into a single concave obstacle union group (HOW?) with unique concave set IDs  (among contiguous set of intersecting objects).

____________

1:A Concave set is a union of intersecting convex obstacles which consist of: 

- ordered list of points along concave hull 
- the given triangulation constrained within the concave hull itself

To generate list of ordered points along concave hull from list of convex hulls that are intersecting among each other per group, first get the entire outline point set by using: {P} - {Y} + {Z}, where P refers to the initial set of all obstacle corner points,  Y refers to the corner points that lie fully enclosed, and Z refers to the clip intersection points along edges from enclosed corner point to a non-enclosed corner point (or vice versa). After the set is retrieved, sort the points in clockwise/anti-clockwise order using the method described in: https://stackoverflow.com/questions/6989100/sort-points-in-clockwise-order  to get the outline shape.

To generate triangulation of listed outline points of concave hull, use the delauney triangulation method which also provides a convex hull of the triangulation. Then, mark out all points that happen to be on the generated convex hull of delauney triangulation as "convex". After this, triangles that lie outside the concave hull will be omitted by determining the outlying convex edges, and is  determined intuitively with the following approach:

- For any given triangles whose any exact ===2 points are marked as convex, and their point index difference along the list of points along concave hull happens to be greater than 1, those triangles can be omitted from the concave hull triangle list. (if ===1 point being convex only or all ===3 points are convex, then triangle still is kept.)

________________

### Generating navmesh

Now, form the navmesh's delauney triangulation with both convex set of points and concave set of points with the following conditions to determine concave/convex "holes" respectively:
- If all 3 triangle points happens to have the same obstacle ID and belongs to a concave obstacle (`>=convexLen`), check if triangle  centroid lies outside the given concave set of convex polygons from polygons, and if so, skip node creation at triangle. 
- If all 3 points of triangle happens to have the same obstacle ID and belongs to a convex obstacle (`<convexLen`), then node creation can be skipped as well.