[DEPRECATED] Hard-coded CSV formats have been replaced with GeoJSONs.

#### Broken polygons

- Link : http://osmlab.github.io/to-fix/#/task/nonclosedways
- Source : keepright

*CSV format file*
```csv
object_type,object_id,st_astext
way,51446110,POINT(-94.4176451 43.3273692)
way,187403368,POINT(32.9369086 2.1997495)
way,220866128,POINT(-68.5 49.647521)
way,223982938,POINT(18.4823301 59.6732909)
way,109819283,POINT(-83.1888421 40.0485764)
```

#### Highway intersects footpath

- link: http://osmlab.github.io/to-fix/#/task/highwayfootpath
- source : keepright

*CSV format file*
```csv
object_type,object_id,st_astext
way,37765536,POINT(-0.38148 49.2991184)
way,46238248,POINT(17.9339399 53.1898933)
way,199194708,POINT(-5.9327014 37.4185042)
way,5407638,POINT(23.7295007 61.4705383)
way,82236176,POINT(25.7809447 62.2479469)
```

#### Highway intersects highway

- Link : http://osmlab.github.io/to-fix/#/task/highwayhighway
- Source : keepright

*CSV format file*
```csv
object_type,object_id,st_astext
way,233689950,POINT(32.3770194 15.6464969)
way,297952355,POINT(-10.6579796 6.2414066)
way,261701676,POINT(27.4329149 -11.6817236)
way,175622666,POINT(26.7197053 -29.2822616)
way,79678076,POINT(34.9164658 32.2588204)
```

#### Highway intersects water

- Link : http://osmlab.github.io/to-fix/#/task/highwayriverbank
- Source : keepright

*CSV format file*
```csv
object_type,object_id,st_astext
way,45980560,POINT(-89.536546 43.0595266)
way,18287597,POINT(-92.9712474 45.0264444)
way,11102357,POINT(-81.724 29.2257666)
way,11495656,POINT(-69.7551706 44.832638)
way,8067840,POINT(10.3505554 51.7448162)
```

#### Impossible one-ways

- Link : http://osmlab.github.io/to-fix/#/task/deadendoneway
- Source : keepright

*CSV format file*
```csv
object_type,object_id,st_astext
way,240575520,POINT(-104.3656973 37.5257579)
way,229276949,POINT(132.5374656 47.6390661)
way,73697162,POINT(-120.2284417 49.6256728)
way,238738101,POINT(88.4819302 22.6225547)
way,239525865,POINT(-48.3371092 -10.1610677)

```

#### Loopings

- Link : http://osmlab.github.io/to-fix/#/task/loopings
- Source : keepright

*CSV format file*
```csv
object_type,object_id,st_astext
way,293496247,POINT(44.4901303 40.3177463)
way,293497190,POINT(44.4811677 40.3104324)
way,290101479,POINT(30.812416 49.5529734)
way,288552535,POINT(30.9744526 49.488725)
way,297755863,POINT(4.8369505 52.2825086)
```

#### Misspelled tags

- Link : http://osmlab.github.io/to-fix/#/task/mispelledtags
- Source : keepright

*CSV format file*
```csv
object_type,object_id,st_astext
way,3070408813,POINT(-5.5718552 42.5975661)
way,948707999,POINT(1.6973779 41.2838605)
way,126861082,POINT(-82.227318 29.100744)
way,22983249,POINT(10.3537617 52.0239978)
way,3499718,POINT(135.6944807 51.6775305)

```

#### Mixed layers
- Link : http://osmlab.github.io/to-fix/#/task/mixedlayer
- Source : keepright

*CSV format file*
```csv
object_type,object_id,st_astext
way,2197671799,POINT(2.3143183 48.8200479)
way,261025060,POINT(-3.5927153 40.0386458)
way,2037931595,POINT(117.2100929 39.1234729)
way,853423093,POINT(68.3639054 25.3928495)
way,3100840870,POINT(-96.7467129 32.993614)
```

#### Small components
- Link : http://osmlab.github.io/to-fix/#/task/smallcomponents
- Source : components

*CSV format file*
```csv
nothing,geom
1,LINESTRING (131.29269409179688 32.203975677490234, 131.29249572753906 32.20405578613281)
1,LINESTRING (143.3214111328125 42.19002914428711, 143.3214569091797 42.19027328491211)
1,LINESTRING (141.29591369628906 42.998023986816406, 141.2950439453125 42.998077392578125)
1,LINESTRING (136.9559326171875 35.084144592285156, 136.95582580566406 35.084228515625)
1,LINESTRING (140.04212951660156 35.20893478393555, 140.0420379638672 35.2089958190918)
```

