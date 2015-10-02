**Prepare your CSV file**

To add a new task in to-fix or to update a task, you need a data source of issues that need to be fixed. Create a CSV file that matches the [format of existing tasks](Task data format). You can use [csvkit](https://csvkit.readthedocs.org/) to transform your existing CSV or XLS data.  To create a task in a new format, you will need to add the frontend logic to handle the data [here](https://github.com/osmlab/to-fix/blob/gh-pages/src/components/task.js#L40-L132).


Tools to generate CSV issues:

- https://github.com/osmlab/csv-err
- https://github.com/mapbox/tile-reduce-watchbot/tree/mbtiles

**Create a new task in To-fix**

Go to `Admin` --> `Add a task`

![image](https://cloud.githubusercontent.com/assets/1152236/10253863/8f375bec-6905-11e5-802f-4e5725d43544.png)

- **source** if your CSV file matches with some of the existing formats , add existing source. 

- Password : `*****`
- All data will randomize the data in DB, if you don't want , click in check

**Update a task in To-fix**

When a task was completed , we can update it,  select  task and  go to `Admin` --> `Edit this task`

![image](https://cloud.githubusercontent.com/assets/1152236/10253843/679eff04-6905-11e5-999b-a2a59cd3ed50.png)

- Password : `mapbox`

- If the  change the `source` take on mind  it  will be one of the other existing source or in other case you have to add code for the new format file.