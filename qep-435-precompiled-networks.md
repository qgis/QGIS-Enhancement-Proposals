# QGIS Enhancement 435: Precompiled networks

## Summary

The QGIS Processing toolbox includes tools which allow users to perform network analysis,
such as finding the shortest paths between points or creation of service area.

While these tools work, the implementation is very inefficient. The algorithms were
designed to operate in a ad-hoc, one-by-one approach. Accordingly, they always
start by noding and building the full graph representation of the input network layer.
This step can take a significant amount of time for large networks. After the algorithm
completes, the noded graph representation is immediately discarded. It then has to
be completely rebuild as soon as the algorithm is re-executed.

This impacts both step-by-step analysis (where the network analysis tools are executed
one-by-one through the Processing toolbox), and execution of models where the same
network layer is used for multiple network analysis steps.

This proposal describes introduction of "precompiled networks" to QGIS, where the noding
and network building step can be separated from the analysis step, allowing the results
from the network building to be used multiple times without re-incurring this cost each
time.

## Proposed Implementation Plan

### 1. Database structure

From a high-level viewpoint, the pre-compiled networks work by materializing the
(currently in-memory only) QgsGraph structure into a disk-based format. The GeoPackage
format has been selected for this format, as it is an open, standards based format,
which allows for multiple vector layers to be stored into a single file.

A pre-compiled network graph GeoPackage will have a fixed, QGIS specific schema, and
permits storage of a single network graph only.

The Geopackage will contain the following tables:

- `metadata`: Stores some high-level information about the network, such as the
  QGIS version it was created in, the authoring information (datetime), and settings
  relating to how the network was built (such as the distance/speed settings)
- `vertices`: a point layer representation of the `QgsGraphVertex` class, with
  attributes for the vertex ID
- `edges`: a line representation of the `QgsGraphEdge` class, with
  attributes for the `source` and `target` vertex IDs, columns for a distance cost
  and time cost (encapsulating the strategies exposed in the Processing algorithms),
  and columns for the source fid and source part ID (required for linking the edges
  back to original features for attribute retrieval). This will be a line geometry table,
  where the geometry corresponds to the actual line geometry of the edge. 
- `network`: a full copy of the original input line network layer, so that we can link
  edges back to their original source data

Future QGIS versions will always be able to read older precompiled graphs, but not
(necessarily) the inverse. The network metadata table will be used to track the QGIS version
which created the network, so future QGIS releases could potentially have special
handling in place for older database formats.

### 2. `QgsPrecompiledGraphUtils`

This new utility class will be used to materialize an existing `QgsGraph` object to
a GeoPackage database, using the schema described above.

It will be responsible for creating the initial GeoPackage schema, and for materializing
the QgsGraph objects to their corresponding tables in the GeoPackage.

The existing `QgsVectorLayerDirector` class will be used to create the QgsGraph which is
being materialized, and remains responsible for all the costly network noding and line-to-graph
logic. (This logic will all remain unchanged, we are only interested in the final `QgsGraph`
which this class creates).

### 3. `QgsPrecompiledGraphDirector`

This new class will implement the `QgsGraphDirector` interface. It will accept a file
path to a precompiled network GeoPackage, having previously been created using the
methods from the `QgsPrecompiledGraphUtils` class.

Internally, this class will directly load the tables from the GeoPackage, and recreate
a `QgsGraph` representation of them.

This load should be very fast, as we are only reading rows directly from the GeoPackage and
creating the corresponding edges and vertices in the `QgsGraph`. No spatial operations, noding,
or graph logic is required.

## Processing Algorithms

### "Create precompiled network"

A new Processing algorithm will be created for "Create precompiled network". This algorithm will expose
a subset of the parameters that the existing network analysis algorithms have, specifically the
parameters which directly impact the network creation. These are:

- `Vector layer representing network`: the input line layer
- `Direction field` (optional)
- `Value for forward direction` (optional)
- `Value for backward direction` (optional)
- `Value for both directions` (optional)
- `Default direction`
- `Speed field` (optional)
- `Default speed`
- `Topology tolerance`

The algorithm will output a GeoPackage containing the precompiled network, populated with corresponding
metadata describing how the network was compiled.

Additionally, an option will be added to the existing "Validate network" algorithm to export the results
as a precompiled network (since this algorithm already does the work of noding and building a network
as part of the validation)

### Network analysis tools

New versions of all the existing network analysis algorithms will be added, for use with existing networks.
Eg "Service area (from layer) (existing network)", "Shortest path (point to layer) (existing network)", etc.

(The "Validate network" algorithm is excluded here, as it is expected to be executed PRIOR to creating
a compiled network).

A new parameter type will be introduced for `QgsProcessingParameterNetworkSource`, which will be used
in the new algorithms for specifying the source network. An accompanying widget wrapper will be introduced
for this parameter type, initially allowing for selection of a precompiled network GeoPackage.

These algorithms will not have any of the network-specific parameters (i.e. those listed above
for the "Create precompiled network" tool). 

While initially the `QgsProcessingParameterNetworkSource` will permit selection of precompiled
network GeoPackages only, it is possible that this could be extended in future to allow selection
of other existing networks. For instance, pgrouting tables or other topological data sources. At this
stage the widget wrapper would be extended to permit selection of these sources, and the internals
of the algorithms adjusted to account for different methods of building `QgsGraph`s from the selected
source. This is all considered out-of-scope for the current project, but by hiding the details of
loading existing networks to QgsGraph inside the private internals of the algorithm we will not
run into stable API compatiblity issues if/when this work gets funded in future. (It is important
to note that the algorithms will always use QgsGraph and the existing QgsGraphAnalyzer class for
the actual algorithm logic, and eg would NOT rely on pgrouting routing functions.)

On executing one of these algorithms, the `QgsPrecompiledGraphDirector` class will be used to
load the precompiled network to a `QgsGraph`. This graph will then be **directly** manipulated to
add the snapped additional tie points required for the algorithm. Lastly, this `QgsGraph` will be used
to execute the analysis routine for the algorithm.

## Relation to topology formats

While out of scope for this project, it is desirable that in future a generic `QgsTopologyLayer` layer
type be introduced which specialises in exposing topological data formats for display, analysis and
editing in QGIS. (Eg GRASS datasets, topojson, PostGIS topology tables,...).

When this support is added to QGIS, the `QgsProcessingParameterNetworkSource` could gain direct
support for loading existing networks directly from `QgsTopologyLayer` sources.

## Risks

While it uses a standard format (GeoPackage) for storage, the precompiled network is a QGIS specific
schema and cannot be used by other tools.

Since the precompiled networks are a standalone copy of the network, it is the user's responsibility
to rebuild the precompiled network as required whenever their source network data changes.

## Performance Implications

None, this proposal is designed to improve performance.

## Backwards Compatibility

N/A

## Sponsor

City of Canning



