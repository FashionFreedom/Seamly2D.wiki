[Return Home](https://github.com/FashionFreedom/Seamly2D/wiki) 
 
<img src="https://qt-wiki-uploads.s3.amazonaws.com/images/4/4f/Qt-logo-medium.png" width="100"><br/>
## Use Qt to build on your local PC

### Install Qt 

* Download & run the Qt installer from **[https://www.qt.io/download-open-source](https://www.qt.io/download-open-source)**. 
* During install, create an account and select the GPLv3+ license.
* Install these modules
    * Qt v 5.15.2
    * MSVC 2019 64-bit
    * Qt Creator
    * Qt Creator CDB Debugger Support
    * If on Windows, select Debugging Tools for Windows

### Install an IDE if you don't have one

* [Microsoft Visual Studio Code, Community version](https://visualstudio.microsoft.com/vs/community/)

### Build with Qt Creator 

_This example is for installing on Windows 10_ 

* Pull the latest ```develop``` branch from GitHub. 
* Run Qt Creator and select project Seamly2D (browse to your github repo and click on Seamly2D.pro)
* In the left hand menu, select the Project wrench icon to open ```Build Settings```
    * Select the ```Manage Kits...``` button in upper left   
            * ``Qt Versions`` tab - Select ```Desktop Qt 5.15.2 MSVC2019 64bit```, set as Default, ```Apply```   
            * ``Compilers`` tab - Under C++ select ```Microsoft Visual C++ Compiler 16.11.32630.194 (amd64)```, ```Apply```      
            * ``Debuggers`` tab - Select ```C:\Program Files (x86)\Windows Kits\10\Debuggers\x64\cdb.exe```, ```Apply```  
            * ``Kits`` tab -
                    * Select ```Desktop Qt 5.12.2 MSVC2019 64bit (default)```
                    * Check the ```Force UTF-8 MSVC compiler output``` box
                    * Click ```OK```

* For the first build, in the ```Build``` top menu select ```Run qmake``` then ```Build Seamly2D for all configurations```
* After the first build select ```Rebuild Seamly2D``` 

### Run in Debug mode with Qt Creator

* In the left hand menu
     * Select ```Debug``` under the Desktop icon (looks like a TV)
     * Click the big green ```Run``` triangle with the bug icon
     
* In Seamly2D, test your build by creating or editing a pattern, creating pattern pieces, and generating a layout. 
* If If no problems, then your branch is ready for a Pull Request.

### Common Error messages

* "msvc-version.conf loaded but QMAKE_MSC_VER isn't set"
     * Edit your ```C:\Qt\5.15.2\msvc2019_64\mkspecs\winrt-x64-msfc2019\qmake.conf``` Qt make configuration file
          * Add ```QMAKE_MSC_VER=1929``` for MSVC 2019
          * You can read more [here](https://stackoverflow.com/questions/53665166/qmake-msc-ver-isnt-set)




