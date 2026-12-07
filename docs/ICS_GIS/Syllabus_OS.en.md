# Open-source edition of the syllabus

The lecture topics of the [GIS Fundamentals syllabus](Syllabus.md) are classic *algorithms and data structures* topics, and none of them needs proprietary software. This page maps every lecture to an **open-source stack** and to the material on this site. Where nothing is written yet, the row says so.

**Core stack:** [QGIS](https://qgis.org/), [PostgreSQL](https://www.postgresql.org/) + [PostGIS](https://postgis.net/), [GDAL/OGR](https://gdal.org/), [GRASS GIS](https://grass.osgeo.org/), [pgRouting](https://pgrouting.org/), and Python (Shapely, rasterio, NumPy, SciPy, NetworkX).

| № | Lecture topic | Open-source tools | Material on this site | Status |
|---|---|---|---|---|
| 1 | Introduction to GIS, applications, data operations | QGIS, QGIS Browser, GeoPackage | [Theory: Topic 1](Theory/Topic_1.md), [Spatial algorithms: intro](Spatial_algorithms/index.md) | Partly |
| 2 | Data modelling, pseudocode, programming | Python, Jupyter, PyQGIS console | [Spatial algorithms: pure-Python code in every page](Spatial_algorithms/index.md) | Partly: needs an intro lab |
| 3 | Databases: spatial data in an RDBMS | PostgreSQL + PostGIS, SpatiaLite, GeoPackage | [Geodatabase theory](Theory/Geodatabase.md) (ArcGIS-based) | To write: PostGIS lab |
| 4 | Vector data structures, topology | GRASS (`v.clean`, topology), PostGIS Topology, QGIS Topology Checker, GDAL/OGR | [Topology lab](Lab/Topology.md) | Partly: needs an open-source version |
| 5 | Vector algorithms for lines | Shapely/GEOS, PostGIS (`ST_Intersects`, `ST_Simplify`) | [Geometric algorithms](Spatial_algorithms/geometry_algorithms.md) (Douglas–Peucker, orientation) | Covered |
| 6 | Vector algorithms for areas | Shapely/GEOS, PostGIS | [Geometric algorithms](Spatial_algorithms/geometry_algorithms.md) (point in polygon, area, hull), [Polygon overlay](Spatial_algorithms/clipping.md) | Covered |
| 7 | Efficiency of algorithms | Python `timeit`, `cProfile`, PostgreSQL `EXPLAIN` | Complexity discussed in each [Spatial algorithms](Spatial_algorithms/index.md) page | To write: Big-O lab |
| 8 | Raster data in databases: arrays, RLE, quadtrees | NumPy, rasterio, GDAL (compression, COG), PostGIS Raster | [Quadtree](Spatial_algorithms/quadtree.md), [Raster theory](Theory/Raster.md) | Partly: RLE lab to write |
| 9 | Raster algorithms | GDAL, rasterio, GRASS `r.*`, QGIS Raster Calculator | [Quadtree](Spatial_algorithms/quadtree.md) | To write |
| 10 | Data structures for surfaces: grid and TIN | SciPy `Delaunay`, GDAL (`gdal_grid`), QGIS TIN interpolation | [TIN and Delaunay](Spatial_algorithms/tin_delaunay.md), [Interpolation](Spatial_algorithms/interpolation.md), [Contours](Spatial_algorithms/contours.md), [Voronoi](Spatial_algorithms/voronoi.md) | Covered |
| 11 | Algorithms for surfaces: slope, aspect, hydrology | GDAL (`gdaldem`), GRASS (`r.slope.aspect`, `r.watershed`), QGIS/SAGA | [Viewshed](Spatial_algorithms/viewshed.md); [DEM & TIN lab](Lab/DEM_TIN.md) and [Hydrological analysis lab](Lab/Hydrological_analysis.md) are ArcGIS-based | Partly: open-source labs to write |
| 12 | Networks and shortest paths | pgRouting, NetworkX, OSMnx, QGIS Network Analysis | [Graphs: Dijkstra and A*](Spatial_algorithms/graph_algorithms.md), [Practice: mini-navigator](Spatial_algorithms/practice.md) | Covered |
| 13 | Efficient data access: trees, space-filling curves, caching | PostGIS GiST/SP-GiST indexes, `rtree`, SciPy `cKDTree`, H3, S2, GeoHash | [Spatial indexes](Spatial_algorithms/spatial_indexes.md), [Grids: Z-order and Hilbert](Spatial_algorithms/grids_hex.md), [S2 and H3](Spatial_algorithms/s2_h3.md), [Tile pyramid](Spatial_algorithms/tiles_xyz.md), [LOD](Spatial_algorithms/lod_frustum.md) | Covered |
| 14 | Heuristics: TSP, location–allocation, metaheuristics | OR-Tools, NetworkX approximation, scikit-learn | [Clustering](Spatial_algorithms/clustering.md) (k-means, DBSCAN) | To write: TSP / location–allocation |
| 15 | A GIS software example, problems and future | QGIS + GRASS + PostGIS architecture; COG, GeoParquet, STAC; GeoAI | [Open documentation](https://osdoc.qgis.ge/) | To write: replaces the ARC-INFO case |

## What is already usable

Lectures **5, 6, 10, 12 and 13** are fully covered by the [Spatial algorithms](Spatial_algorithms/index.md) section: each page has an interactive demo, a pure-Python implementation, the same task with a library, and exercises.

## What to write next

1. **PostGIS lab** (lecture 3): load data with `ogr2ogr`, create a GiST index, run spatial queries.
2. **Raster labs** (8, 9, 11): RLE and quadtree on a NumPy array, slope/aspect with `gdaldem`, flow direction and watershed with GRASS.
3. **Topology in open source** (4): GRASS or PostGIS Topology instead of ArcGIS geodatabase topology.
4. **Complexity lab** (7): measure naive vs indexed line intersection with `timeit`.
5. **Heuristics** (14): TSP with OR-Tools and a simple local-search implementation.
6. **Capstone** (15): a small geospatial app or a GeoAI notebook.
