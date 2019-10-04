# What are they
Widgets are small tiles that can be added by any user to their Project Alice interface. Those widgets usually present some useful information or quick actions the user would want to see on its interface.

# How do I create widgets?
Module developers can add widgets to their modules very simply. If you know that you'll be adding widgets to your module beforehand, then you have the option in the "moduler" tool to create them.
If you want to add them after your module was generated you will need to add a few files to your module:
- Create a "widgets" directory into your module main directory
- Create the following directories in the "widgets" directory:
   - css
   - fonts
   - js
   - lang
   - template

Each module has to be uniquely named and needs its own files. Let's take an exemple! We want to create a widget that displays the current year for the module [DateDayTimeYear](https://github.com/project-alice-powered-by-snips/ProjectAliceModules/tree/master/PublishedModules/Psychokiller1888/DateDayTimeYear). This is how the module directory tree would look like:

- DateDayTimeYear
   - dialogTemplate
   - talks
   - **widgets**
      - css
         - [commons.css](https://github.com/project-alice-powered-by-snips/ProjectAliceModules/wiki/commons.css)
         - [CurrentYear.css](https://github.com/project-alice-powered-by-snips/ProjectAliceModules/wiki/CurrentYear.css)
      - fonts
      - img
      - js
         - [CurrentYear.js](https://github.com/project-alice-powered-by-snips/ProjectAliceModules/wiki/CurrentYear.js)
      - lang
         - [CurrentYear.lang.json](https://github.com/project-alice-powered-by-snips/ProjectAliceModules/wiki/CurrentYear.lang.json)
      - templates
         - [CurrentYear.html](https://github.com/project-alice-powered-by-snips/ProjectAliceModules/wiki/CurrentYear.html)
      - [CurrentYear.py](https://github.com/project-alice-powered-by-snips/ProjectAliceModules/wiki/CurrentYear.py)
   - DateDayTimeYear.install
   - DateDayTimeYear.py
   - README.md

Click on the filenames to view their default content!