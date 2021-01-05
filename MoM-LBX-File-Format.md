# MoM LBX File Format

```
Header
-Entry Count
-Magic / File Type Signature
-Unknown / Reserved / Unused
-LBX Type
Offset Table
-Offset
String Table
-Name
-Description
```

```
Record / Sub-Record Types:

Font (? Animator .FNT ? Borland .CHR ?)
Palette (? Animator .COL ?)
Text / Array
Image (? GIF ? BMP ?)
Animation Frame (? Animator .CEL / .PIC ?)

FLI/FLC (FlicLib - Autodesk Animator Pro)
VOC (Creative Labs)
XMIDI (Extended MIDI - AIL)
AIL Audio Driver (Audio Interface Library)
DIGPAK Audio Driver (Audio Interface Library / THE Audio Solution)
```
