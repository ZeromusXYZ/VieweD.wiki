# Overview of VieweD Program Settings menu
_File -> Program Settings_

## General
![image](https://user-images.githubusercontent.com/8280756/155842822-ea4f3e67-ee25-4d0d-8913-4384aba6d2a6.png)

### Program Settings

**Ask before creating a new project file** _(recommended on)_
> If checked, the program will ask before creating a new project file when it wants to save project data after opening a non-project log file. When not checked, it will always create a project file near the opened log file.

**Pre-Parse loaded packet data** _(recommended on)_
> When enabled, you will be able to search by whatever string is in the Field Grid View. This will slow loading, and use more memory, but will greatly help with data analysis.

**Allow parser to show more debugging information** _(recommended off)_
> When enabled, will show VERY detailed info in the Field Grid View about what the parsers are doing while analyzing data. This will also output to debug console if you are running from within a debugger. This setting is only useful for debugging complex rule files.

### Video Linking Settings

**Auto-open video window on load** _(recommended off or local files only)_
> This does exactly what it says. If there is a video linked in a opened project, it will auto-open the video window. Possible extra open options are to only do this for local files, or also for streamed files

### Miscellaneous Settings

**Use External Text Editor for editing parser files** _(recommended off)_
> When enabled, this will launch a external plain text editor when editing non-rule-based parse files.

**Also show hex data for strings**
> Does what it says, if enabled will also show hex data for string in the Field Grid View for engines that support it.

