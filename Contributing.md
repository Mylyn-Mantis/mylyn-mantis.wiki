There are multiple ways in which you can contribute back to this connector. The most obvious one is by writing code, but you can also promote the project, improve documentation, contribute design and others. 

### Preparing Eclipse

Download a recent version of Eclipse from the [Eclipse downloads page](http://eclipse.org/downloads/). The prequisites are:

* EGit support
* Maven support
* Plugin development support

Since none of the standard downloads contains all three features, download the _Eclipse for Java developers_ edition.

Until Eclipse is downloaded, you can [fork the connector](https://github.com/Mylyn-Mantis/mylyn-mantis/fork) .

### Importing the project

After starting Eclipse, go to the _Git Repositories_ view and click on _Clone a Git repository_. In the dialog box that appears, click your fork's clone URI in the URI text field. Click next, next and then finish.

The projects are set up as Maven projects, so select File → Import → Existing Maven projects. Select the directory where you have checked out the project. Leave all the projects checked for import and select next.

You will see a list of configurators to install. Press OK, and the installation will start. It will pull in the Plugin Development Environment as well, so it's going to take a while.

At the end, you need to restart Eclipse.

### Configuring the Target Platform

At this point, all projects will fail to compile, since we have not declared a Target Platform to build against. Open the Preferences dialog and navigate to Plug-in Development → Target platform. Select the _mantis.target_ file and press OK.

The target platform is being provisioned and your project will soon compile.

### Launching the connector

After making your changes in Eclipse, you probably want to test them out. To do that, create a new launch configuration of type _Eclipse Application_. In the _Plug-ins_ tab, choose to launch with plug-ins selected below only. Enable the following plug-ins

* (Workspace) com.itsolut.mantis.core
* (Workspace) com.itsolut.mantis.ui
* (Target Platform) org.eclipse.ui.ide.application

and then press 'Add Required Plug-ins' . Save and launch.