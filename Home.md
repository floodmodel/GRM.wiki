## Introduction to GRM
GRM(Grid based Rainfall-runoff Model)은 강우-유출 사상을 모의하기 위한 격자 기반의 물리적 분포형 강우-유출 모형이다. 지표면 유출과 하도 유출의 해석을 위해서 운동파 모형을 이용하고 있으며, 침투량 산정은 Green-Ampt 모형을 이용하고 있다. 지표면 유출, 하도 유출, 지표하 유출, 기저 유출을 모의하며, 댐과 저수지와 같은 하천의 유량 조절 시설물에 의한 영향을 모의할 수 있다. 지배방정식의 해석은 유한체적법을 이용하고 있으며, 비선형항에 대해서는 Newton-Raphson 방법을 적용한다.
GRM 모형의 개발 연혁은 다음과 같다.

* GRM 모형은 2008년에 최초로 개발되었다. 지표면 유출, 하도 유출, 지표하 유출, 흐름제어 유량 등을 모의할 수 있었다. 수자원 지리정보시스템인 HyGIS의 add-on인HyGIS-GRM으로   개발되었으며, HyGIS 환경에서 extension 메뉴로 실행되었다.
* 2010년에는 기저유출 모의가 추가되었다. 실시간 강우자료를 이용한 실시간 유출해석 모듈이 개발 되었다.
* 2012년에는 단일 유역에서의 다지점 보정 기법이 개발되었다.
* 2014년에는 침투, 지표하 유출, 기저유출 모의 기법이 개선되었다. 오픈소스 GIS인 MapWindow GIS(v.4.8.8)에서 실행할 수 있는 plug-in인 MW-GRM이 개발되었다. PEST를 이용한 불확실도 해석 모듈이 개발되었다.
* 2015년에는 계산시간 간격(dt)에 대한 민감도가 개선되었다. 실시간 유출해석 모듈에서 실시간 흐름제어(flow control)를 모의할 수 있도록 개선되었다. 다수의 유역시스템을 연계 해석할 수 있는 다지점 보정기법이 개발되었다.
* 2017년에는 GRM 모형을 GIS 및 GUI와 분리하여 독립적인 실행파일로 개발하였다. .NET을 이용한 병렬계산 기법과 계산시간 간격(dt)을 변화시킬 수 있는 기법을 개발하였다.

GRM 모형은 한국건설기술연구원에서 지속적으로 개발되고 있으며, 모형의 안정성 향상, 기능 추가, 모델링 S/W 개발 등이 진행되고 있다.

## GRM GUI
* 2017.3. 현재 GRM GUI는 GRM v2016 모형과 통합된 형태로 개발되었으며,     
MapWindow 4.8.8 plug-in 인 MW-GRM에 포함되어 있다.    
* MW-GRM은 GRM v2017은 지원하지 않는다.    
* 현재 GRM v2017에 대한 QGIS plug-in GUI를 개발 중에 있다.

## Pre and post-processing tools
GRM 모형은 DEM, 토양도 및 토지피복도를 이용해서 생성된 지형 및 공간자료와 강우 래스터 자료 등과 같은 많은 래스터 자료를 이용한다.
Pre- and post-processing tools는 GRM의 입력자료 생성과 래스터 파일 처리를 위한 다양한 기능을 제공한다.
Pre- and post-processing tools는 Drainage Tools와 GRM Tools로 구성된다.

1. GRM Tools    
GRM Tools에서는 다수의 입력파일과 모의결과 파일을 전후처리하기 위한 다양한 도구를 포함하고 있다.
* 점 자료를 이용한 래스터 자료 생성, 래스터 파일의 변환 및 클리핑과 리샘플링, 텍스트 파일 편집, 강우자료의 보정, 래스터 시계열 자료로 부터 다양한 정보 추출 기능, 위성영상을 이용한 강우 자료 생성, 정밀토양도를 이용한 토성 및 토양심 자료 생성 등의 기능을 제공한다.
* MW-GRM의 메뉴로 제공된다.

2. Drainage Tools    
(Drainage Tools는 현재 개발 중이며, 향후 GRM의 QGIS plug-in GUI와 함께 제동될 예정이다.)
* DEM 분석을 통해서 유역, 경사, 흐름방향, 흐름누적수, 하천망 등과 같은 GRM의 입력 지형자료를 생성할 수 있는 GIS 도구이다.

## Download
### Latest version
* [GRM2017 beta](https://github.com/floodmodel/GRM/blob/master/GRMv2017_20170803.zip) ( uploaded Aug. 03, 2017 )    
 Console 방식으로 실행되는 GRM 모형(GRM2017 베타 버전)    
 GRM2017 모형 실행 파일, Sample data 포함

* [GRMv2017 manual in Korean.pdf](https://github.com/floodmodel/GRM/blob/master/GRMv2017_manual_20170803_Korean.pdf) ( uploaded Aug. 03, 2017 )
* [GRMv2017 manual in English.pdf](https://github.com/floodmodel/GRM/blob/master/GRMv2017_manual_20170803_English.pdf) ( uploaded Aug. 03, 2017 )
* [GRMv2017 환경설정 및 시작 가이드라인 20170630.pdf](https://github.com/floodmodel/GRM/blob/master/GRMv2017_%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95_%EB%B0%8F_%EC%8B%9C%EC%9E%91_%EA%B0%80%EC%9D%B4%EB%93%9C%EB%9D%BC%EC%9D%B8_20170630.pdf) ( uploaded June 20, 2017 )
### MW-GRM
* [MWGRMv2016_20170301](https://github.com/floodmodel/GRM/blob/master/MWGRM_20170301.zip) ( uploaded June 20, 2017 )    
  MapWindow 4.8.8 환경에서 실행하기 위한 plug-in    
  GRM2016모형 실행파일, MapWindow plug-in GUI, GRM Tools, Sample data, manual 포함    
  2016년까지 개발된 모형으로 버그 수정 수준에서 유지관리됨    

* [MWGRMv2016 manual in Korean.pdf](https://github.com/floodmodel/GRM/blob/master/MWGRM_GRMv2016_manual_20170305_Korean.pdf) ( uploaded June 20, 2017 )
* [MWGRMv2016 환경설정 및 시작 가이드라인.pdf](https://github.com/floodmodel/GRM/blob/master/MWGRM_GRMv2016_%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95_%EB%B0%8F_%EC%8B%9C%EC%9E%91_%EA%B0%80%EC%9D%B4%EB%93%9C%EB%9D%BC%EC%9D%B8.pdf) ( uploaded June 20, 2017 )

### Pre- and post-processing tools
- 현재 : GRM Tools가 MW-GRM에 포함되어 있음
- 향후 : GRM Tools, Drainage Tools가 QGIS plug-in과 함께 제공 예정