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
  attributes for the `from` and `to` vertex IDs, columns for a distance cost
  and time cost (encapsulating the strategies exposed in the Processing algorithms),
  and columns for the source fid and source part ID (required for linking the edges
  back to original features for attribute retrieval)
- `network`: a full copy of the original input line network layer, so that we can link
  edges back to their original source data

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

### Network analysis tools

New versions of all the existing network analysis algorithms will be added, for use with precompiled
networks. Eg "Service area (from layer) (precompiled)", "Shortest path (point to layer) (precompiled)", etc.

(The "Validate network" algorithm is excluded here, as it is expected to be executed PRIOR to creating
a compiled network)

These algorithms will all expose a parameter for the input precompiled network, and will not have
any of the network-specific parameters (i.e. those listed above for the "Create precompiled network"
tool). 

On executing one of these algorithms, the `QgsPrecompiledGraphDirector` class will be used to
load the precompiled network to a `QgsGraph`. This graph will then be **directly** manipulated to
add the snapped additional tie points required for the algorithm. Lastly, this `QgsGraph` will be used
to execute the analysis routine for the algorithm.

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



