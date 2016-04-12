#### Unconnected major highways
 **major,minor,footpath**
- [Error detector](https://github.com/osmlab/osmlint/tree/master/validators/unconnectedHighways)
- [CSV generator](https://github.com/osmlab/osmlint2csv/blob/master/converters/unconnectedHighways)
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

#### Unconnected minor highways
 **major,minor,footpath**
- [Error detector](https://github.com/osmlab/osmlint/tree/master/validators/unconnectedHighways)
- [CSV generator](https://github.com/osmlab/osmlint2csv/blob/master/converters/unconnectedHighways)
- Major roads : motorway,trunk,primary,secondary,tertiary,motorway_link,trunk_link,primary_link,secondary_link,tertiary_link
- Minor roads: unclassified,residential,living_street,service,road
- Path roads: pedestrian,track,footway,path,cycleway,steps
- source : osmlint-point
- geom type: point

*CSV format file*
```csv
way,geom
134560389,POINT(-70.88042406365275 -53.13251738810312)
372763529,POINT(-68.3465931750834 -54.83180476500649)
321933482,POINT(20.958139020949602 65.35181863156544)
321933478,POINT(20.97037425264716 65.350604115794)
392114458,POINT(21.48368066176772 65.34142612407359)
253494016,POINT(21.3641497772187 65.35384360863901)

```

#### Crossing major highways

**major-major,major-minor,major-path,minor-minor,minor-path,path-path**
- [Error detector](https://github.com/osmlab/osmlint/blob/master/validators/crossingHighways)
- [CSV generator](https://github.com/osmlab/osmlint2csv/blob/master/converters/crossingHighways)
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
- [Error detector](https://github.com/osmlab/osmlint/blob/master/validators/overlapHighways)
- [CSV generator](https://github.com/osmlab/osmlint2csv/blob/master/converters/overlapHighways)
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
- [Error detector](https://github.com/osmlab/osmlint/blob/master/validators/unconnectedHighways)
- [CSV generator](https://github.com/osmlab/osmlint2csv/blob/master/converters/unconnectedHighways)
- Major roads : motorway,trunk,primary,secondary,tertiary,motorway_link,trunk_link,primary_link,secondary_link,tertiary_link
- Minor roads: unclassified,residential,living_street,service,road
- Path roads: pedestrian,track,footway,path,cycleway,steps
- source : osmlint-linestring
- geom type: LineString

*CSV format file*
```csv
way,geom
404532456,"LINESTRING(23.767024325206876 60.36835122312263,23.76644496805966 60.36803290572047,23.76606627367437 60.36761810625262,23.765608118847013 60.36712053885148,23.765379628166556 60.366854221544344,23.765243338420987 60.366133836000586,23.76525088213384 60.36596300008932)"
376675876,"LINESTRING(20.14233215712011 60.2213860229063,20.143561782315373 60.22240370453622,20.144763328135014 60.22289390551282,20.145278396084905 60.22329880699081,20.14562163501978 60.22374641149193,20.147921964526176 60.224156713717974,20.14929517172277 60.224241920404495,20.15085739083588 60.224194009881586,20.152230681851506 60.22408740767625,20.153457960113883 60.22417802581663,20.155063094571233 60.224407130002504,20.157037116587162 60.22457762510163,20.158710898831487 60.22449233603814,20.159895261749625 60.2243272101195,20.1602815836668 60.22413540160542,20.160569082945585 60.22366332643503)"
```


#### Tiger Delta

- [Error detector](https://github.com/osmlab/osmlint/tree/tigerdelta/validators/tigerDelta)
- [CSV generator](https://github.com/osmlab/osmlint2csv/blob/master/converters/tigerDelta)
- source : osmlint-linestring
- geom type: LineString

*CSV format file*
```csv
way,geom
0,"LINESTRING(-83.078388 29.306038,-83.077768 29.305561)"
0,"LINESTRING(-83.062971 29.307082,-83.060723 29.308583)"
0,"LINESTRING(-83.07224 29.305594,-83.072235 29.30732,-83.073202 29.307851)"
0,"LINESTRING(-83.077768 29.305561,-83.077412 29.304574,-83.078544 29.303232)"
0,"LINESTRING(-82.983068 29.271861,-82.986764 29.268543,-82.989559 29.263915,-82.9951 29.261566)"
0,"LINESTRING(-82.995513 29.261556,-82.996747 29.261655)"
0,"LINESTRING(-82.99716 29.261687,-83.001285 29.258032,-83.004574 29.256287)"
```