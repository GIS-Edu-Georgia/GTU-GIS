# სილაბუსის ღია კოდის ვერსია

[GIS Fundamentals-ის სილაბუსის](Syllabus.md) ლექციები კლასიკური *ალგორითმებისა და მონაცემთა სტრუქტურების* თემებია და არც ერთს არ სჭირდება კომერციული პროგრამა. ეს გვერდი ყოველ ლექციას აკავშირებს **ღია კოდის ხელსაწყოებთან** და ამ საიტზე არსებულ მასალასთან. სადაც მასალა ჯერ არ არის, ცხრილი ამას პირდაპირ წერს.

**ძირითადი სტეკი:** [QGIS](https://qgis.org/), [PostgreSQL](https://www.postgresql.org/) + [PostGIS](https://postgis.net/), [GDAL/OGR](https://gdal.org/), [GRASS GIS](https://grass.osgeo.org/), [pgRouting](https://pgrouting.org/) და Python (Shapely, rasterio, NumPy, SciPy, NetworkX).

| № | ლექციის თემა | ღია კოდის ხელსაწყოები | მასალა ამ საიტზე | სტატუსი |
|---|---|---|---|---|
| 1 | GIS-ის შესავალი, გამოყენება, მონაცემთა ოპერაციები | QGIS, QGIS Browser, GeoPackage | [თეორია: Topic 1](Theory/Topic_1.md), [სივრცითი ალგორითმები: შესავალი](Spatial_algorithms/index.md) | ნაწილობრივ |
| 2 | მონაცემთა მოდელირება, ფსევდოკოდი, პროგრამირება | Python, Jupyter, PyQGIS კონსოლი | [სივრცითი ალგორითმები: სუფთა Python კოდი ყველა გვერდზე](Spatial_algorithms/index.md) | ნაწილობრივ: საჭიროა შესავალი ლაბი |
| 3 | მონაცემთა ბაზები: სივრცითი მონაცემები RDBMS-ში | PostgreSQL + PostGIS, SpatiaLite, GeoPackage | [გეოდეზიური ბაზების თეორია](Theory/Geodatabase.md) (ArcGIS-ზე) | დასაწერია: PostGIS ლაბი |
| 4 | ვექტორული სტრუქტურები, ტოპოლოგია | GRASS (`v.clean`, ტოპოლოგია), PostGIS Topology, QGIS Topology Checker, GDAL/OGR | [ტოპოლოგიის ლაბი](Lab/Topology.md) | ნაწილობრივ: საჭიროა ღია კოდის ვერსია |
| 5 | ვექტორული ალგორითმები ხაზებისთვის | Shapely/GEOS, PostGIS (`ST_Intersects`, `ST_Simplify`) | [გეომეტრიული ალგორითმები](Spatial_algorithms/geometry_algorithms.md) (Douglas–Peucker, ორიენტაცია) | დაფარულია |
| 6 | ვექტორული ალგორითმები ფართობებისთვის | Shapely/GEOS, PostGIS | [გეომეტრიული ალგორითმები](Spatial_algorithms/geometry_algorithms.md) (წერტილი პოლიგონში, ფართობი, ჭურვი), [პოლიგონების გადაკვეთა](Spatial_algorithms/clipping.md) | დაფარულია |
| 7 | ალგორითმების ეფექტიანობა | Python `timeit`, `cProfile`, PostgreSQL `EXPLAIN` | სირთულე განხილულია თითოეულ [სივრცითი ალგორითმების](Spatial_algorithms/index.md) გვერდზე | დასაწერია: Big-O ლაბი |
| 8 | რასტრი მონაცემთა ბაზებში: მასივი, RLE, quadtree | NumPy, rasterio, GDAL (შეკუმშვა, COG), PostGIS Raster | [Quadtree](Spatial_algorithms/quadtree.md), [რასტრის თეორია](Theory/Raster.md) | ნაწილობრივ: RLE ლაბი დასაწერია |
| 9 | რასტრული ალგორითმები | GDAL, rasterio, GRASS `r.*`, QGIS Raster Calculator | [Quadtree](Spatial_algorithms/quadtree.md) | დასაწერია |
| 10 | ზედაპირების სტრუქტურები: ბადე და TIN | SciPy `Delaunay`, GDAL (`gdal_grid`), QGIS TIN interpolation | [TIN და Delaunay](Spatial_algorithms/tin_delaunay.md), [ინტერპოლაცია](Spatial_algorithms/interpolation.md), [კონტურები](Spatial_algorithms/contours.md), [Voronoi](Spatial_algorithms/voronoi.md) | დაფარულია |
| 11 | ზედაპირების ალგორითმები: დაქანება, ექსპოზიცია, ჰიდროლოგია | GDAL (`gdaldem`), GRASS (`r.slope.aspect`, `r.watershed`), QGIS/SAGA | [ხილვადობა](Spatial_algorithms/viewshed.md); [DEM & TIN ლაბი](Lab/DEM_TIN.md) და [ჰიდროლოგიური ანალიზი](Lab/Hydrological_analysis.md) ArcGIS-ზეა | ნაწილობრივ: ღია კოდის ლაბები დასაწერია |
| 12 | ქსელები და უმოკლესი გზა | pgRouting, NetworkX, OSMnx, QGIS Network Analysis | [გრაფები: Dijkstra და A*](Spatial_algorithms/graph_algorithms.md), [პრაქტიკა: მინი-ნავიგატორი](Spatial_algorithms/practice.md) | დაფარულია |
| 13 | მონაცემებზე ეფექტიანი წვდომა: ხეები, სივრცის შემვსები მრუდები, ქეში | PostGIS GiST/SP-GiST ინდექსები, `rtree`, SciPy `cKDTree`, H3, S2, GeoHash | [სივრცითი ინდექსები](Spatial_algorithms/spatial_indexes.md), [ბადეები: Z-order და Hilbert](Spatial_algorithms/grids_hex.md), [S2 და H3](Spatial_algorithms/s2_h3.md), [ტაილების პირამიდა](Spatial_algorithms/tiles_xyz.md), [LOD](Spatial_algorithms/lod_frustum.md) | დაფარულია |
| 14 | ევრისტიკები: TSP, location–allocation, მეტაევრისტიკები | OR-Tools, NetworkX approximation, scikit-learn | [კლასტერიზაცია](Spatial_algorithms/clustering.md) (k-means, DBSCAN) | დასაწერია: TSP / location–allocation |
| 15 | GIS პროგრამის მაგალითი, პრობლემები და მომავალი | QGIS + GRASS + PostGIS არქიტექტურა; COG, GeoParquet, STAC; GeoAI | [ღია დოკუმენტაცია](https://osdoc.qgis.ge/) | დასაწერია: ARC-INFO-ს მაგალითის ნაცვლად |

## რა არის უკვე გამოსაყენებელი

**5, 6, 10, 12 და 13** ლექციებს სრულად ფარავს [სივრცითი ალგორითმების](Spatial_algorithms/index.md) სექცია: ყოველ გვერდზე არის ინტერაქტიული დემო, სუფთა Python რეალიზაცია, იგივე ამოცანა ბიბლიოთეკით და სავარჯიშოები.

## რა უნდა დაიწეროს შემდეგ

1. **PostGIS ლაბი** (ლექცია 3): მონაცემების ჩატვირთვა `ogr2ogr`-ით, GiST ინდექსის შექმნა, სივრცითი მოთხოვნები.
2. **რასტრის ლაბები** (8, 9, 11): RLE და quadtree NumPy მასივზე, დაქანება და ექსპოზიცია `gdaldem`-ით, ნაკადის მიმართულება და წყალშემკრები GRASS-ით.
3. **ტოპოლოგია ღია კოდში** (4): GRASS ან PostGIS Topology ArcGIS-ის გეოდეზიური ბაზის ტოპოლოგიის ნაცვლად.
4. **სირთულის ლაბი** (7): მარტივი და ინდექსირებული ხაზების გადაკვეთის გაზომვა `timeit`-ით.
5. **ევრისტიკები** (14): TSP OR-Tools-ით და მარტივი ლოკალური ძიების რეალიზაცია.
6. **დასკვნითი პროექტი** (15): პატარა გეოსივრცული აპლიკაცია ან GeoAI notebook.
