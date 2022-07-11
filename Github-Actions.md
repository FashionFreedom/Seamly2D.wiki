[Return Home](https://github.com/FashionFreedom/Seamly2D/wiki)

## Understanding GitHub Actions

* 2022-07-10 Linux appimage builds started failing May 31 due to changes to KDE's public key from public.key to Release.gpg. They also changed the location their key file. Also, the gpg format of this key requires the key data to be added directly to Ubuntu's keyring; we can't use apt-key anymore. Apt-key is deprecated but is still available on Ubuntu 20.04 & 22.04. However another problem seems to have occurred since May 31...

* 2022-07-10 Linux appimage build fails, with error message: 
```
GenerateMethodError(appimagebuilder.modules.generate.command_generate.GenerateMethodError: 
Unable to find an AppDir, this is required to create a recipe.
```
We kept the Github Actions path-finder in the script, even though it's not necessary, to prove where the appimage build was stored. We had a problem with finding the built appimage previously. 


![](https://images2.minutemediacdn.com/image/fetch/w_850,h_560,c_fill,g_auto,f_auto/https%3A%2F%2Ffansided.com%2Fwp-content%2Fuploads%2Fgetty-images%2F2018%2F02%2F916416334-snowboard-winter-olympics-day-1.jpg-850x560.jpg)
