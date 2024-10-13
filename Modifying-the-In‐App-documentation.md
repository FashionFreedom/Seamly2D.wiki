# Guidelines for modifying the in-app documentation (in progress...)

## Configure Qt Creator

![image](https://github.com/user-attachments/assets/0db0c941-72e9-4dc0-b107-92490db57792)

![image](https://github.com/user-attachments/assets/7a8b5e12-a501-4a82-9e6e-75ba452c2f1f)

![image](https://github.com/user-attachments/assets/7a559aa4-1160-483d-a394-e1399d506856)

## After changing the in-app documentation
* run "Generate Help Files" as configured above (or running qhelpgenerator.exe seamly.qhcp -o seamly.qhc in this directory)
* you can test the documentation running "Launch Assistant" as configured above (or running assistant.exe -collectionFile seamly.qhc)
* it may be necessary to rebuild seamly2d.pro to see the changes in the program