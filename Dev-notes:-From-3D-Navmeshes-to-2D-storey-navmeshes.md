## Further split 3D navmesh group graph into 2D storeys:

The purpose of this is to split a 3D navmesh group of potentially overlapping and drastically sloping poly-triangles (in 2D from above) into different "storey islands" (ie. 2D sub-navmeshes linked to the original set of 3D triangles) to allow for easy 2D re-tiling+re-triangulation within the 2D convex/concave region defined by the original set of 3D triangles per island. The main purpose is to subdivide a 3D navmesh group of contiguous 3D triangles into individual groups of triangles that share similar orientation and do not overlap from above (making it easy to convert it to a 2D representation per island). Navmesh re-generation occurs by re-tiling/re-polygonising the existing 2D convex outline shape formed by each storey island into discrete segments, allowing the developer to re-tesesellate each given 2D storey region with the best (and most evenly distributed) tessellation possible and use that primarily to drive navigation.

Costs between newly created nodes in each 2D storey region are typically approximately re-calculated based off mapped distances between given given points of the 2D storey region to the actual 3D raycasted(downwards) position on the 3D navmesh from the original set of 3D  triangles it came from. This will not yield fully accruate costs, but fairly accruate costs assuming the each island of triangles formed do not involve drastic slope changes among the triangles within each island.

Commonly shared edges from one storey island to another, acts as seamless neighbour links from one storey island's node to another storey island's node.

How to create 2D storey islands from navmesh?

- Begin: Start on (typically) lowest altitude node of each navmesh group. Flood fill visit from there until node overlap found. Add Breakpoint to NextList at where given node triangle in 2D overlaps another within the navmesh group. Form 1 island from visited triangles.

- while (NextList.NotEmpty()) : CurrentList = NextList; NextList.empty(); Flood fill from breakpoint nodes if not yet visited for CurrentList . Add breakpoints to NextList() during flood fill in similar fashion until overlap found against triangles over currently visited/not yet visited triangles. Form another island from visited triangles.

- With all storey islands (of 3D triangles) being formed, further split each storey island into more storey islands similarly by flood filling again lowest altitude node per island, but this time, instead of breaking at overlaps which no longer exist, break at edges whose angles exceed a certain threshold . (compare normal vector difference between 2 triangles at given edge to determine if angle at edge exceeds threshold to justify splitting it to another storey island).