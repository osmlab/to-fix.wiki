#### Unconnected major highways
 **major,minor,footpath**
- [Error detector](https://github.com/osmlab/osmlint/tree/master/validators/nodeEndingNearHighway/map.js)
- [CSV generator](https://github.com/osmlab/osmlint2csv/blob/master/converters/nodeEndingNearHighway/index.js)
- Major roads : motorway,trunk,primary,secondary,tertiary,motorway_link,trunk_link,primary_link,secondary_link,tertiary_link
- Minor roads: unclassified,residential,living_street,service,road
- Path roads: pedestrian,track,footway,path,cycleway,steps
- source : osmlint-point
- geom type: point

*CSV format file*
```csv
way,geom
250831041,POINT(26.921523241326213 60.50808791022561)
404532456,POINT(23.76525088213384 60.36596300008932)
60963424,POINT(11.105733951553702 59.582818922061364)
320644928,POINT(18.08886126615107 59.49743633890483)

```

#### Crossing major highways

**major-major,major-minor,major-path,minor-minor,minor-path,path-path**
- [Error detector](https://github.com/osmlab/osmlint/blob/master/validators/crossingHighways/map.js)
- [CSV generator](https://github.com/osmlab/osmlint2csv/blob/master/converters/crossingHighways/index.js)
- Major roads : motorway,trunk,primary,secondary,tertiary,motorway_link,trunk_link,primary_link,secondary_link,tertiary_link
- Minor roads: unclassified,residential,living_street,service,road
- Path roads: pedestrian,track,footway,path,cycleway,steps
- source : osmlint-point
- geom type: point

*CSV format file*
```csv
way,geom
73043418,POINT(47.49666970988123 64.83325889675513)
38288556,POINT(-22.12596812848433 64.02385313374712)
38288556,POINT(-22.12563276933215 64.02366202556537)
24352091,POINT(-22.207881731742486 64.00676971921467)
24352091,POINT(-22.20769688923596 64.00660084744975)
```

#### Overlap major highways 

**major-major,major-minor,major-path,minor-minor,minor-path,path-path**
- [Error detector](https://github.com/osmlab/osmlint/blob/master/validators/overlapHighways/map.js)
- [CSV generator](https://github.com/osmlab/osmlint2csv/blob/master/converters/overlapHighways/index.js)
- Major roads : motorway,trunk,primary,secondary,tertiary,motorway_link,trunk_link,primary_link,secondary_link,tertiary_link
- Minor roads: unclassified,residential,living_street,service,road
- Path roads: pedestrian,track,footway,path,cycleway,steps
- source : osmlint-multipoint
- geom type: point, multipoint

*CSV format file*
```csv
way,geom
376544367,"MULTIPOINT(28.73947212472558 65.32997342656455,28.73966214247048 65.3301592332185)"
379816928,"MULTIPOINT(11.485787127166986 64.81421351735636,11.483717132359743 64.81212462504621,11.48345218040049 64.81174703049203,11.48346676491201 64.81155725022032)"
```

#### Islands major highways

 **major,minor,footpath**
- [Error detector](https://github.com/osmlab/osmlint/blob/master/validators/unconnectedHighways/map.js)
- [CSV generator](https://github.com/osmlab/osmlint2csv/blob/master/converters/unconnectedHighways/index.js)
- Major roads : motorway,trunk,primary,secondary,tertiary,motorway_link,trunk_link,primary_link,secondary_link,tertiary_link
- Minor roads: unclassified,residential,living_street,service,road
- Path roads: pedestrian,track,footway,path,cycleway,steps
- source : osmlint-linestring
- geom type: LineString

*CSV format file*
```csv
"geom"
"LINESTRING (-77.14467644691467 -9.48480495196688,-77.14452087879181 -9.48490019144559)"
"LINESTRING (-75.38918137550354 -10.590885315498937,-75.38448214530945 -10.588565172186122)"
```