# Windows Installation

1. Get a python installer [here](https://www.python.org/downloads/), done installation
> NOTE: scroll to page bottom, download `Windows x86-64 executable installer` in table `Files`
> <br>It's recommended to enable __Add python to environment variables__ option in installer (enables `hachiko`, `srt2mid`, ... command shortcut), if it's already done, run again and select modify-installation mode
2. Open a **console**: <kbd>Win + R</kbd> (or click on start menu search box) and type `cmd.exe`, hit <kbd>Enter</kbd>
4. `py -m pip install hachiko-bapu`
5. Get the DLLs: [dlls-x64](https://github.com/duangsuse-valid-projects/Hachiko/releases/download/v1.2/dlls-x64.zip), or [dlls-x32](https://github.com/duangsuse-valid-projects/Hachiko/releases/download/v1.2/dlls-x86.zip) if you have a legacy machine
6. Extract DLLs zip either to (read path `C:\path\like\this>` in console) or (`C:\Windows\system32`)
7. `py -m hachiko_bapu.hachi` :tada: `hachiko` and `srt2mid`, `lrc_merge` tools are available now! (only from console, there's no pure GUI wrapper for Hachiko tools)
