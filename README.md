# Lotok

A modern print window for the Canon PIXMA MG2440 (MG2400 series driver) on Windows 10 and 11.
The app interface is in Russian.

**Download:** [Lotok.exe](https://github.com/ArgentumOne/lotok/releases/latest/download/Lotok.exe). No installation needed:
put the file in a permanent folder and open it. On first launch the app offers to create shortcuts.

- See the sheet before printing: several pages per sheet, booklet, poster, two-sided printing, watermark.
- Drag, resize and rotate pictures on the sheet, or build a collage from several photos.
- Opens PDF, images and text, plus Word, Excel and PowerPoint files if Microsoft Office is installed.
- Its own print progress window with ink levels instead of the Canon one.
- Color, white and black themes.
- Updates itself. Every update is signed and verified before it is installed.

Your files and settings stay on your computer. The app goes online only to get updates from this page.

The app is not signed with a code-signing certificate, so Windows may warn about an unknown publisher.
The Canon driver must be installed. This is an unofficial app, not affiliated with Canon.
Uses Qt (PySide6, LGPL), PDFium and the Golos Text font (OFL).

**To remove:** turn everything off in «Ещё» (More) → «Быстрый доступ» (Quick access), close the app, then delete `Lotok.exe`
and the `%APPDATA%\Lotok` folder.