#### Strange layer
- Link : http://osmlab.github.io/to-fix/#/task/strangelayer
- Source : keepright

*CSV format file*
```csv
object_type,object_id,st_astext
way,52877024,POINT(11.2226594 45.7454701)
way,89984159,POINT(37.6412547 55.8203326)
way,185394492,POINT(-76.5488417 3.4149644)
way,39179112,POINT(16.2469268 43.5278902)
way,239955743,POINT(130.4861771 31.547425)
```

#### Tiger delta
- Link : http://osmlab.github.io/to-fix/#/task/tigerdelta
- Source : tigerdelta

*CSV format file*
```csv
geom
MULTILINESTRING ((-95.203228 29.602341, -95.203320 29.602339), (-95.204084 29.602178, -95.204151 29.602118))
LINESTRING (-84.326498 30.433289, -84.326425 30.433291, -84.326291 30.433300, -84.326254 30.433291, -84.326184 30.433254, -84.326173 30.433212)
MULTILINESTRING ((-82.076731 33.463405, -82.076690 33.463293, -82.076640 33.463191), (-82.076409 33.462852, -82.075832 33.462022, -82.075794 33.461914, -82.075784 33.461762, -82.075794 33.461673, -82.075806 33.461624))
LINESTRING (-95.516942 29.898657, -95.516794 29.898685, -95.516832 29.899252, -95.517164 29.899182)
LINESTRING (-111.629487 33.413708, -111.629913 33.413102)
```

#### Unconnected highways
- Link : http://osmlab.github.io/to-fix/#/task/unconnectedhighways
- Source : OSM Inspector

*CSV format file*
```csv
X,Y,rank,problem_id,way_id,node_id,highwaykey,distance,iso_a2
-46.374071,-23.942633,9,4377,367449646,2317132575,9,,BR
134.754555,-29.012337,9,3065,339140642,3463285983,9,,AU
133.64808,34.757207,9,4771,196609495,2069247852,9,,JP
35.407495,-8.289238,11,3509,369790076,3735456170,11,,TZ
70.445851,34.368846,9,2406,131284881,1445198271,9,,AF
96.911455,3.642559,20,11633,344687402,3514358400,10,ID
-67.495066,-45.794874,5,2165,257516652,3711263032,5,,AR
```

