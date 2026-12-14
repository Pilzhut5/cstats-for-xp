# cstats for XP
```ansi
                      /88                 /88
                      | 88                | 88
  [38;2;91;206;250m/8888888[0m  /8888888 /888888    /888888  /888888   /8888888
 [38;2;91;206;250m/88_____/[0m /88_____/|_  88_/   |____  88|_  88_/  /88_____/
[38;2;91;206;250m| 88[0m      |  888888   | 88      /8888888  | 88   |  888888
[38;2;91;206;250m| 88[0m       \____  88  | 88 /88 /88__  88  | 88 /88\____  88
[38;2;91;206;250m|  8888888[0m /8888888/  |  8888/|  8888888  |  8888//8888888/
 [38;2;91;206;250m\_______/[0m|_______/    \___/   \_______/   \___/ |_______/ for [7;35mXP[0m
```
This is a fork of [cstats](https://github.com/svgaming234/cstats), an unofficial command line based statistics program for RetroMC and BetaMC. This fork aims to extend compatibility to Python 3.4, Windows XP and possibly other legacy operating systems in the future.

To run cstats on newer operating systems, check out [cstats](https://github.com/svgaming234/cstats) itself, which is usually more up to date and better supported.

## Supported operating systems:
* Windows XP SP2 (x64)
* Windows XP SP3 (x86)

## Running the program (recommended way)

Go to the "Releases" option, and grab the EXE file of the latest release. Keep in mind the file will likely be falsely detected as malware due to PyInstaller being frequently detected as a false positive. If you would like to avoid this, you can run the python file directly as described below.

## Running the program directly on Windows XP

First, install Python 3.4, make sure it's added to PATH and has the latest pip available. Afterwards, install colorama and requests using pip (colorama is only required for Windows, otherwise it can be removed):

```sh
python -m pip install -r requirements-XP-run.txt
```

Now, you can just run the Python file:

```sh
python cstats.py
```

## Compiling

First follow the steps to run the program directly as described earlier. When installing the dependencies with pip, use `requirements-XP-build.txt` instead, to install also install PyInstaller:

```sh
python -m pip install -r requirements-XP-build.txt
```

Afterwards you can run `make_windows.bat` included in the repository to compile it (located in `builds/pyinstaller/`). The executable will be located in the `dist` folder inside the directory.

## Contributions

cstats for XP aims to be close to upstream while maintaining compatibility for legacy systems. If you want to add new features to cstats, reach out to upstream, everything there will eventually get merged into cstats for XP.

Pull requests to cstats are welcome as long as no AI written or assisted content is submitted.

## Credits

SvGaming - upstream cstats project lead

Pilzhut5 - cstats for XP project lead, contribution of .deb build scripts, .desktop file, charts, location map, RetroMC countries and other stuff

Noggisoggi - Creator of player list script which cstats is based on

JohnyMuffin - Creator of RetroMC and Legacy Tracker related APIs utilized by cstats

zavdav - Tester, told SvGaming about the getUser API, gave ideas for improving the ping feature, creator of BetaMC APIs used by cstats

Jaoheah - Switched the options around on the menu
