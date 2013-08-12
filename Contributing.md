There are multiple ways in which you can contribute back to this connector. The most obvious one is by writing code, but you can also promote the project, improve documentation, contribute design and others. 

### Preparing Eclipse

Download a recent version of Eclipse from the [Eclipse downloads page](http://eclipse.org/downloads/). The prequisites are:

* EGit support
* Maven support
* Plugin development support

Since none of the standard downloads contains all three features, download the _Eclipse for Java developers_ edition.

Until Eclipse is downloaded, you can [fork the connector](https://github.com/Mylyn-Mantis/mylyn-mantis/fork) .

### Installing Plugin development support

TODO


### Importing the project

After starting Eclipse, go to the _Git Repositories_ view and click on _Clone a Git repository_. In the dialog box that appears, click your fork's clone URI in the URI text field. Click next, next and then finish.

The projects are set up as Maven projects, so select File → Import → Existing Maven projects. Select the directory where you have checked out the project. Leave all the projects checked for import and select next.
