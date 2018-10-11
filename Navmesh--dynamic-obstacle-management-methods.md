# Dynamic navmesh obstacle management:

## Degenerate dummy nodes

For all methods, nodes marked as `degenerate` (if if exists), (dummy zero-area triangles) to indicate node triangles with all edges being collinear, where portals are originally meant to be added to the list during pathfinding funneling, are only modified in place rather than added ( to pick the smaller portal if available), when traversing through a consecutive series of degenerate nodes. Traversing through such nodes consecutively are costless in all circumstances.  

Only the transition into the last consecutive degenerate node from non-degenerate and the transition out of current degenerate node to non-degenerate, is costed.

## Methods to manage dynamic navmeshes

### Method 1: Local sub-navmesh within original navmesh node triangle + modified pathfinding codes

Local submeshes constrained/referenced within original navmesh node triangle with modified pathfinding codes to traverse into sub navmeshes: Graph pathfinding algorithm checks if there is a sub navmesh reference within current (original) polygon node via `subNodes` property. If so, it will traverse into sub navmesh node from indexOf neighbour of where it came from. ( `subNodes[neighbours.indexOf(fromNeighbour) ]`. An additional `subGraph` reference for referencing all nodes in subGraph is also provided for such a node. 

When traversing within sub navmesh mode,  `fromNeighbour` is never set during traversal. Neighbours of a given sub navmesh node might link back to another original triangle reference from the original navmesh. This is indicated with an `exit`  `>=0` (eg. `{0,1,2}`) to indicate which neighbour/portal index exits out of current sub navmesh back to another original navmesh node reference. Upon exiting to the new node of the original navmesh, (no longer in sub-navmesh mode), it will then check for subNodes for that given node in order to determine if it also needs to transfer to another submesh. After determing this, it will set `fromNeighbour` reference to the current node before traversing into any other sub navmesh (if any), or any neighboring nodes.  Anytime traversal is made while NOT in sub-navmesh mode, `fromNeighbour` is always updated to the current node.

Exiting portal edges from a given submesh node can be identified by having 2 vertices that tallies back to the original original navmesh triangle's vertices. It is important to assosiate such exiting portal edges to the respective neighbours of the original navmesh itself.

### Method 2: Local sub-navmesh within original navmesh node triangle only

Similar to above but doesn't modify original pathfinding codes. Instead, it modifies the navmesh graph neighbour links itself as an additional step. During a frame where obstacles move into place, get a reference of all navmesh triangle nodes that were affected. Re-update their individual (self-contained) sub-mesh triangulations as per normal. 

**Handling created submeshes**

For any navmesh node triangles with newly created sub-meshes (rather than modified) for the given frame, check the neighbour links of the given original navmesh triangle and see if they connect to a submesh or not, and link vice versa between them accordingly [either case of: (submesh node to submesh node) or (submesh node to original  navmesh node)].  To do this, first check for all nodes in the newly created submesh that contain `exit` portal edge index. Unlike the earlier method, such nodes also contain a `exitNeighbour` property to indicate the original navmesh node to exit to, and this is derived from a fix uncached copy of `origNeighbours`(if available, else use `neighbours`) of the given node in relation to `exit` portal edge index. Check the `exitNeighbour` property to identify if it has a submesh or not. If it has a submesh, then go through the submesh and find the matching `exitNeighbour` node that links back to the original navmesh triangle of the current node with the newly created submesh. Link the 2 nodes together via their respective `exit` indices with the `neighbours[exit]` being modified. For the case where no neighboring exit submesh is found, then just link the `exitNeighbour.neighbours[exitNeighbour.neighbours.indexOf(originalNode)]` to the newly created submesh's exit node.

_NOTE:_ Before changes are made to a node's existing `neighbours` array to reference a submesh node within it, ensure the node has a cached reference of `origNeighbours` available. 

**Handling deleted submeshes**

For any navmesh node triangles that no longer have dynamic obstacles affecting it for the given frame, it's sub navmesh reference will be deleted off and thus the original navmesh triangle node restored. First go through all of such navmesh node triangles and nullify their `subMesh` reference.  Then, run through them again and check the neighbour links of the given original navmesh triangle and see if they connect to a submesh or not  and link vice versa between them accordingly [either case of: (original navmesh node to submesh node) or (original navmesh node to original  navmesh node)], using the approach similar to what was described above. 

For (optional) cleanup of `origNeighbours` caches (if found) from nodes with deleted submeshes, a proximity scan is done from nodes with deleted off submeshes.  First,  after resolving all links due to deletions, run through the nodes again and check if all neighboring existing nodes in `neighbours` tally with `origNeighbours`.  If so, the node's `origNeighbours` cache can be deleted. Additionally, run through all `neighbours` of this node and see if the `origNeighbours` caches for each of it's neighbour can be cleared similarly.

**Triangulation, Restoration of Links from Deleted Submeshes, Newly Created Submesh Links**

When it comes to resolving links between either the original navmesh node triangles vs submesh triangles for the given frame, after updating the triangulations for all submeshes (whether modified or newly created), it is recommended to handle submesh removal/original navmesh triangle node restoration first, prior to handling neighbours of newly created sub-navmeshes. So, handle deleted submeshes first before handling newly created submeshes.