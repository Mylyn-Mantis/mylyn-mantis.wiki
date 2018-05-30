Various development-related pieces of information

## Regenerating the Axis Stubs

When a new methods are added to the MantisBT SOAP API or when other compatible changes are made the Axis stubs must be regenerated to take advantage of those changes. The steps which must be performed are:

* Update the mantisbt.soap.version property in com.itsolut.mantis.core/pom.xml to the desired version
* In the com.itsolut.mantis.core module, execute {{mvn -Dtycho.mode=maven -Prefresh-soap-stubs  dependency:copy}}
* Commit the changes 

## Code analysis

The project is analysed by Sonar and the results are available publicly at http://nemo.sonarsource.org/dashboard/index/360960 . 

## Releasing

You should reserve at least one hour for the below operations.

In the below document, $VERSION refers to the simple version, that is X.Y.Z , not the OSGI one, X.Y.Z.qualifier.

* Build release notes
    * Update the `com.itsolut.mantis-feature/src/changes/changes.xml` file for the latest release
    * Commit and push the changes
* Build update site jar using `mvn clean package`
    * The release notes are saved in multiple formats in `com.itsolut.mantis-feature/target/release-notes`
* Tag projects in git;
    * The tag format should be `mylyn-mantis-$VERSION`
* Upload update site jars to the main update site;
    * a lftp script is found in `com.itsolut.mantis-site/upload-to-main-site.lftp`. It hardcodes the username, but you can adjust it. See the [SourceForge.net SFTP docs](https://sourceforge.net/p/forge/documentation/SFTP/) for more details.
* Upload `com.itsolut.mantis-site/target/site_assembly.zip` on [sf.net](https://sourceforge.net/projects/mylyn-mantis/files/Mylyn-Mantis%20connector/);
    * The file name should be `mylyn-mantis-$VERSION.zip`
    * Update the text release notes as README.
    * Set the newly archived update site as the default download for all platforms.
* announce release on forums;
    * Remove sticky from previous release announcement;
    * Should be a sticky post in the [users forum](http://www.mantisbt.org/forums/viewforum.php?f=14);
* [announce release](https://sourceforge.net/p/mylyn-mantis/news/) on sf.net;
* Mark the version in [Mantis issue tracker](http://www.mantisbt.org/bugs/view_all_bug_page.php?project_id=20) as released; 
    * If the release date is incorrect, set it to today.
    * Close all tasks resolved in this version.
* Update [Eclipse Marketplace listing](https://marketplace.eclipse.org/content/mylyn-mantis-connector/edit)
* Post on dzone.com , for noteworthy changes,( blog post ideally );
* Tweet with dzone or blog link, include #mylyn #mantisbt ;
* Increment version locally using  `./set-version.sh X.Y.Z-SNASPHOT`;
* Commit and push incremented version to git;