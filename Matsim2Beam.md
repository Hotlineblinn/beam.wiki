# 가장 최소한의 설정으로 변환해보기

* 아래의 단계는 git branch 'v0.7.0_base' HEAD(ce14cc4) 을 체크아웃 받아서 단계별로 커밋된 내용을 확인하면
단계별로 어떤 부분이 수정됐는지 확인할 수 있습니다

![sourcetree](https://user-images.githubusercontent.com/1646591/107394320-18e98180-6b3f-11eb-9276-3032ce794c73.png)

1. 시나리오 디렉토리 생성 (e.g : test/input/blinn)

   하위 디렉토리로 conversion-input, r5 디렉토리 생성

2. MATSim input data 를 conversion-input 디렉토리에 복사
   
   test/input/beamville/beam.conf 파일을 복사해서 blinn.conf 파일로 이름 변경

 - 참고 : [#9b45bce](https://github.com/Hotlineblinn/beam/commit/9b45bce43b200b424c2518e9106c0157a5d86e34)
 
3. blinn.conf 파일과 matsim.conf 파일에서 "beamville" => 을 모두 "blinn" 으로 변경


```
matsim.conversion.scenarioDirectory = “test/input/siouxfalls”
matsim.conversion.populationFile = “Siouxfalls_population.xml” (just the file name, assumed to be under conversion-input)
matsim.conversion.matsimNetworkFile = “Siouxfalls_network_PT.xml” (just the file name, assumed to be under conversion-input)
matsim.conversion.generateVehicles = true (If true – common – the conversion will use the population data to generate default vehicles, one per agent)
matsim.conversion.vehiclesFile = “Siouxfalls_vehicles.xml” (optional, if generateVehicles is false, specify the matsim vehicles file name, assumed to be under conversion-input)
matsim.conversion.defaultHouseholdIncome (an integer to be used for default household incomes of all agents)
matsim.conversion.osmFile = “south-dakota-latest.osm.pbf” (the Open Street Map source data file that should be clipped to the scenario network, assumed to be under conversion-input)
matsim.conversion.shapeConfig.shapeFile (file name shape file package, e.g: for shape file name tz46_d00, there should be following files: tz46_d00.shp, tz46_d00.dbf, tz46_d00.shx)
matsim.conversion.shapeConfig.tazIdFieldName (e.g. “TZ46_D00_I”, the field name of the TAZ ID in the shape file)
beam.spatial.localCRS = “epsg:26914” (the local EPSG CRS used for distance calculations, should be in units of meters and should be the CRS used in the network, population and shape files)
beam.routing.r5.mNetBuilder.toCRS = “epsg:26914” (same as above)
beam.spatial.boundingBoxBuffer = 10000 (meters to pad bounding box around the MATSim network when clipping the OSM network)
The BEAM parameter beam.routing.baseDate has a time zone (e.g. for PST one might use “2016-10-17T00:00:00-07:00”). This time zone must match the time zone in the GTFS data provided to the R5 router. As a default, we provide the latest GTFS data from the City of Sioux Falls (“siouxareametro-sd-us.zip”. downloaded from transitland.org) with a timezone of America/Central. But in general, if you use your own GTFS data for your region, then you may need to change this baseDate parameter to reflect the local time zone there. Look for the “timezone” field in the “agency.txt” data file in the GTFS archive. Finally, the date specified by the baseDate parameter must fall within the schedule of all GTFS archives included in the R5 sub-directory. See the “calendar.txt” data file in the GTFS archive and make sure your baseDate is within the “start_date” and “end_date” fields folder across all GTFS inputs. If this is not the case, you can either change baseDate or you can change the GTFS data, expanding the date ranges… the particular dates chosen are arbitrary and will have no other impact on the simulation results.
```

## Conversion Tool 을 실행

1. 첫번째 방법 (Gradle 이용)
```
Open command line in beam root directory and run the following command, replace [/path/to/conf/file] with the path to your config file: gradlew matsimConversion -PconfPath=[/path/to/conf/file]
```

2. 두번째 방법 (IntelliJ 에서 직접 실행)
 * src/main/scala/beam/utils/matsim_conversion/MatsimConversionTool.scala 파일 오른쪽 클릭 후 Run

![conversion01](https://user-images.githubusercontent.com/1646591/107394311-16872780-6b3f-11eb-8b2e-f0fe33d1b071.png)

 * 한번 실행이 된 다음에 오른쪽 상단의 'MatsimConversionTool' 펼치고 'Edit Configurations...' 클릭

![conversion02](https://user-images.githubusercontent.com/1646591/107394314-17b85480-6b3f-11eb-86e3-d1e3c18e67b3.png)

 * Program arguments 항목에 test/input/blinn/blinn.conf 입력 후 OK

![conversion03](https://user-images.githubusercontent.com/1646591/107394316-17b85480-6b3f-11eb-85a4-74abc698bdf4.png)

 * 실행 버튼으로 실행 후 blinn 디렉토리에 새롭게 생성된 파일 확인(TAZ 생성시 오류가 나지만 나머지는 정상 생성됨)

![conversion04](https://user-images.githubusercontent.com/1646591/107394317-1850eb00-6b3f-11eb-97fd-49a64169f31b.png)

![conversion05](https://user-images.githubusercontent.com/1646591/107394319-1850eb00-6b3f-11eb-80e4-3747b8e6d4e1.png)