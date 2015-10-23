[To-Fix plugin](https://github.com/JOSM/tofix-plugin) for JOSM provides for to-fix micro tasks to be readily accessible from within the JOSM editor. Usually, when working on micro tasks with To-Fix, users switch between the to-Fix web interface and their OpenStreetMap editor software. This plugin avoids the switch and allows mappers to work with to-Fix tasks directly within the JOSM power editor for a seamless workflow.

#### How to install to-fix plugin?

- Open "Preferences" in your JOSM editor (editor available on josm.openstreetmap.de)
- Select "Plugins" 
- Click "Update plugins"
- Select “tofix” from the list of plugins
- Confirm with "OK" and restart JOSM

![417882b4-718e-11e5-94b5-6ecf4a30eb43](https://cloud.githubusercontent.com/assets/12103383/10636660/c7c54fbe-781e-11e5-97d9-f600f704b343.gif)

#### How to use to-fix plugin?

Select "To-fix" from "Windows" menu. Atleast one layer must be enabled in JOSM, to select any options within “Windows”. Now the to-fix window will appear as a panel on your sidebar. 


![screenshot 2015-10-21 18 10 56](https://cloud.githubusercontent.com/assets/12103383/10636723/254f86b8-781f-11e5-890b-3edecfba2d19.png)

In the to-fix panel, you can see a dropdown menu in the `Tasks` tab. From here select a task you need to work on. To understand what each task is about , please visit the [list of open tasks page](https://github.com/osmlab/to-fix/wiki/List-of-open-tasks).

![screen shot 2015-10-21 at 5 34-1 16 pm](https://cloud.githubusercontent.com/assets/12103383/10636374/1d2d935a-781d-11e5-9787-d1ba38cd4aaa.png)


![screen shot 2015-10-21 at 5 35 23 pm](https://cloud.githubusercontent.com/assets/12103383/10636397/3632b9a2-781d-11e5-9ad6-e97de5b1888b.png)

Immediately a micro task is loaded in JOSM and the problem point is highlighted in a pink shade.

![screen shot 2015-10-21 at 5 34 44 pm copy](https://cloud.githubusercontent.com/assets/12103383/10636758/5e56f9dc-781f-11e5-9ee4-5a8feb31187c.png)

Similar to web interface, to-fix plugin provides an options pane at the bottom of the panel, with options to mark `Skip/Not an error/Fixed`. 


![screen shot 2015-10-21 at 5 34 55 pm](https://cloud.githubusercontent.com/assets/12103383/10636922/5559a8c4-7820-11e5-98c2-cf0f0b8239b3.png)


Once you are done with appropriate changes for a micro task, make sure to mark the task as `Fixed`. Changeset comment is usually auto populated depending on the task loaded. On marking a task as fixed, a new micro task is loaded for you to work on.

But if you are unsure of how to fix the problem, click on `Skip` from the Options pane. And if you could spot that there is no error in the highighted area, click on `Not an error` from the Options pane.

Also there is a `Config` tab in the panel in which you can set the size of an area to be downloaded for the micro task. Sliding it from left tor right increases the area size.

![config](https://cloud.githubusercontent.com/assets/12103383/10637279/54b60e9c-7822-11e5-80b6-2881914af441.gif)


#### Default shortcuts

Action|Shortcut
---|---
Skip button| ALT + SHIFT + S
Not a error button | ALT + SHIFT + N
Fixed button | ALT + SHIFT + F
