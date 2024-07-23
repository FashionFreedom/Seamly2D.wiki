[Return Home](https://github.com/FashionFreedom/Seamly2D/wiki)

## Translations - Using QtLinguist

### Pros and Cons of using QtLinguist
#### Pros:  
1. It provides a user-friendly interface
2. If configured properly, it displays the context of the translation
3. It automatically verifies the translations to make sure they respect some important rules
#### Cons:  
1. The QtLinguist software must be installed
2. The updated source code of Seamly must be downloaded so that context can be displayed in QtLinguist  

### What you will need

1. [Qt 5.15.2](https://www.qt.io/download-open-source) (includes Qt, QtCreator, QtChooser, and Qt Maintenance Tool) and [Git](https://git-scm.com/downloads) or [Github Desktop for Windows and MacOS](https://desktop.github.com/). The installation guidelines can be found in the [Developer README](https://github.com/FashionFreedom/Seamly2D/blob/develop/.github/README-DEVELOPER.md).

Note : it is possible to translate Seamly2D only downloading QtLinguist, but the process will not be covered by this tutorial. QtLinguist is part of the **Qt Tools** module. Download Qt from here: (https://www.qt.io/download-qt-installer-oss). During install confirm that the QtTools module is checked.

2. The source code of Seamly. For this you need to clone the Seamly2D Github repository on your computer. See this tutorial for more explanations : [Cloning a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)

### Translating Seamly2D with context using QtLinguist, Step-by-Step:
1. Open QtCreator, then click on "Open a project" and open the Seamly2D.pro project file at the root of the repository you cloned before.

2. Click on Tools > External > Configure...

<img src="https://github.com/user-attachments/assets/8bbc3d43-2c95-4260-bf6d-67af36a767f3" width="500">

3. In "Linguist > Update translations (lupdate)" change the "Arguments" to `-locations relative -recursive -noobsolete "%{CurrentDocument:Project:Path}/share/translations/translations.pro"`:

<img src="https://github.com/user-attachments/assets/a7e6973d-22ae-4233-a469-86d450d0c7e6" width="1000">

then click OK.

4. Click "Tools > External > Linguist > Update translations (lupdate)". After a few seconds you should have this message in the console at the bottom of the sceeen (in the "General Messages" tab):

![image](https://github.com/user-attachments/assets/bb9ac06d-0fc9-43e7-9d1c-3fecd8554394)

Doing so, you added to the translation files the necessary information so that QtLinguist could display you the context of the translations.

5. Now open QtLinguist (linguist.exe) by searching Linguist on your computer. On windows it can be found in "C:\Qt\5.15.2\mingw81_64\bin".

6. Click "File > Open" and select the translation file you want to modify. The translation files can be found in the \share\translations folder of the cloned repository. To do a full translation of the software in a particular language, you need to finish the translations in those 3 files:
   * measurements_xx_XX.ts
   * qtbase_xx_XX.ts
   * seamly2d_xx_XX.ts 

where xx corresponds to the corresponding language.

7. Please make sure all the validity checks are activated at the top of the screen. They will warn you at the bottom left of the screen if the translation is incorrect.
![image](https://github.com/user-attachments/assets/e400175f-4a6d-4ecf-8b71-fb9fe864b8cc)

8. Before doing any translation, please read the [General translation guidelines](https://github.com/FashionFreedom/Seamly2D/wiki/General-translation-guidelines)

9. The strings that need to be translated are grouped, depending on where they can be found in the software, on the left of the screen. When the translation is not finished, they are marked with a "?". Click on one of them.

![image](https://github.com/user-attachments/assets/7a706e77-550f-49fb-a86d-5bd819036b0a)

10. You then have the strings to translate at the center of the screen. Click on a string to translate, then enter its translation in the corresponding field. Please look at the context box at the top left of the screen to understand where this particular string will be displayed in the software. Sometimes it will show you a dialog, but sometimes it will only show you the part of the code that displays this particular string.

![image](https://github.com/user-attachments/assets/a17a8f9f-251f-4039-962b-34e373a8046a)

11. Check at the bottom right of the screen that there is no validity check issue. If so make the corresponding modifications to your translation.

![image](https://github.com/user-attachments/assets/0d8d8e71-d8e1-4583-8936-8792e8ae0fc2)

12. If you are sure about your translation, you can validate it using the corresponding ✓ button at the top of the screen (or using the corresponding keyboard shortcut):
![image](https://github.com/user-attachments/assets/ef53c91e-b2b9-4097-9656-bf8a15b1359b)

If you are not sure about your translation being correct, just leave it unfinished:
![image](https://github.com/user-attachments/assets/bcd165bb-5d2f-4b03-9a7b-1029f7c78dcb)

13. When you are finished, save the file you're modifying "file > save" and close QtLinguist.

14. Open QtCreator, then click on "Open a project" and open the Seamly2D.pro project file at the root of the repository you cloned before.

15. Click on Tools > External > Configure...

<img src="https://github.com/user-attachments/assets/8bbc3d43-2c95-4260-bf6d-67af36a767f3" width="500">

16. In "Linguist > Update translations (lupdate)" change the "Arguments" to `-locations none -recursive -noobsolete "%{CurrentDocument:Project:Path}/share/translations/translations.pro"`:

<img src="https://github.com/user-attachments/assets/c6abeae7-201a-41e6-8099-5100f87150b5" width="1000">

then click OK.

17. Click "Tools > External > Linguist > Update translations (lupdate)". After a few seconds you should have this message in the console at the bottom of the sceeen (in the "General Messages" tab):

![image](https://github.com/user-attachments/assets/bb9ac06d-0fc9-43e7-9d1c-3fecd8554394)

Doing so, you removed from the translation files the context information. This information must be removed to avoid conflicts when implementing the new translations in the software.

18. Send the modified .ts file to a moderator on the forum 😊