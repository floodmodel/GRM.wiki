## Introduction to GRM
The Grid-based Rainfall–Runoff Model (GRM) is a physically based distributed rainfall–runoff model used for simulating rainfall–runoff events. A kinematic wave model is used to analyze overland and channel flow and the Green–Ampt model is used to calculate infiltration. It simulates overland flow, channel flow, subsurface flow, base flow, and controlled flow by stream facilities. The finite volume method is used to discretize governing equations and the Newton–Raphson method is used for nonlinear terms.The development history of the GRM is as follows. 

* The GRM was first developed in 2008. It could simulate overland flow, channel flow, subsurface flow, and controlled flow by stream facilities. The model was developed as HyGIS-GRM, an add-on for Hydro Geographic Information System (HyGIS), and was operated as an extension menu under HyGIS.
* In 2010, the base flow simulation was added. Moreover, a real-time flow analysis module using real-time rainfall data was developed.
* In 2012, a multi-site calibration method for single watersheds was developed. 
* In 2014, infiltration, subsurface flow, and base flow simulation methods were improved and the MW-GRM plug-in that could run on MapWindow GIS (v.4.8.8), an open source GIS, was developed. In addition, an optimization module using a model-independent parameter estimation tool (PEST) was developed. 
* In 2015, the sensitivity of the calculation time step (dt) was improved. Moreover, the real-time flow analysis module was improved to allow simulations of the real-time flow control. A multi-site calibration method that allowed coupled analysis of multiple watershed systems was developed. 
* In 2017, the GRM was separated from GIS and graphic user interfaces (GUIs) and was developed into an independent executable file. In addition, a parallel computation method using .NET and a method that could change the calculation time step (dt) during simulation were developed. 

The GRM is continuously being developed by Korea Institute of Civil Engineering and Building Technology. A stability improvement of the model, addition of functions, and development of modeling softwares are currently in progress.

## GRM GUI
* GRM GUI was developed as integrating the GRM v2016 with GUI, and released as MapWindow 4.8.8 plug-in (MW-GRM).    
* The GRM v2017 is not supported in the MW-GRM.    
* Currently, the GRM GUI for QGIS plug-in for GRM v2017 is in developing.

## Pre and post-processing tools
The GRM uses many topographical and spatial data established based on a DEM, soil and land cover maps,
and rainfall raster file as input data.    
Pre- and post-processing tools provide various functions to make the GRM input files and to process raster files.    
Pre- and post-processing tools consist of Drainage Tools and GRM Tools.

1. GRM Tools    
    GRM Tools include various functions for pre- and post-processing of many input and output files.
* Creating raster data using point data, raster file conversion, raster file clipping and resampling, editing text file, and rainfall data calibration
* Extracting information from raster time series data, making rainfall data using satellite image data, and making soil texture and soil depth data from detailed soil map

2. Drainage Tools    
    (Drainage Tools is currently in developing. It will be provied within the GRM QGIS plug-in GUI.)    
* The watershed, slope, flow direction, flow accumulation, stream network raster files generated in DEM analyses can be created using the Drainge Tools.

## Download
### Latest version
* [GRM2017 beta](https://github.com/floodmodel/GRM/blob/master/GRMv2017_20170803.zip) (uploaded Aug. 03, 2017)    
 The GRM model running on a console window (GRM2017 beta version)    
 Including the GRM2017 model executable file and sample data 

* [GRMv2017 manual in Korean.pdf](https://github.com/floodmodel/GRM/blob/master/GRMv2017_manual_20170803_Korean.pdf) (uploaded Aug. 03, 2017)
* [GRMv2017 manual in English.pdf](https://github.com/floodmodel/GRM/blob/master/GRMv2017_manual_20170803_English.pdf) (uploaded Aug. 03, 2017)

### MW-GRM
* [MWGRMv2016_20170301](https://github.com/floodmodel/GRM/blob/master/MWGRM_20170301.zip) (uploaded June 20, 2017)    
  MapWindow 4.8.8 plug-in for the GRM2016    
  Including the GRM2016 model executable file, MapWindow plug-in files, GRM Tools, and Sample data    
  This had been developed in 2016. And it is managed about not functional upgrade but fixing minor bug. And technical support is not available.    

* [MWGRMv2016 manual in Korean.pdf](https://github.com/floodmodel/GRM/blob/master/MWGRM_GRMv2016_manual_20170305_Korean.pdf) (uploaded June 20, 2017)

### Pre- and post-processing tools
- Current : GRM Tools are included in MW-GRM.
- Future : GRM Tools and Drainage Tools will be provided within QGIS plug-in of GRM