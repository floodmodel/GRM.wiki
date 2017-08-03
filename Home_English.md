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
GRM GUI was developed as integrated the GRM v2016 with GUI.    
GRM GUI was released as MapWindow 4.8.8 plug-in (MW-GRM).    
The GRM v2017 is not supported in the MW-GRM.    
Currently, the GRM GUI for QGIS plug-in for GRM v2017 is in developing.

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
* [GRM2017 beta](https://github.com/floodmodel/GRM/blob/master/GRM2017_20170628.zip)( uploaded June 20, 2017 )    
 Console 방식으로 실행되는 GRM 모형(GRM2017 베타 버전)    
 GRM2017 모형 실행 파일, Sample data 포함

* [GRMv2017 manual.pdf](https://github.com/floodmodel/GRM/blob/master/GRMv2017%20manual_20170628.pdf)
* [GRMv2017_환경설정_및_시작_가이드라인_20170630.pdf](https://github.com/floodmodel/GRM/blob/master/GRMv2017_%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95_%EB%B0%8F_%EC%8B%9C%EC%9E%91_%EA%B0%80%EC%9D%B4%EB%93%9C%EB%9D%BC%EC%9D%B8_20170630.pdf)( uploaded June 20, 2017 )
### MW-GRM
* [MWGRM_20170301](https://github.com/floodmodel/GRM/blob/master/MWGRM_20170301.zip) ( uploaded June 20, 2017 )    
  MapWindow 4.8.8 환경에서 실행하기 위한 plug-in    
  GRM2016모형 실행파일, MapWindow plug-in GUI, GRM Tools, Sample data, manual 포함    
  2016년까지 개발된 모형으로 버그 수정 수준에서 유지관리됨    

* [MWGRM 환경설정 및 시작 가이드라인.pdf](https://github.com/floodmodel/GRM/blob/master/MWGRM%20%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95%20%EB%B0%8F%20%EC%8B%9C%EC%9E%91%20%EA%B0%80%EC%9D%B4%EB%93%9C%EB%9D%BC%EC%9D%B8.pdf) ( uploaded June 20, 2017 )

### Pre- and post-processing tools
- 현재 : GRM Tools가 MW-GRM에 포함되어 있음
- 향후 : GRM Tools, Drainage Tools가 QGIS plug-in과 함께 제공 예정