# Import project to Eclipse

Say there is a project on github/Java-cafe that you want to import to eclipse for editing. For example, import to eclipse project [MarkDupsByStartEnd](https://github.com/dariober/Java-cafe/tree/master/MarkDupsByStartEnd).

* Check out or update `Java-cafe/MarkDupsByStartEnd`:

Code

    cd /Users/berald01/svn_git/
    svn co https://github.com/dariober/Java-cafe
    # Or to update 
    cd ~/svn_git/Java-cafe/trunk/MarkDupsByStartEnd
    svn update

* Import to Eclipse: **File** -> **New** -> **Java Project** -> **Project Name**: `MarkDupsByStartEnd` -> *Uncheck* "Use default location" -> Choose as location the project dir from svn. In this example: `~/svn_git/Java-cafe/trunk/MarkDupsByStartEnd` 

* You might need to play around with synchronization and updating.  

* You might need to edit the `classpath` since different machines will have the required project libraries in different locations. However, you don't want to commit the changes to the classpath, i.e. to `.classpath` file. When you commit the project changes de-select `.classpath`.