[DEPRECATED] Hard-coded CSV formats have been replaced with GeoJSONs.

Different sources generate varying CSV formats of map errors. This has to customised to be fed into To-fix. Here are examples of how to do the same.
##### Format for  "keepright" source 


- **Step 1**  `sample.csv` file

```
way_id,geom
313840896,POINT (18.821999 -34.069963)
365006549,POINT (18.686425 -33.994443)
39810553,POINT (18.592313 -33.967258)
207460631,POINT (18.593083 -33.971000)
343407349,POINT (25.609719 -33.962493)

```
- **Step 2** Execute the following query to obtain `object_type, object_id, st_astext` format

`$ csvsql --query "select 'way' as object_type, m.way_id as object_id, m.geom as st_astext from sample as m;" sample.csv > sample-fixed.csv`


Result : *sample-fixed.csv*

```
object_type,object_id,st_astext
way,313840896,POINT (18.821999 -34.069963)
way,365006549,POINT (18.686425 -33.994443)
way,39810553,POINT (18.592313 -33.967258)
way,207460631,POINT (18.593083 -33.971000)
way,343407349,POINT (25.609719 -33.962493)

```

- **Step 3** Create a new task using `sample-fixed.csv` file

*Parameters to create a task* 

* Task name : *Example task*
* source : *keepright*
* Description : *Highway intersects highway task, not include path , track, footways roads*
* Password : *xxxx*
* Choose CSV : *Choose the sample-fixed.csv*

[Check out the page on how to create a task](https://github.com/osmlab/to-fix/wiki/Creating-and-updating-tasks#create-a-new-task-in-to-fix
)

##### Format for  "unconnected" source

- **Step 1**  `sample.csv` file

```
X,Y,rank,problem_id,way_id,node_id,highwaykey,distance,iso_a2
-0.460628,51.023476,5,6,3805679,3681037367,5,1,GB
-3.177944,56.18722,9,25,4428826,3419453343,9,1,GB
-0.01142,51.580756,9,34,4678380,3721323094,9,1,GB

```

- **Step 2** Execute the following query for obtain `way_id,node_id,geom` format

`$ csvsql --query "select m.way_id,m.node_id, 'POINT('|| m.X ||' '|| m.Y || ')' as geom from sample as m;" sample.csv > sample-fixed.csv`

*sample-fixed.csv*

```
way_id,node_id,geom
3805679,3681037367,POINT(-0.460628 51.023476)
4428826,3419453343,POINT(-3.177944 56.18722)
4678380,3721323094,POINT(-0.01142 51.580756)

```

- **Step 3** Create a new task using `sample-fixed.csv` file


*Parameters to create a task* 

* Task name : *Example task*
* source : *unconnected*
* Description : *Unconnected roads from India*
* Password : *xxxx*
* Choose CSV : *Choose the sample-fixed.csv*

[Check out the page on how to create a task](https://github.com/osmlab/to-fix/wiki/Creating-and-updating-tasks#create-a-new-task-in-to-fix
)

If you want to create other tasks using csv from a different source, please check out our [page on the formats supported by to-fix](https://github.com/osmlab/to-fix/wiki/Task%20sources)