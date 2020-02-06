# DUST
## Known Addresses
### Functions
| Address | Purpose |
| --- | --- |
0x0042BB80 | Creation of a "cover" window. This window is fullscreen and black and appears briefly while the game is loading. It later seems used to cover up the taskbar.
0x0042FE70 | Creation of the actual game window that will be used for drawing and input.
0x00428240 | Creation of a "messages" window that normally does not appear. I think it to be some kind of debug window. When forced to be visible it just draws black.
0x0042D1E0 | A fatal error handler that displays a message and then terminates the application.

### Variables
| Address | Size | Purpose |
| --- | --- | --- |
0x00445770 | DWORD | Pointer to CreateDIBSection in GDI32.dll
0x00445584 | DWORD | Pointer to SetDIBColorTable in GDI32.dll
0x00445718 | DWORD | Pointer to BitBlt in WING32.dll
0x00446EB8 | DWORD | Pointer to CreateBitmap in WING32.dll
0x00446738 | DWORD | Pointer to CreateDC in WING32.dll
0x00445580 | DWORD | Pointer to SetDIBColorTable in WING32.dll
0x0045EB78 | DWORD | Is set to 1 if the main window has been setup for drawing
0x0045A6A4 | DWORD | Is set to 1 if pointers to functions inside User32.dll have been set
0x004470D8 | DWORD | If using functions from WING32.dll this value is set to 1, otherwise 0 for GDI32.dll
0x0045A170 | DWORD | Global instance handle of the process
0x0045A67C | DWORD | Number of windows created
0x0045EDF8 | CHAR * 256 | Some kind of character table used inside string functions that do comparison. Instead of comparing characters directly between two strings, this table is referred to using the value of the string's character as the index.
0x004468B0 | CHAR * 384 | A fixed buffer used when calling LoadString
0x0042D0B4 | DWORD | A handle created by FindFirstFileA and used in subsequent functions that call related functions.
0x00444c28 | DWORD | Pointer to a dynamically allocated 2,304 length character buffer. The buffer is used as storage for 9 256 character strings that seem to eventually, but not initially, contain pathnames of various directories.
0x0045AAF0 | CHAR * ??? | Seems to be a fixed buffer used in certain string operations involving prefixed strings.

### Strings
| Address | Value |
| --- | --- |