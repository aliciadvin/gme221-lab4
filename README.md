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

**Global Autocorrelation**

What does positive Moran’s I indicate?

Why is the p-value required for interpretation?

What would Moran’s I near zero suggest?

What is the role of the attribute in computing Moran’s I?
Why the choice of attribute (e.g., ass_ass_va vs ass_market) matters.

How the spatial autocorrelation result might change when a different attribute is analyzed.

Why Moran’s I requires both: a spatial weights matrix, and an attribute variable.