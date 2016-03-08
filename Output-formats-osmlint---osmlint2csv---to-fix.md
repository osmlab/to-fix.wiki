# Proposed output formats osmlint - osmlint2csv - to-fix

#### Node ending near highway 
 **major,minor,footpath**
- [Error detector](https://github.com/osmlab/osmlint/tree/master/validators/nodeEndingNearHighway/map.js)
- [CSV generator](https://github.com/osmlab/osmlint2csv/blob/master/converters/nodeEndingNearHighway/index.js)
- Major roads : motorway,trunk,primary,secondary,tertiary,motorway_link,trunk_link,primary_link,secondary_link,tertiary_link
- Minor roads: unclassified,residential,living_street,service,road
- Path roads: pedestrian,track,footway,path,cycleway,steps
- source : osmlint-nodeEndingNearHighway
- geom type: point

*CSV format file*
```csv
fromway,toway,geom
199194708,37765536,POINT(-0.38148 49.2991184)
5407638,46238248,POINT(17.9339399 53.1898933)
82236176,199194708,POINT(-5.9327014 37.4185042)
```

#### Crossing highways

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
fromway,toway,geom
79678076,233689950,POINT(32.3770194 15.6464969)
175622666,297952355,POINT(-10.6579796 6.2414066)
175622666,261701676,POINT(27.4329149 -11.6817236)
```

#### Overlap highways 

**major-major,major-minor,major-path,minor-minor,minor-path,path-path**
- [Error detector](https://github.com/osmlab/osmlint/blob/master/validators/overlapHighways/map.js)
- [CSV generator](https://github.com/osmlab/osmlint2csv/blob/master/converters/overlapHighways/index.js)
- Major roads : motorway,trunk,primary,secondary,tertiary,motorway_link,trunk_link,primary_link,secondary_link,tertiary_link
- Minor roads: unclassified,residential,living_street,service,road
- Path roads: pedestrian,track,footway,path,cycleway,steps
- source : osmlint-crossinghighways
- geom type: point, multipoint

*CSV format file*
```csv
fromway,toway,geom
79678076,233689950,POINT(32.3770194 15.6464969)
175622666,297952355,POINT(-10.6579796 6.2414066)
175622666,261701676,MULTIPOINT(27.4329149 -11.6817236,-10.6579796 6.2414066)
```
