### Notes

* Chocolatey PowerShell does not support long paths, so we are invoking `cmd` commands instead
    * Even when Windows 10 Win32 API long path support is enabled, Chocolatey does not have the manifest option to enable it.
    * For some reason, Chocolatey PowerShell operations get silently ignored when using direct NT namespace reference to get around the long path problem (e.g. `\\?\C:\ProgramData\...` would fail silently).
* The included MinGW-w64 runtime DLL version must match the Linux-to-Windows cross compiler version used on the build machine (7.3.0 for `zephyr-crosstool-ng`).