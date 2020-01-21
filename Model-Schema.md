The Honeybee Model schema is a detailed means of describing building geometry in 3D space. It is designed to be extensible such that properties for various simulation engines can be assigned to this geometry. Schemas have been developed to extend the core Honeybee Model schema for [EnergyPlus](https://energyplus.net/)/[OpenStudio](https://www.openstudio.net/) as well as [Radiance](https://radiance-online.org/). This section will focus on only describing the core Model schema in the absence of any extensions.

Honeybee Models are composed of 5 geometry objects all of which are composed of planar geometry. In order of most coarse/abstract to most fine/detailed, these objects are
* Room
* Face
* Aperture
* Door
* Shade

Some of these objects can be assigned to others in parent/child object relationships as follows:
![Honeybee Parent-Child Object Relationship](https://user-images.githubusercontent.com/5567574/72765879-9e109a00-3bbc-11ea-91ab-c3eb974182c0.png)

Note that the coarsest object in the Honeybee Model schema is the `Room`, which represents a single closed volume and maps to a zone within energy simulation workflows. `Rooms` are composed of planar `Faces`, representing walls, roofs, and floors. `Faces` can be assigned `Apertures`, which typically represent windows but can also represent light tubes, daylight domes or any opening that admits light into a building. `Faces` can also be assigned `Doors`, which can be opaque or transparent. Lastly, `Shades` can be assigned to any of 3 objects: `Rooms`, `Faces`, `Apertures`. When they are assigned to `Apertures`, `Shades` can represent window sills, mullions, light shelves, louvers, etc.  When they are assigned to `Faces`, they can represent balconies and overhangs. When assigned to `Rooms`, they can represent furniture, interior partitions, etc.

