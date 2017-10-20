# How to migrate from version 1 to version 2

Simple steps for simple migration

* Install the new plugin.
* Add the plugin to your project. You will recognise the new one by its inverted colors:

![v2](https://puu.sh/v1dcc.png)

* Replace your existing **conditions** with the plugin version 2 conditions
* Replace your existing **actions** with the plugin version 2 actions
* Wherever it was possible we kept the same **expressions** syntax. The plugin has an added "2" in its name though. So simply open your expression and rename the object from "AirConsole" to "AirConsole2":

![before](https://puu.sh/v1dv1.png)
=======
![after](https://puu.sh/v1dyQ.png)

**Wait until you are totally sure you turned all the old plugin references before deleting the plugin version 1 from your project, or Construct 2 will remove every remaining lines containing a reference to it!!**