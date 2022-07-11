[Return Home](https://github.com/FashionFreedom/Seamly2D/wiki)

## Understanding GitHub Actions

* 2022-07-10 Linux appimage builds started failing several weeks ago due to changes to KDE's public key from public.key to Release.gpg. They also changed the location their key file. Also, the gpg format of this key requires the key data to be added directly to Ubuntu's keyring; we can't use apt-key anymore. Apt-key is deprecated but is still available on 22-04, but it's interesting that we find out about these cascading multiple issues only when our build fails.
* 2022-07-10 Linux appimage build continue to fail even after the kde download issue was fixed. The error message is this: 
```
GenerateMethodError(appimagebuilder.modules.generate.command_generate.GenerateMethodError: 
Unable to find an AppDir, this is required to create a recipe.
```


![](https://images2.minutemediacdn.com/image/fetch/w_850,h_560,c_fill,g_auto,f_auto/https%3A%2F%2Ffansided.com%2Fwp-content%2Fuploads%2Fgetty-images%2F2018%2F02%2F916416334-snowboard-winter-olympics-day-1.jpg-850x560.jpg)
