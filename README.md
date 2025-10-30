# Radius-population-estimation-for-an-demographic-API---AU


Refining Radius-Based Population Estimates Using Building-Derived Population Centers
Employee: Janani V.
Date: 15-Oct-2025
Objective
The aim of this POC was to improve the accuracy of radius-based population estimates, especially for small-radius markets and SA1s at boundaries. The traditional approach counted an SA1’s population only if its geometric centroid fell within the radius market. While sufficient for large radii, this method often misrepresented population for small markets, particularly when SA1s were partially overlapping the radius. To address this, the POC developed two complementary approaches: single weighted centroids per SA1 and cluster-based centroids per SA1, leveraging building footprint and land use data to allocate population more accurately.

Problem:
 The existing method uses SA1 geometric centroids to assign population to a radius market. This approach can misrepresent populations near SA1 boundaries, especially in small-radius scenarios, leading to overestimation or underestimation.
Proposed Solution:
Use residential building footprints to allocate population within each SA1.


Compute population-weighted centroids instead of geometric centroids.


Apply weighted K-means clustering for small-radius, high-resolution population distribution.


Incorporate OSM building tags and landuse data for residential classification and probability assignment.




Data Sources: 
SA1 Geometries & Population:


NSW SA1 boundaries with population counts.
Source: Australian Bureau of Statistics (ABS)
ABS SA1 Boundaries (ASGS 2021) - https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs-edition-3/july-2021
Population data (SA1 level): ABS Census 2021 Data - https://www.abs.gov.au/census/find-census-data

Building Footprints:

	 Each footprint polygon represents a building structure with a high degree of spatial accuracy. These footprints were loaded into GeoDataFrames, ensuring proper alignment with SA1 boundaries. 
Source: Microsoft Global Building Footprints for Australia.
Urls: : : https://minedbuildings.z5.web.core.windows.net/global-buildings/dataset-links.csv
https://github.com/microsoft/GlobalMLBuildingFootprints


OSM Building & Landuse Tags:


OpenStreetMap (OSM) geometries for NSW.


Residential and non-residential classification using building tags and landuse tags.


Refinement fallback for unclassified buildings (both using building and landuse Tags)using XGBoost probability classifier.
OSMnx / OpenStreetMap (Residential Buildings)
Residential building data fetched via OSM API: ox.geometries_from_bbox(north, south, east, west, tags={"building": RES_TAGS})


Source URLs: OpenStreetMap data via API (used through OSMnx Python library)


OpenStreetMap API - https://wiki.openstreetmap.org/wiki/API
OSMnx Library

	OSMnx / OpenStreetMap (Landuse)
Landuse polygons fetched via OSMnx: ox.geometries_from_bbox(tile.bounds[3], tile.bounds[1], tile.bounds[2], tile.bounds[0], tags={"landuse": True})


Source: OpenStreetMap Landuse Tags


OpenStreetMap Landuse Wiki - https://wiki.openstreetmap.org/wiki/Key:landuse
Filtering and Classification
To focus on residential population, building footprints were filtered using:
Classify the building footprint(microsoft )by Building tags - residential
The unclassified buildings by building tags is further classified - Landuse tags
residential tags include house, residential, apartments, detached, semidetached_house,etc,.
Non-residential tags include commercial, industrial, retail, public, farm, school, hospital,  office,etc,.
These tags were used to classify areas for population allocation.
The non - residential builds are removed for the further development
   3. Fallback - For Building footprints with unknown(residuals which is not classified by building and landuse tags), a refinement step was implemented using an XGBoost probability classifier, which predicted the likelihood of a building being residential based on building features and landuse tags. This step ensured that even unclassified footprints could be incorporated into population allocation with high confidence.



Population Allocation Approaches
Single Weighted Centroids per SA1 (Mode B)
For each SA1, a weighted centroid was computed using the filtered residential buildings. The weight for each building was proportional to its estimated residential capacity. The SA1 population was then allocated to this single centroid, effectively placing the entire SA1 population at a population-weighted central point. This approach preserves simplicity and works well for larger radii.
Fractional allocation handled by distributing remaining population to highest-weighted buildings.For multipolygon SA1s, computed weighted centroid per polygon component.Ensuring each centroid is inside the SA1 polygons.



Cluster-Based Centroids per SA1 (Mode C)
To better represent population distribution, especially near SA1 boundaries, a cluster-based approach was used:
Residential building centroids within each SA1 were used as input points.


A K-means clustering algorithm was applied, with the number of clusters determined dynamically using the Kneedle method. This identifies the optimal number of clusters by detecting the “elbow point” in the clustering inertia curve.


Each cluster centroid received a proportion of the SA1 population based on the total building weights within the cluster, distributing population more realistically across the SA1.


This approach captures population concentrations near boundaries and reduces zero estimates in small-radius analysis and provides clustered population points suitable for spatial radius queries.

Pilot Implementation – Sydney
The POC was implemented for Sydney SA1s across multiple radius distances. Both modes were compared:
Mode B (Single Centroid): Provides a simple central population point per SA1. Suitable for large radii but less accurate for small-radius markets.


Mode C (Cluster Centroids): Provides multiple centroids per SA1, capturing population distribution more accurately, especially near edges.


Observations:
The difference increases with buffer radius, showing that single-centroid allocation misses edge populations.


Mode_C produces smoother, more realistic estimates and better reflects population spread within SA1s.
Conclusion:
Mode_C provides a more accurate and realistic population allocation, particularly for small-radius or irregularly shaped areas. Mode_B may be used for rough estimates over large areas, but Mode_C is preferred for precision and reliability.
Conclusion
The Sydney POC demonstrates that significantly improves radius-based population estimation. Mode C centroids outperform single centroids for small-radius areas, while Mode B provides equivalent results for larger radii.
This methodology provides a scalable solution for urban analysis, small-area population estimation, and service coverage planning. Future implementations can extend this approach to other Australian cities, integrating real-time building updates and additional demographic layers for even higher accuracy.
References:

1. Data folder : 
https://drive.google.com/drive/folders/1jwhr-MqjvnybP8RDURCnbk0ETOlQdmIV?usp=drive_link



