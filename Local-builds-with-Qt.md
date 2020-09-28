# Local builds with Qt

## Qt install
Download & run from **[https://www.qt.io/download-open-source](https://www.qt.io/download-open-source)**. 
During install create an account and select the GPLv3+ license.

Under Components:
* Qt v 5.13.2:
  + MSVC 2017 64-bit (compiler & debugger)
  + Qt Network authorization
  + Qt Debug Information files
* Developer and Designer Tools:
  + Qt Creator 4.13.1 CDB Debugger Support
  + Debugging Tools for Windows
  + Qt Creator 4.13.1 Debug Symbols
  + Qt Installer Framework 3.2
  + CMAKE 3.17.1 64-bit
  + Ninja 1.10.0
  + Open SSL 1.1.1d Toolkit

## Qt Configuration
Under Tools/Options/Kit build a 'kit' by selecting a version of Qt, a compiler, and a debugger.  
In 'Project' from the left hand menu select the kit for Debug and Release builds. Select Debug & Release these from the top of the window in a dropdown picklist. 

## Build.
In the **Build** top menu bar option select **Clean Seamly2d**, **Run qmake**, then **Build Seamly2d**. After the first build you can build with **Rebuild Seamly2D**. Build messages are displayed under **4 Compile Output**, click on the tab along the bottom of the window to view.

## Run Seamly2d
In the left hand menu select **Debug** or **Release**. Select the green Run arrow. Top level application messages will appear in **3 Application Output** while you test your code changes in Seamly2D.

## Common Error messages
If you're compiling with MSVC_2017 (version 1910) on Windows 64-bit, you may need to add "**QMAKE_MSC_VER=1910**" to your **C:\Qt\\<version\>\msvc2017_64mkspecs\win32-msvc\qmake.conf** file to resolve this compiler message "**msvc-version.conf loaded but QMAKE_MSC_VER isn't set**".
See more about this message here: [https://stackoverflow.com/questions/53665166/qmake-msc-ver-isnt-set](https://stackoverflow.com/questions/53665166/qmake-msc-ver-isnt-set). If you don't have the Qt source files you won't have Qt's configure.bat utility mentioned in the fixes for this error - you'll have to set this value manually in **qmake.conf** in your msvc **qmake** make spec directory.