#### Unconnected major
- Link : http://osmlab.github.io/to-fix/#/task/unconnectedmajor
- Source : unconnected
- Error detector: [osmlint](https://github.com/osmlab/osmlint)-nodeEndingNearHighway(major)
- CSV generator : [osmlint2csv](https://github.com/osmlab/osmlint2csv)

*CSV format file*
```csv
way_id,st_astext
211099533,POINT(24.736281037330627 64.83563525225401)
26989622,POINT(-21.818155646324158 64.11654398555541)
80869425,POINT(7.5436002016067505 62.61698690105061)
105620564,POINT(-114.05225336551666 62.57747408423663)
261017176,POINT(10.551729798316956 62.122580158436335)
```

#### Unconnected minor
- Link : http://osmlab.github.io/to-fix/#/task/unconnectedminor
- Source : unconnected
- Error detector: [osmlint](https://github.com/osmlab/osmlint)-nodeEndingNearHighway(minor)
- CSV generator : [osmlint2csv](https://github.com/osmlab/osmlint2csv)

*CSV format file*
```csv
way_id,st_astext
387660631,POINT(45.17776072025299 65.29230857406861)
48322133,POINT(-20.200000405311584 65.22429149050328)
39227077,POINT(21.410486698150635 65.32645635703676)
173906449,POINT(77.72019267082214 65.26118547824714)
23651442,POINT(28.506930470466614 65.08251273593774)
359746662,POINT(11.697408556938171 65.06533271640376)
```

#### Unconnected path
- Link : http://osmlab.github.io/to-fix/#/task/unconnectedpaths
- Source : unconnected
- Error detector: [osmlint](https://github.com/osmlab/osmlint)-nodeEndingNearHighway(path)
- CSV generator : [osmlint2csv](https://github.com/osmlab/osmlint2csv)

*CSV format file*
```csv
way_id,st_astext
177858832,POINT(-21.801016330718994 65.24282692029055)
250875541,POINT(-14.010041356086731 65.26123037650376)
154078376,POINT(21.526899933815002 65.2040940311496)
253395168,POINT(21.370559334754944 65.30969386841619)
290527990,POINT(18.008217215538025 65.26458181576066)
```

#### USA overlapping buildings
- Link : http://osmlab.github.io/to-fix/#/task/usabuildingoverlaps
- Source : nycbuildings

*CSV format file*
```cv
lat,lon,elems
38.1190446,-85.8597017,way334059000_way333995070
35.3071537,-78.6076967,way311857213_way311857225
35.3532724,-119.028553,way59597617_way59596229
38.9252619,-77.0238803,way298636253_way298636243
35.3602106,-119.0322255,way190753617_way60055719
```

#### Disconnected Nepal
- Link : http://osmlab.github.io/to-fix/#/task/disconnectednepal 
- Source : unconnected

*CSV format file*
```csv
unconnected_way,unconnected_type,unconnected_distance_feet,possible_link,geometry
310898425, tertiary, 5.2055656957, 232846768, POINT(80.28276443481445 29.552107541000268)
342584481, residential, 14.0268371916, 340778792, POINT(84.96524423360825 27.457944706139614)
38605243, primary, 0.3303929578, 126552258, POINT(85.44778436422348 27.673521037925426)
341771592, residential, 1.6415611764, 341809049, POINT(84.48614537715912 28.050517229720953)
288615457, residential, 22.9086344209, 342245702, POINT(87.29521214962006 26.804551738797244)
```

#### Kinks
- Link : http://osmlab.github.io/to-fix/#/task/impossibleangle 
- Source : keepright

*CSV format file*
```csv
object_type,object_id,st_astext
way,294287665,POINT(87.0852086 27.0550023)
way,27247244,POINT(71.8020297 35.3504953)
way,9181829,POINT(-70.405761 41.711127)
way,31822650,POINT(73.693248 24.5802099)
way,31939060,POINT(-113.7984199 52.2915743)
```

#### krakatoa
- Link : http://osmlab.github.io/to-fix/#/task/rk 
- Source : krakatoa

*CSV format file*
```csv
"geom"
"POINT(-90.0769472122 42.9323274399)"
"MULTIPOINT(-113.719439507 37.3282972691,-113.719439507 37.3283655194,-113.719439507 37.3284337697,-113.719439507 37.3285020199,-113.719439507 37.32857027,-113.719439507 37.32863852,-113.719439507 37.32870677)"
"POINT(-87.8716135025 43.0750009306)"
"MULTIPOINT(-117.249655724 34.4671154573,-117.250599861 34.4671154573)"
"POINT(-81.1732149124 41.6490258721)"
```


#### NYC Building Overlaps
- Link : http://osmlab.github.io/to-fix/#/task/nycbuildingoverlaps
- Source : nycbuildings

*CSV format file*
```csv
lat,lon,elems
40.6017241,-73.976196,way241861236_way241861220
41.7360501,-74.1550468,way305003802_way233578522
41.1415637,-73.7799657,way330520530_way307663508
40.6780789,-73.987581,way241860654_way241860682
40.7483206,-73.9168821,way241832088_way241831638
40.6533752,-73.9629713,way241817252_way241817245
```

#### Strava
- Link : http://osmlab.github.io/to-fix/#/task/strava
- Source : strava

*CSV format file*
```csv
geom
POINT(-116.00828277272728 44.834854848801335)
POINT(-91.60978216666668 41.686346114090114)
POINT(-113.38258135294117 37.164375323586555)
POINT(-73.64406286363636 45.597054319912495)
POINT(-117.75321328125001 33.64906384439684)
```

#### Unconnected Japan
- Link : http://osmlab.github.io/to-fix/#/task/strava
- Source : unconnected

*CSV format file*
```csv
X,Y,rank,problem_id,way_id,node_id,highwaykey,distance,iso_a2
140.083999,35.624822,50,3999,179669107,3265021443,10,5,JP
141.163266,38.692743,55,5536,208970728,2190947172,11,5,JP
139.511601,38.101008,45,1288,108428116,1244069339,9,5,JP
140.970937,42.372963,9,6141,226173359,3697994399,9,1,JP
140.003273,37.556583,45,7094,244023922,2513782416,9,5,JP
138.996428,37.819717,55,6173,226474364,2352898257,11,5,JP
```