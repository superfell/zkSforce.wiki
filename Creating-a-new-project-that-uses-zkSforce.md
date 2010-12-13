Here are the steps to add zkSforce to a new project in Xcode. (this assumes xcode 3.2)

1. In your project, create a new group to contain the zksforce source files
2. Right click on the group and select Add existing files, navigate to the directory where you put zksforce, and select all the files.
3. On the add dialog sheet, leave everything on the defaults.

[pict 1]

4. expand the Frameworks group, and right click on Linked Frameworks and select add existing framework

[pict 2]

5. scroll down the list of frameworks until you find libxml2.2.dylib (you can use the filter selector at the top of the dialog to select just dylibs)

[pict 3]

6. Now we need to add libxml to the header search path, right click on the project and select get info to get to the compile options

[pict 4]

7. scroll down the list to find the serch paths section, (and/or enter search in the search filter to reduce the size of the list).

[pict 5] 

8. double click on header search paths, and enter "/usr/include/libxml2" into the dialog

[pict 6]

9. close the settings window, and go ahead and build, you should get a clean build and now your ready to go!