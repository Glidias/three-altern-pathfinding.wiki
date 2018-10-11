# Dynamic navmesh obstacle management:

## Degenerate dummy nodes

For all methods, nodes marked as `degenerate` (if if exists), (dummy zero-area triangles) to indicate node triangles with all edges being collinear, where portals are originally meant to be added to the list during pathfinding funneling, are only modified in place rather than added ( to pick the smaller portal if available), when traversing through a consecutive series of degenerate nodes. Traversing through such nodes consecutively are costless in all circumstances.  

Only the transition into the last consecutive degenerate node from non-degenerate and the transition out of current degenerate node to non-degenerate, is costed.

## Methods to manage dynamic navmeshes

### Method 1: Local sub-navmesh within original navmesh node triangle + modified pathfinding codes

Local submeshes constrained/referenced within original navmesh node triangle with modified pathfinding codes to traverse into sub navmeshes: Graph pathfinding algorithm checks if there is a sub navmesh reference within current (original) polygon node via `subMesh` property. If so, it will traverse into sub navmesh node from indexOf neighbour of where it came from through the `subMesh.portalNodes` property. ( `subMesh.portalNodes[neighbours.indexOf(fromNeighbour) ]`.

When traversing within subMesh mode,  `fromNeighbour` is never set during traversal. Portal nodes within the subMesh will consist of a neighbour (at the tail end of the local `neighbours` list for the given subMesh node) that would link back to another original triangle node reference from the original navmesh. This is indicated with an `exit`  `>=0` (eg. `{0,1,2}`) to indicate which neighbour/portal index (from the original navmesh triangle holding the subMesh) exits out of current sub navmesh to the other original navmesh node reference. Upon exiting to the new node of the original navmesh, (no longer in sub-navmesh mode), it will then check for subNodes for that given node again in order to determine if it also needs to transfer to another submesh. After determing this, it will set `fromNeighbour` reference to the current node before traversing into any other sub navmesh (if any), or any neighboring nodes from the original navmesh.  Anytime traversal is made while NOT in sub-navmesh mode, `fromNeighbour` is always updated to the current node.

Exiting portal edges from a given submesh node can be identified by having 2 vertices that tallies back to the original original navmesh triangle's vertices. It is important to assosiate such exiting portal edges to the respective neighbours of the original navmesh itself via the generic `exit` index.

### Method 2: Local sub-navmesh within original navmesh node triangle only

Similar to above but doesn't modify original pathfinding codes. Instead, it modifies the navmesh graph neighbour links itself as an additional step. 

During a frame where obstacles move around/into place or gets deleted off from the nodes of the original navmesh, get a reference of all these navmesh triangle nodes that were affected and update their `transformId` to the latest global timestamp. For these affected nodes which still contain obstacles affecting it,  re-update their individual (self-contained) sub-mesh triangulations as per normal for the `subMesh` and update the `subMesh.portalNodes` accordingly to ensure they refer to the correct edged portal nodes.

**The Node structure**

- Node
  - subMesh: SubMesh* 
     - portalNodes: [Node]
  - neighbours: [Node]
  - origNeighbours: [Node]*
  - transformId:Int*
  - obstacles: [Obstacle]*

`*` indicates optional properties that aren't applicable for nodes within subMeshes

**Handling deleted submeshes**

For any navmesh node triangles with no more obstacles for the given frame (ie. all obstacles were deleted for that frame), nullify the `subMesh` reference. (ie. dispose it off). After that, run through all of them again, and go through the the neighbour links of the current navmesh triangle via `origNeighbours`/`neighbours`. Connect the current node to the surrounding original neighbour nodes' assigned subMeshes (if available),  or else to the original neighbour node itself.

Additionally, link the neighbour node back  (vice versa) (of the node itself or the connecting subMesh node)  for any neighbour nodes with a lower `transformId` (ie. wasn't/won't be updated this frame).


**Handling created/updated submeshes**

For any navmesh node triangles with newly created/updated sub-meshes  for the given frame, check the neighbour links of the given original navmesh triangle via `origNeighbours`/`neighbours`. Connect the current sub-mesh portal node links to the surrounding original neighbour nodes' assigned subMeshes (if available),  or else to the original neighbour node itself.

Additionally, link the neighbour node back  (vice versa) (of the node itself or the connecting subMesh node)  for any neighbour nodes with a lower `transformId` (ie. wasn't/won't be updated this frame).

_NOTE:_ Before changes are made to a target node's original navMesh's existing `neighbours` array  to reference a submesh node within it, ensure the node has a cached reference of `origNeighbours` available to act as an unchanging reference to the original neighbour nodes from the original navmesh. 
___

_NOTE 2:_ Actually, `transformId` checks isn't really needed and it's still equally viable (and safe) to link vice versa all the time. (only you get repeated vice versa link assigments), considering the fact that all subMesh creations/updates are done first, then deletions of subMeshes and updating links, than link updates of all new/updated subMeshes.
_____

For (optional) cleanup of `origNeighbours` caches (if found) from nodes with deleted submeshes, a proximity scan is done from nodes with deleted off submeshes after everything is resolved for the given frame. Run through the nodes with deleted subMeshes and check if all neighboring existing nodes in `neighbours` tally with `origNeighbours`.  If so, the node's `origNeighbours` cache can be deleted. Additionally, run through all `neighbours` of this node and see if the `origNeighbours` caches for each of it's neighbour can be cleared similarly.
