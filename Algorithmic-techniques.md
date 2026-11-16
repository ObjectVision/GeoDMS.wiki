*[[Expression]] fast calculations: Algorithmic techniques*

The GeoDMS uses the following algorithmic techniques to keep calculations fast, also on large data sets.

## algorithmic techniques

-   [Sampling](http://en.wikipedia.org/wiki/Sampling_(statistics)) and Scaling: used to speed-up [[Discrete Allocation|Discrete-Allocation]]
-   [[Convolution]] by Fast Fourier Transformation (FFT) for [[potential]] calculations.
    -   A convolution performance comparison between ESRI's ArcGIS (focal sum, 26 hrs) and the GeoDMS (potential, 2 minutes) is done for the GIS performance contest of the [Spatial Analysis dept of the Vrije Universiteit of Amsterdam](https://spinlab.vu.nl/). The contest provided a 1 km world wide grid and a 50 km kernel. 
-   Use of [spatial indices](http://en.wikipedia.org/wiki/Spatial_index#Spatial_index) :
    - [QuadTrees](http://en.wikipedia.org/wiki/Quadtree) in geometric algorithms and
    - [TileGrids](http://en.wikipedia.org/wiki/Grid_(spatial_index)) for visualisation.
-   Development of faster algorithms for specific operations: [[Fisher's Natural Breaks Classification complexity proof]], [[Discrete Allocation|Discrete-Allocation]]