dirent.h provides the following symbols required by SusV4:

* `DIR`
* `dirent` (no `d_ino`)
* `closedir`
* `opendir`
* `readdir`
* `rewinddir`
* `seekdir`
* `telldir`

dirent.h does not provide the following symbols required by SusV4:

* `ino_t`
* `alphasort`
* `dirfd`
* `fdopendir`
* `readdir_r`
* `scandir`
