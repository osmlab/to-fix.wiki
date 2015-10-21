Here is a list of tasks that are available with to-fix for data improvisation.

Task|What is highlighted?|How to fix?|Screenshot
---|---|---|---
Broken Polygons|Unclosed areas in OSM where the ways that constitute the polygon are disconnected.| Combine the disconnected ways to fix the problem.|![screenshot 2015-10-07 15 36 47](https://cloud.githubusercontent.com/assets/12103383/10334790/31f9464e-6d0a-11e5-975e-175ffa834c92.png)
Highway intersects footpath|Highways that intersects/overlaps ways that has foot access|Add a pedestrian crossing at intersections|![screenshot 2015-10-14 10 37 16](https://cloud.githubusercontent.com/assets/12103383/10475316/acdc9c44-725f-11e5-8890-13d15d1e295d.png)
Highway intersects highway|Highways that overlap each other without an intersection|Add a node at the point of intersection |![screenshot 2015-10-14 10 49 24](https://cloud.githubusercontent.com/assets/12103383/10475433/41cf7da2-7261-11e5-892f-c899f081d268.png)
Highway intersects water|Highways that overlap with water geometries/features|Align the highway/water geometry based on imagery|![screenshot 2015-10-14 10 52 10](https://cloud.githubusercontent.com/assets/12103383/10475484/b977c97c-7261-11e5-9a09-fa4bc3c394e1.png)
Impossible one-ways|One-way roads where you can't get to the start point|Make appropriate connections between existing ways with imagery as the source|![screenshot 2015-10-14 10 59 35](https://cloud.githubusercontent.com/assets/12103383/10475578/abddda3a-7262-11e5-83db-e2fca86a43ca.png)
Loopings|Roads or buildings that have two joined nodes that make a self intersection||
Misspelled tags|Geometries with incorrect key-value pair|Correct the tag for appropriate values|![screenshot 2015-10-14 12 10 32](https://cloud.githubusercontent.com/assets/12103383/10476584/d373aa34-726c-11e5-9992-69562ec1485a.png)
Mixed layers|Nodes that is a junction of ways with different layer properties|Remove the junction for ways in different layers|![screenshot 2015-10-14 12 16 56](https://cloud.githubusercontent.com/assets/12103383/10476678/a5f56ca4-726d-11e5-8ebf-b7d81a245354.png)
Small components|Unconnected islands of road networks|Make appropriate connections based on imagery|![screenshot 2015-10-14 12 24 06](https://cloud.githubusercontent.com/assets/12103383/10476777/7ba227ac-726e-11e5-9e4c-668c2ff9a625.png)
Strange layer|Bridges with a negative layer and tunnels with postive layers|Correct the layer tag|![screenshot 2015-10-14 12 25 29](https://cloud.githubusercontent.com/assets/12103383/10476810/aaf6c2a6-726e-11e5-9778-087f45b95d85.png)
Tiger delta|Tiger roads that are not available in OSM|Add the roads|![screenshot 2015-10-14 12 52 35](https://cloud.githubusercontent.com/assets/12103383/10477266/74ca7494-7272-11e5-8b92-227a29fcb81f.png)
Unconnected major|Motorable roads that end near another road but not connected to it|Join disconnected roads and junctions verifiable from satellite imagery|![screenshot 2015-10-14 12 55 03](https://cloud.githubusercontent.com/assets/12103383/10477313/d7bb93ee-7272-11e5-95ce-3a94a4cac053.png)
Unconnected minor|Paths and tracks that end near another road but not connected to it|Make appropriate connections based on imagery|![screenshot 2015-10-14 12 57 26](https://cloud.githubusercontent.com/assets/12103383/10477354/22496328-7273-11e5-8b8e-066b73547bca.png)
USA overlapping buildings|Overlapping buildings in NYC|Correct the data using satellite imagery|![screenshot 2015-10-14 13 04 46](https://cloud.githubusercontent.com/assets/12103383/10477484/2833403c-7274-11e5-86aa-bcbec5fb464d.png)
