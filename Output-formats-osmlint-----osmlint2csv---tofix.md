#### Unconnected major highways
 **major,minor,footpath**
- [Error detector](https://github.com/osmlab/osmlint/tree/master/validators/nodeEndingNearHighway/map.js)
- [CSV generator](https://github.com/osmlab/osmlint2csv/blob/master/converters/nodeEndingNearHighway/index.js)
- Major roads : motorway,trunk,primary,secondary,tertiary,motorway_link,trunk_link,primary_link,secondary_link,tertiary_link
- Minor roads: unclassified,residential,living_street,service,road
- Path roads: pedestrian,track,footway,path,cycleway,steps
- source : osmlint-unconnectedhighways
- geom type: point

*CSV format file*
```csv
fromway,toway,geom
199194708,37765536,POINT(-0.38148 49.2991184)
5407638,46238248,POINT(17.9339399 53.1898933)
82236176,199194708,POINT(-5.9327014 37.4185042)
```

#### Crossing major highways

**major-major,major-minor,major-path,minor-minor,minor-path,path-path**
- [Error detector](https://github.com/osmlab/osmlint/blob/master/validators/crossingHighways/map.js)
- [CSV generator](https://github.com/osmlab/osmlint2csv/blob/master/converters/crossingHighways/index.js)
- Major roads : motorway,trunk,primary,secondary,tertiary,motorway_link,trunk_link,primary_link,secondary_link,tertiary_link
- Minor roads: unclassified,residential,living_street,service,road
- Path roads: pedestrian,track,footway,path,cycleway,steps
- source : osmlint-crossinghighways
- geom type: point

*CSV format file*
```csv
"geom"
"POINT(-76.36533861109056 -2.742174364799334)"
"POINT(-75.04599417787446 -3.8267527969529067)"
"POINT(-81.28538083027053 -4.457068304761583)"
"POINT(-81.28464474320437 -4.457288942690652)"
```

#### Overlap major highways 

**major-major,major-minor,major-path,minor-minor,minor-path,path-path**
- [Error detector](https://github.com/osmlab/osmlint/blob/master/validators/overlapHighways/map.js)
- [CSV generator](https://github.com/osmlab/osmlint2csv/blob/master/converters/overlapHighways/index.js)
- Major roads : motorway,trunk,primary,secondary,tertiary,motorway_link,trunk_link,primary_link,secondary_link,tertiary_link
- Minor roads: unclassified,residential,living_street,service,road
- Path roads: pedestrian,track,footway,path,cycleway,steps
- source : osmlint-overlaphighways 
- geom type: point, multipoint

*CSV format file*
```csv
"geom"
"POINT(-71.95101857185364 -13.3172162819546)"
"MULTIPOINT(-72.07825183868408 -13.325641485213069,-72.07858979701996 -13.325996443965366)"
"POINT(-80.68297684192657 -5.180266488499271)"
"POINT(-80.6819361448288 -5.180619093886534)"
```

#### Islands major highways

 **major,minor,footpath**
- [Error detector](https://github.com/osmlab/osmlint/blob/master/validators/unconnectedHighways/map.js)
- [CSV generator](https://github.com/osmlab/osmlint2csv/blob/master/converters/unconnectedHighways/index.js)
- Major roads : motorway,trunk,primary,secondary,tertiary,motorway_link,trunk_link,primary_link,secondary_link,tertiary_link
- Minor roads: unclassified,residential,living_street,service,road
- Path roads: pedestrian,track,footway,path,cycleway,steps
- source : osmlint-Islandsmajorhighways
- geom type: LineString

*CSV format file*
```csv
"geom"
"LINESTRING (-77.14467644691467 -9.48480495196688,-77.14452087879181 -9.48490019144559)"
"LINESTRING (-75.38918137550354 -10.590885315498937,-75.38448214530945 -10.588565172186122)"
```