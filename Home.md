Welcome to the beam wiki!

# 작업할 내용
```
-설문조사 데이터 통행 계획 정리하기 -population,xml에 필요한 plan 

```

# 완료된 내용
```
00.apgujeong_test/population/population.xml
00.apgujeong_test/population/populationAttributes.xml
00.apgujeong_test/household/households.xml 
00.apgujeong_test/household/householdAttributes.xml
00.apgujeong_test/r5/physsim-network.xml
00.apgujeong_test/r5/apgu_test.osm
00.apgujeong_test/r5/merged.pbf
00.apgujeong_test/vehicles
---

as of 0224 
- CRS mismatch between OSM.pbf and previous network.xml 

- Convert Osm to Matsim Tool
	- aligning CRS 
	- For network link and nodes 
	- used that to produced link and node.shp file -> through matsim plugin on JOSM
        - network.xml


- Created example agents (household and population.xml) -> population 

- With these network  and population xml- did matsim conversion into beam format
	-produced household attribute, population attribute files and also vehicles, taz centers


- Survey data filtering 
	- Used python to filter out the data info needed
	- Found geocoderxr -> korean address into selected coordinates
 

PENDING
-> Originally thought these files weren't needed but we are now assuming they are needed in order to run the program properly 
R5 = Mapdb file, dat file, taz(traffic analysis zone) file

-> Currently working with tutor on how to produce population.xml with mass data -> Matsim api to produce population.xml
    -> once population.xml generated -> go through matsim conversion to beam format -> then it produces that files that are needed and appropriate for the beam program

-> Population generation that mentioned before was -> based on the existing population data so it is not just random generation

```



# 자료 확인 필요


# 참고
 - [[Matsim2Beam]]

# 일정
 - [[Meetup]]
 

[[matsim_plugin]]
