* Question: How can we hard-code the path for a package?
One solution: The path command tells you the order that M2 looks for a package (or other command).  To set the path:
path = prepend( "DIRECTORY NAME", path)

You may want to put this in your init.m2 file.  You can find out where this from the command
applicationDirectory()
