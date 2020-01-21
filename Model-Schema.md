The Honeybee Model schema is a detailed means of describing building geometry in 3D space. It is designed to be extensible such that properties for various simulation engines can be assigned to this geometry. Schemas have been developed to extend the core Honeybee Model schema for [EnergyPlus](https://energyplus.net/)/[OpenStudio](https://www.openstudio.net/) as well as [Radiance](https://radiance-online.org/). This section will focus on only describing the core Model schema in the absence of any extensions.

Honeybee Models are composed of 5 geometry objects all of which are composed of planar geometry. In order of most coarse/abstract to most fine/detailed, these objects are
* Room
* Face
* Aperture
* Door
* Shade

Some of these objects can be assigned to others in parent/child object relationships as follows:
[![Honeybee Parent-Child Object Relationship](https://user-images.githubusercontent.com/5567574/72765879-9e109a00-3bbc-11ea-91ab-c3eb974182c0.png)](https://user-images.githubusercontent.com/5567574/72765879-9e109a00-3bbc-11ea-91ab-c3eb974182c0.png)

The coarsest object in the Honeybee Model schema is the `Room`, which represents a single closed volume and maps to a zone within energy simulation workflows. `Rooms` are composed of planar `Faces`, representing walls, roofs, and floors. `Faces` can be assigned `Apertures`, which typically represent windows but can also represent light tubes, daylight domes or any opening that admits light into a building. `Faces` can also be assigned `Doors`, which can be opaque or transparent. Lastly, `Shades` can be assigned to any of 3 objects: `Rooms`, `Faces`, `Apertures`. When they are assigned to `Apertures`, `Shades` can represent window sills, mullions, light shelves, louvers, etc.  When they are assigned to `Faces`, they can represent balconies and overhangs. When assigned to `Rooms`, they can represent furniture, interior partitions, etc.

All 5 of these objects can be added to a Honeybee `Model` object each under a respective key as follows:
[![Model geometry object keys](https://user-images.githubusercontent.com/5567574/72766685-ec269d00-3bbe-11ea-850d-a00b5e1cd723.png)](https://user-images.githubusercontent.com/5567574/72766685-ec269d00-3bbe-11ea-850d-a00b5e1cd723.png)

The use of the term "orphaned" denotes objects that lack a parent object. For example, an `Face` under the `orphaned_faces` key lacks a parent `Room`.  All 5 of these keys are optional but note that you cannot have a simulate-able energy model without `rooms` (Radiance models are not governed by this restriction).  Also note that the only keys that are relevant for energy modeling are `rooms` and `orphaned_shades`.

While some models that do not require the parent/child hierarchy can be set up fairly flat, there are a number of advantages to making use of the hierarchy like so:
[![Hierarchical Honeybee Model](https://user-images.githubusercontent.com/5567574/72768158-6b6a9f80-3bc4-11ea-8e4a-656b52b317f0.png)](https://user-images.githubusercontent.com/5567574/72768158-6b6a9f80-3bc4-11ea-8e4a-656b52b317f0.png)
And adding `Shades` closest to the objects they are shading like so:
[![Hierarchical Honeybee Model with Shades](https://user-images.githubusercontent.com/5567574/72768219-9fde5b80-3bc4-11ea-8c60-1037cd8e392b.png)](https://user-images.githubusercontent.com/5567574/72768219-9fde5b80-3bc4-11ea-8c60-1037cd8e392b.png)
