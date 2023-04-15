# Project Information
![image](https://user-images.githubusercontent.com/8280756/231851987-426e7f9c-bde1-41c6-b2b4-6592219ca630.png)

## Files
Has a overview of the current project file, which data log file is used and what video is linked (if any)

### Project file
> This shows the location of where the project file will is placed.

### Log file
> This is the log file that is currently opened. Packet data is read from this file.

### Video file
> This show the location of the local video file that is used by the video player if available.

## Input settings
Has information about how to read the log file.

### Input reader format
> This is the [[input reader|Input Reader]] that is used to convert the log file format into raw data that can be used by VieweD. This should normally be auto-detected, and can't be changed.

### Parsing engine
> This is the engine used to [[parsed|Input Parser]] the raw data created by the [[input reader|Input Reader]]. 

### Rules
> This show which [[Rules File|Rules Files]] is current associated with the project. You can open this drop-down combo box to change which rules file you want to use. The one indicated with ``>>`` is the currently active one. Changing this will reparse the project. Depending on the engine used, it might be that not everything gets updated correctly until you fully close and re-open the project.

### Decryption Key Name
> The current [[Engine|Engines]] requires decryption keys (engine specific), the currently used one will be shown here. These are tied to the [[Rules Files]]

## Project Information

### Add Tags
> You can add tags to the project by typing values in the textbox and pressing the _Add Tag_ button. You can click on the tags to remove them from the list.

***

# Community Settings
![image](https://user-images.githubusercontent.com/8280756/231855771-1eacfef7-53fb-426b-9ae3-7733a006680e.png)

## Description
> Here you can add a description for this project.

## Online files

### Project download URL
> You can put the URL pointing to a online copy of a project archive in this textbox. If it's a supported URL type, this will also enable you to use the download button to download the archive itself. This is handy if somebody has send you only the project file.
> Currently supported as of this writing is Google Drive, Dropbox, MEGA and any URL that doesn't normally have a custom download page.

### Video URL
> You can put the URL pointing to a online copy of the video file in this textbox. If it's a supported URL type, this will also enable you to use the download button to download the video locally. This is handy if somebody has send you only the project file, or if you didn't download the video during a import.
> Currently supported as of this writing is Youtube, Google Drive, Dropbox, MEGA and any URL that doesn't normally have a custom download page.

## Markup Language
> The ``Copy Summary`` button here can be used to copy this project's meta-data to the clipboard. The used text format is the markup language used by [Discord](https://discord.com/). You can use the checkboxes next to the button to include more or less information. By default it will include the name, the URL to download the archive, and the video URL.
