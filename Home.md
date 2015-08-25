# Create Java project in Eclipse and add it to repository

You want to start a new Java project in eclipse, _e.g._ `SoftClipBamReads`, and you want to add it to github so that local changes are then committed to github. This is hack really, first create the project in current Eclipse workspace, then copy to local svn repo, commit and check it out from remote repository.

* In Eclipse, create new Java project (File `->` New `->` Java project `->` Project name _SoftClipBamReads_). Eclipse creates files and dirs for this project in the current workspace _e.g._ `~/Documents/eclipse/SoftClipBamReads`.

* Copy dir `SoftClipBamReads` from where eclipse put it to the local svn repository. E.g.:
```
cp -r ~/Documents/eclipse/SoftClipBamReads ~/svn_git/Java-cafe/trunk/
```

* If there are empty dirs under `SoftClipBamReads` put some dummy file there as svn won't commit empty dirs:
```    
cd ~/svn_git/Java-cafe/trunk/SoftClipBamReads    
touch README.md
touch bin/deleteme
touch src/deleteme
```

* Add to svn repository and commit:
```
cd ~/svn_git/Java-cafe/trunk/    
svn add ./SoftClipBamReads
svn commit -m 'Initial commit' ./SoftClipBamReads/
```

* Delete the project created by eclipse in the current workspace (Edit `->` Delete `->` Delete project contents on disk).

Now you have the project initialized and committed to the remote repository, so follow the section [Import project from GitHub to Eclipse](# Import project from GitHub to Eclipse)

# Import project from GitHub to Eclipse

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