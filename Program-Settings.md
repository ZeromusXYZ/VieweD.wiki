# Overview of VieweD Program Settings menu
_File -> Program Settings_

## General
![image](https://user-images.githubusercontent.com/8280756/155842822-ea4f3e67-ee25-4d0d-8913-4384aba6d2a6.png)

***

### Program Settings

**Ask before creating a new project file** _(recommended on)_
> If checked, the program will ask before creating a new project file when it wants to save project data after opening a non-project log file. When not checked, it will always create a project file near the opened log file.

**Pre-Parse loaded packet data** _(recommended on)_
> When enabled, you will be able to search by whatever string is in the [[Field Grid View]]. This will slow loading, and use more memory, but will greatly help with data analysis.

**Allow parser to show more debugging information** _(recommended off)_
> When enabled, will show VERY detailed info in the [[Field Grid View]] about what the parsers are doing while analyzing data. This will also output to debug console if you are running from within a debugger. This setting is only useful for debugging complex rule files.

### Video Linking Settings

**Auto-open video window on load** _(recommended off or local files only)_
> This does exactly what it says. If there is a video linked in a opened project, it will auto-open the video window. Possible extra open options are to only do this for local files, or also for streamed files

### Miscellaneous Settings

**Use External Text Editor for editing parser files** _(recommended off)_
> When enabled, this will launch a external plain text editor when editing non-rule-based parse files.

**Also show hex data for strings**
> Does what it says, if enabled will also show hex data for string in the [[Field Grid View]] for engines that support it.

***

## Packet List
![image](https://user-images.githubusercontent.com/8280756/155843957-753b2962-38a4-40bc-afb5-ecf301d40a3c.png)

**Packet List Style**
> In this grid you can click on the colored button to change the colors used in the [[Packet List]]. This should be pretty straightforward what color is used for what, except maybe the synced values. Synced is related to the packet sync value of packets, where packets with the same sync (send at the same time) will be marked together by a bar on the right side of the list.

**Arrow Style**
> Select which style of arrows you want to see in the [[Packet List]]. Plain text, colored arrows or transparent arrows. If you customized colors, you might want to use plain text or transparent arrows for a more pleasing look.

**Custom Font**
> The upper button on the bottom-right is the fond select button. Click it to customize the font used in the [[Packet List]]. It is recommended to use a fixed-size font for this.

**Dark Mode Colors**
> You can press this button to fill in a per-defined dark-mode color pallet. Do note that this only applies to the [[Packet List]], and not to the application itself (that would be handled by the OS instead)

***

## Data Views
![image](https://user-images.githubusercontent.com/8280756/155844259-a649da77-9390-485d-8df6-51698a473e78.png)

### Field Grid
**Field Grid Colors**
> Here you can set text colors for fields in the [[Field Grid View]]. The colors are used in order for each parsed field. Click the button to change the color.

**Number of colors**
> The slider sets how many different colors you want to be used for field values

**Custom Font**
> Click the button with the font name to change what font you want to use inside the [[Field Grid View]]

### Raw Data View

**Custom Font**
> Click the button with the font name to change what font you want to use inside the [[Raw Data View]]

***

## Engine Specific Settings Tabs
At the end of the tabs there will be settings tabs of all loaded [[Engines]].
