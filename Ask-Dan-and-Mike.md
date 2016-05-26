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

Since git only tracks files, you cannot add an empty directory.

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

* Discussion on simpleDoc.  The amount of space is not important - it just matters that intentation is 
more than the previous line, and that everything else in the same block at the same level is intented to the same level.  
* We also discussed headings and text sections.  See for example CompleteIntersectionResolutions.m2.  Some more information (with a different method) is discussed in the doc help page under simpleDoc.
* Methods that are overloaded are not listed on the front page of the documentation page, but they are available under the index page.
* Question:  Is it ok to have private functions?  Answer - yes.  If you don't export them they won't show up.
* Question:  What's the difference between a function and a method?
* Question:  Do free resolutions for a monomial ideal take the fact that it's a monomial ideal into account?  Answer: No, not at the moment, though some other commands do take monomial improvements into account.
* Question:  K(t) etc as coefficient rings - when useable?  Answers.  Working over frac(QQ[a,b]) is faster than it used to be.  The "old" way to do this would be to work over QQ[x,y,a,b, MonomialOder=>{2,2}].  Then the GB will be correct, just not reduced.  Which of these is faster depends on the problem.
* Question:  How to change the monomial order on the ring? 


One option is newRing ( oldRing, options).  e.g. S = newRing(R, MonomialOrder=>Lex)

* Question: What's the best way to add one more variable to a ring?
If the old ring is B, another is C=B[t,Join => false]
Another is C=B[t], but then C is bigraded.
The command flattenRing  takes a nested ring (B[R[t],s][a]) and get one ring with all the variables at the same height.  

* What's the difference between "local x" and "symbol x" in a function.
Answer:  apart from what it's initialised to, 
local x
x=3
is the same as x:=3
(Dan - fill in symbol?)
* "getSymbol s" makes the symbol s in a new ring defined inside a function/package accessible to the user afterwards.  (check details on this).

*  How to raise issues:  Go to Macaulay2/M2 on github, and click on issues.  Click on add new issues, and write something.  There is also the google group for more general "is there a command to do..."?