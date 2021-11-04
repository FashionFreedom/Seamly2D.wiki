## Qt
* Download & run from **[https://www.qt.io/download-open-source](https://www.qt.io/download-open-source)**. 
* During install create an account and select the GPLv3+ license.
* Qt v 5.15.2 (includes Qt Creator)
* Qt Creator Configuration
    * Under Tools/Options/Kit build a 'kit' by selecting your versions of Qt, a compiler, and the debugger that comes with your compiler.  
    * You may need to install compilers. Get the latest versions of:
        * gcc (linux)
        * MSVC 2019 or MINGW (Windows)

## Build Seamly2D with Qt Creator
* In git, open the branch you want to build (your feature branch)
* For the first build, in the **Build** top menu bar option select **Run qmake**, then **Build Seamly2d**. 
* After the first build you can select **Rebuild Seamly2D**. 

## Test Seamly2D with Qt Creator
* In the left hand menu select **Debug** or **Release**. Select the green **Run** arrow. 
* Select your test pattern, create details & a layout. If no problems, then your branch is ready for a Pull Request.

## Common Error messages
If you're compiling with MSVC on Windows 64-bit, you may need to add "**QMAKE_MSC_VER=xxxx**" (for MSVC 2017 this is '1910') to your **C:\Qt\\<version\>\msvc2017_64mkspecs\win32-msvc\qmake.conf** file to resolve the compiler message "**msvc-version.conf loaded but QMAKE_MSC_VER isn't set**".
See more about this message here: [https://stackoverflow.com/questions/53665166/qmake-msc-ver-isnt-set](https://stackoverflow.com/questions/53665166/qmake-msc-ver-isnt-set). If you don't have the Qt source files you won't have Qt's configure.bat utility mentioned in the fixes for this error - you'll have to set this value manually in **qmake.conf** in your msvc **qmake** make spec directory.

![](https://tulanehullabaloo.com/wp-content/uploads/2019/02/Beach-Volleyball-2-475x317.jpg)

