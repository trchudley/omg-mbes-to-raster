# omg-mbes-to-raster

This Jupyter Notebook converts [Oceans Melting Greenland](https://omg.jpl.nasa.gov/) Multibeam Echo Sounder System (OMG MBES) data, which is delivered as a point cloud in a NetCDF format, into gridded rasters in the form of GeoTiff files.

OMG MBES data can be downloaded from the [Physical Oceanography DAAC](https://podaac.jpl.nasa.gov/dataset/OMG_L2_Bathy_MBES_Gridded).

Requires the [`geocube` package](https://corteva.github.io/geocube) (all other packages should be dependencies of this).
