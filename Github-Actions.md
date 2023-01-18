[Return Home](https://github.com/FashionFreedom/Seamly2D/wiki)

## Understanding GitHub Actions
---------

---------
### Previous build issues ...

* 2022-07-10 Linux appimage builds started failing May 31 due to changes to KDE's public key from public.key to Release.gpg. They also changed the location their key file. Also, the gpg format of this key requires the key data to be added directly to Ubuntu's keyring; we can't use apt-key anymore. Apt-key is deprecated but is still available on Ubuntu 20.04 & 22.04. However another problem seems to have occurred since May 31...

* 2022-07-10 Linux appimage build fails, with error message: 
```
GenerateMethodError(appimagebuilder.modules.generate.command_generate.GenerateMethodError: 
Unable to find an AppDir, this is required to create a recipe.
```
* 2022-07-10 We updated to today's release of appimage-builder, and are now getting the following message:
```
Run #sudo wget -q https://github.com/AppImageCrafters/appimage-builder/releases/latest -O /usr/local/bin/appimage-builder
  #sudo wget -q https://github.com/AppImageCrafters/appimage-builder/releases/latest -O /usr/local/bin/appimage-builder
  sudo wget -q https://github.com/AppImageCrafters/appimage-builder/releases/latest -O /usr/local/bin/appimage-builder
  sudo chmod +x /usr/local/bin/appimage-builder
  appimage-builder --recipe dist/appimage-builder-recipe.yml --log DEBUG --generate
  shell: /usr/bin/bash -e {0}
  env:
    QT_SELECT: 5
    QT_VERSION: 5.15.[2](https://github.com/FashionFreedom/Seamly2D/runs/7275565485?check_suite_focus=true#step:5:2)
    UPLOAD_URL: https://uploads.github.com/repos/FashionFreedom/Seamly2D/releases/71[6](https://github.com/FashionFreedom/Seamly2D/runs/7275565485?check_suite_focus=true#step:5:6)62[7](https://github.com/FashionFreedom/Seamly2D/runs/7275565485?check_suite_focus=true#step:5:7)77/assets{?name,label}
/usr/local/bin/appimage-builder: line [8](https://github.com/FashionFreedom/Seamly2D/runs/7275565485?check_suite_focus=true#step:5:8): syntax error near unexpected token `newline'
/usr/local/bin/appimage-builder: line 8: `<!DOCTYPE html>'
Error: Process completed with exit code 2.
```
* 2022-07-10 Added an issue here: [https://github.com/AppImageCrafters/appimage-builder/issues/258](https://github.com/AppImageCrafters/appimage-builder/issues/258)

* 2022-11-04 All resolved by @Letterus in #713 and #717


------------

![](https://images2.minutemediacdn.com/image/fetch/w_850,h_560,c_fill,g_auto,f_auto/https%3A%2F%2Ffansided.com%2Fwp-content%2Fuploads%2Fgetty-images%2F2018%2F02%2F916416334-snowboard-winter-olympics-day-1.jpg-850x560.jpg)
