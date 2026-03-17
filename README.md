# GmE 221 – Laboratory Exercise 4

## Overview
This laboratory performs spatial autocorrelation and cluster detection analysis on parcel attribute data using Python. Parcel geometries are retrieved from PostGIS and converted into centroid representations. Spatial weights matrices are constructed using different neighborhood definitions, including contiguity, k-nearest neighbors, and distance-based methods. Global Moran’s I is computed to evaluate overall spatial autocorrelation in the dataset, while Local Moran’s I is used to identify clusters such as hotspots, coldspots, and spatial outliers. The resulting cluster classifications are exported as GeoJSON for visualization and interpretation in QGIS.

---

## How to Run 
1. Activate the virtual environment 
2. Run `analysis.py` to execute 
3. Load the generated files in QGIS for visualization
---

## Outputs 
- spatial_clusters.geojson

---

## Reflection

**Interpreting the Neighborhood Structure**

The spatial weights graph shows how parcels are connected to their neighbors. Each parcel is represented by a centroid, and these centroids act like nodes in a network. Lines connect the centroids to show which parcels are considered neighbors. These connections are created based on a chosen neighborhood definition such as contiguity, distance threshold, or k-nearest neighbors. This network helps spatial analysis focus on how places influence nearby places.

Because each method uses different rules, the network of neighbors can look different. With contiguity, parcels are connected only if they share a boundary, so the network looks close to the parcel topology. With K-nearest neighbors (KNN), each parcel connects to a fixed number of closest parcels based on distance which means it produces a uniform number of connections per node. With distance weights, parcels connect to any other parcels within a certain distance. 

Changing parameters affects how many connections each parcel has. For example, increasing the number of neighbors in KNN or increasing the distance limit means each parcel will connect to more parcels. This creates more lines in the network. If the values are lowered, there will be fewer connections, and the network becomes more spread out.

Changing the threshold of K or distance also has its effects. Increasing K or the distance creates a denser spatial network because each parcel becomes connected to a larger number of neighbors. But, this doesn’t always make spatial autocorrelation stronger. It may capture broader regional patterns, making the statistic more stable by having more observations, but it can also blur local differences by including farther parcels, which may weaken smaller, nearby patterns.

I think for parcel data, contiguity weights might work best. This is because parcels usually influence the parcels near them. Things like land use, property values, and development are often affected by the parcels right next to them, so using shared boundaries might make sense for representing these relationships.

Ultimately, it is important to visualize spatial weights first to make sure the neighbor connections are correct. If the weights are incorrectly specified such as connecting parcels that are too distant or failing to include important neighbors, the resulting Moran’s I may produce misleading interpretations of spatial autocorrelation. Visualization ensures that the spatial network structure aligns with the expected geographic relationships in the dataset.

**Global Spatial Autocorrelation**

A positive Moran’s I value means that similar values tend to be grouped together in space. Parcels with high values tend to be located near other parcels with high values, while parcels with low values tend to be near other parcels with low values. This shows that the data is not randomly spread out but forms clusters.

To understand whether this clustering is meaningful, we also look at the p-value. The p-value measures the statistical significance of the Moran’s I statistic. It tells us the chance that the pattern we see could happen randomly. If the p-value is very small, it means the clustering probably did not happen by chance, and we can say that a significant spatial pattern exists.

On the other hand, the value of Moran’s I tells us something else. If it is close to zero, it means there is little or no spatial pattern in the data. This means that the parcel values are spread randomly across the area, and the value of one parcel does not seem to be related to the values of nearby parcels.

To measure these patterns, the analysis needs an attribute variable. This attribute is the value assigned to each parcel, such as assessed value or market value. Moran’s I works by comparing the value of each parcel with the average value of its neighbors to see if they are similar or different.

Because of this, changing the attribute variable can change the results. Different attributes may have different spatial patterns and thus different spatial autocorrelation results. For example, assessed values might be based on official property assessments, while market values might reflect economic demand, or neighborhood attractiveness. These differences can lead to different clustering patterns on the map.

For Moran’s I to work, it needs both the attribute values and the spatial relationships between parcels. The attribute provides the variable being analyzed, while the spatial weights matrix defines which parcels are considered neighbors. Without the attribute there would be nothing to compare, and without the neighbor relationships the analysis would not know how locations influence each other.


**Local Spatial Autocorrelation**

Global Moran’s I measures the overall spatial autocorrelation across the whole study area. It tells us whether similar values tend to cluster together or are spread out randomly. On the other hand, Local Moran’s I looks at each parcel individually to find specific places where clusters or unusual patterns happen. This helps us see smaller local patterns that might not be obvious from the global result.

Because Local Moran’s I focuses on individual locations, it can help identify hotspots and coldspots. A hotspot happens when a parcel with a high value is surrounded by other parcels that also have high values. In contrast, a coldspot occurs when a parcel with a low value is surrounded by neighbors with low values. The Local Moran’s I statistic tells us how similar a parcel’s value is compared to the values of the parcels around it, while the p-value tells us if this similarity is significant or just happened by chance.

In the dataset, hotspots are found in the middle and southern parts of the area. Based on the area's landuse, tbe southern part is a commercial industrial zone. This could explain why hotspots appear there or near there, since these areas usually have higher values due to stronger economic activity or better accessibility.

On the other hand, the coldspots in the dataset seem to scattered across the area but most of them are not clustered together. There is one group of coldspots that cluster together in the southeast when distance weight is used with the variable of market value. This might be due to land use patterns—such as residential zones with lower development or areas with less commercial activity. Other limitations such as irregular parcel shapes or lack of direct road access may also be a factor.

However, not all patterns are clusters. Sometimes we find spatial outliers, which are parcels whose values are very different from their neighbors. An example is a low-value parcel being surrounded by high-value parcels or vice versa. These patterns may show because of special zoning, unique land uses, or unusual property features. There is one example in the dataset where one low-value parcel is surrounded by high-value ones. Based on its location in OpenStreetMap, the parcel does not seem to have a direct access to the road and is enclosed by surrounding properties. This limited accessibility may have contributed to its lower valuation compared to its neighbors.

Another factor that can affect these patterns is the spatial weights method, which defines how parcels are considered neighbors. If we change the method, the connections between parcels also change.

Different attributes may produce different spatial clusters because they represent different processes. Assessed values may reflect government valuation policies, while market values may reflect economic demand and accessibility. The hotspot and coldspot patterns may shift depending on which attribute is analyzed.