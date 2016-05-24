* * Question: How can we hard-code the path for a package?
One solution: The path command tells you the order that M2 looks for a package (or other command).  To set the path:
path = prepend( "DIRECTORY NAME", path)
(you could also use join({"DIRECTORY NAME"}, path) )

You may want to put this in your init.m2 file.  You can find out where this from the command
applicationDirectory()

Second solution: loadPackage("PACKAGE NAME", File => "FILE NAME WITH PATH")

* Question:  Difference between loadPackage and installPackage and needsPackage
Answer:  load just loads.  install also makes documentation.  needs will only load if it hasn't been loaded.

Useful command:
uninstallAllPackages()

* All projects should either update the projects on the wiki, or have a Readme.md in the project directory.

* Careful about checking in back-up files (e.g. name~ back-up files from emacs).

* To add a directory to git:  
git add DIRNAME
git commit

If there were some files in that directory you didn't want to commit, do
git reset HEAD DIRNAME/FILENAME   
(capitalisation on HEAD).

* To get man pages in emacs:  Meta-x Man

* "git rm FILENAME" to remove file.
"git rm --cached FILENAME"

* To merge:  You see  <<<<< HEAD   and ========= surrounding what is on your machine
but not the master.
After >>>>>> HUGE NUMBER
is the part that's on the master but not your machine.

Dan has an option that also gives the material in a common ancestor.  To get this, type (at the terminal)
git config --global merge.conflictstyle diff3

Edit this file to delete the wrong stuff.  Then do a "git commit"

* You need to do a git pull and git push immediately afterwards.  One way to do this is 
git pull && git push

The && means "only do the push if the pull works"

* [How to use emacs as an editor instead of vi with git - someone else to fill in]
