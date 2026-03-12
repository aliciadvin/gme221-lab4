# GmE 221 – Laboratory Exercise 3

## Overview

---

## How to Run 

---

## Outputs 

---

## Reflection

**Interpreting the Neighborhood Structure**

How does the spatial weights graph represent neighborhood relationships? 
Explain how parcel centroids and connecting lines correspond to nodes and edges in a spatial network.

Change the spatial weights method and rerun the visualization. Compare the following methods:
- contiguity weights
- K-nearest neighbors (KNN)
- distance-based weights
How does the structure of the neighbor graph change?

Modify the parameter of one method.
Examples: increase K in KNN, increase the distance threshold in distance-based weights
What changes do you observe in the connectivity of the spatial graph?

Does increasing K or distance create a denser spatial network?
Explain how this might affect the strength of spatial autocorrelation.

Which spatial weights method do you think best represents the spatial relationships of parcels in your dataset? Justify your answer conceptually.

Why is it important to visualize spatial weights before computing Moran’s I?
What potential analytical mistakes could occur if the neighborhood structure is incorrect?


**Global Spatial Autocorrelation**

What does positive Moran’s I indicate?

Why is the p-value required for interpretation?

What would Moran’s I near zero suggest?

What is the role of the attribute in computing Moran’s I?
Why the choice of attribute (e.g., ass_ass_va vs ass_market) matters.

How the spatial autocorrelation result might change when a different attribute is analyzed.

Why Moran’s I requires both: a spatial weights matrix, and an attribute variable.


**Local Spatial Autocorrelation**

What is the difference between Global Moran’s I and Local Moran’s I?
Explain how each statistic describes spatial autocorrelation at different spatial scales.

How are hotspots and coldspots identified using Local Moran’s I?
Explain how the values of the statistic and the p-value determine whether a parcel belongs to a cluster.

Where do hotspots appear in your dataset?
Describe the spatial location of clusters of high values.
What geographic or urban factors might explain this pattern?

Where do coldspots appear in your dataset?
Are there areas where low values cluster together?
What spatial processes might explain these patterns?

Did you observe any spatial outliers?
A spatial outlier occurs when a parcel has a value very different from its neighbors. Explain how such cases appear in the dataset.

How does changing the spatial weights method affect Local Moran’s I results?
Repeat the analysis using another spatial weights method (e.g., KNN or distance). Do the hotspot locations change?

How does changing the attribute affect the spatial clusters?
Run Local Moran’s I for: ass_ass_va and ass_market
Compare the hotspot patterns.
Why might these attributes produce different spatial clusters?