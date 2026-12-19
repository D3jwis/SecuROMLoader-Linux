# FIFA 06 (PC 1.1)

FIFA06.exe 1.1 only checks that a CD drive exists (`GetDriveTypeA`; the label `FIFA06` is set in case it is
asked), so the standard method is enough (`UseVirusekMethod: false`). Tested under Wine 11.23 with no CD drive
in the prefix: the game passes the check and reaches the intro. Copy `version.dll` and `Example Config Files/FIFA 06/version.json` next to
`FIFA06.exe`; under Wine/Proton add `version=n,b` to `WINEDLLOVERRIDES`. The game itself does not import
version.dll, but it is loaded through shell32 (seen with `WINEDEBUG=+loaddll`), and on Windows version.dll
is not a KnownDLL, so the copy next to the game is used.

The FIFA 06 Modernization launcher does all of this itself: it downloads the newest release asset
(`releases/latest/download/version.dll`) and this config at start.
