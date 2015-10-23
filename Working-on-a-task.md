To-fix is a QA tool that provides micro tasks for improving the map data on OSM. Systematic issues in the map geometries and inconsistent tags are processed regularly from various sources and loaded into to-fix as simple tasks for easy review. For each issue, the problem geometry is highlighted on the map which helps a reviewer take quick action to correct it if required.

#### Starting with to-fix
- To work with to-fix, an active internet connection is required.
-  Open your browser and go to the to-fix tool available at http://osmlab.github.io/to-fix. Now you should see an interface like the one here.
 ![to fix](https://cloud.githubusercontent.com/assets/12103383/10482135/6bd338a0-7293-11e5-9e5c-b90bcadec9a0.png)
- Login using your Openstreetmap account by clicking on the `Authorize on OSM` option on top left corner.

 ![authorize](https://cloud.githubusercontent.com/assets/12103383/10482670/9146a0aa-7297-11e5-99e8-bdc6d1fda6e5.png)

 Once logged in you should be able to see your OSM profile name with a `Settings` option next to it.
 
 ![screenshot 2015-10-14 16 53 01](https://cloud.githubusercontent.com/assets/12103383/10482232/3afa8304-7294-11e5-80cc-22c156bb84b4.png)
 
- Click on the `Settings` option. This opens up a window to choose the default editor that you want to use for editing the task loaded. `iD editor` and `JOSM editor` are the editor options available here. 
  ![screenshot 2015-10-14 17 28 42](https://cloud.githubusercontent.com/assets/12103383/10482860/45862c2e-7299-11e5-9b84-0b7696ff2804.png)
 Choose an editor of your choice by clicking on it. There is a tick-mark next to the default editor opted for.
![to-fix settings](https://cloud.githubusercontent.com/assets/12103383/10482924/bf0bb5aa-7299-11e5-89c6-4af4cc01d8d2.gif)



- From the task pan on the left side of the window, choose the task  that you want to work on. Once you choose a task, a micro-task gets loaded for you to work on. The problem area is usually highlighted in a pink shade(indicated by an arrow in the picture below). Also at the bottom of the task, there is an Options pane with options to mark `Edit/Skip/Not an error/Fixed`.
  ![choose task](https://cloud.githubusercontent.com/assets/12103383/10482772/95e2c9bc-7298-11e5-835c-5a21faac4bc6.png)
 Below the Options panel, the  geographical location of the micro-task is also specified
 ![screenshot 2015-10-14 17 53 14](https://cloud.githubusercontent.com/assets/12103383/10483357/a940bb14-729c-11e5-81a7-f01da94650a9.png)


####Editing with to-fix

- To fix the problem that is highlighted, click on `Edit` from the Options pane below. 
 ![screenshot 2015-10-14 17 40 11](https://cloud.githubusercontent.com/assets/12103383/10483051/a7a7295c-729a-11e5-8902-4718964b9fd6.png)
 This loads the task area in the default editor you opted for in the `Settings` menu. After you make the appropriate changes, make sure to mark the task as `Fixed`.
 ![screenshot 2015-10-14 17 48 59](https://cloud.githubusercontent.com/assets/12103383/10483236/e0df9aa0-729b-11e5-821b-7b83a6f95159.png)


- If you are unsure of how to fix the problem, click on `Skip` from the Options pane.
 ![screenshot 2015-10-14 17 45 04](https://cloud.githubusercontent.com/assets/12103383/10483150/528d0bfc-729b-11e5-933e-160fb1d24647.png)

- If you could spot that there is no error in the highighted area, click on `Not an error` from the Options pane.
 ![screenshot 2015-10-14 17 48 23](https://cloud.githubusercontent.com/assets/12103383/10483218/c8a7f888-729b-11e5-849d-8f1d90ff735d.png)


####UI Controls

- Zoom in/out using the `+/-` controls
 at the top left corner of the task.
 ![screenshot 2015-10-14 17 57 07](https://cloud.githubusercontent.com/assets/12103383/10483436/21e30360-729d-11e5-909a-6f948f615b5b.png)
- Configure background layer using ![screenshot 2015-10-14 18 03 24](https://cloud.githubusercontent.com/assets/12103383/10483587/e039ffee-729d-11e5-9d50-abf20da62780.png) icon below the `+/-` controls.
- Show/hide the tasks panel by clicking on the icon above the tasks panel at the top left corner.
 ![hide show tasks](https://cloud.githubusercontent.com/assets/12103383/10483695/56484646-729e-11e5-9751-69a13f7c3cca.gif)

- There are options to view activity and statistics at the top right corner of the page, above the task area.
 ![activity stats](https://cloud.githubusercontent.com/assets/12103383/10483819/f68c3c8e-729e-11e5-82c5-a3db9943ac93.png)
  By clicking on `Activity`, you get to see the recent activity related to the task.
 ![screenshot 2015-10-14 18 13 17](https://cloud.githubusercontent.com/assets/12103383/10483878/5ae54c48-729f-11e5-8f75-7abc46e9b0f5.png)
`Statistics` option gives a total count of tasks and number of tasks fixed by mappers involved in the task over a period of time.
 ![screenshot 2015-10-14 18 14 53](https://cloud.githubusercontent.com/assets/12103383/10483924/a394d72e-729f-11e5-9d34-bcacb25d1562.png)

####JOSM Plugin

You can also work on to-fix tasks using JOSM plugin and avoid switching windows between browser and mapping editor. [Details on working with the plugin can be found here](https://github.com/osmlab/to-fix/wiki/JOSM-plugin-for-to-fix).
