# Project Information
![image](https://user-images.githubusercontent.com/8280756/155849608-08120d07-6f01-4557-907a-8b3bcf93dd5e.png)

## Local Files
Has various entries. On the right there is a indicator if a file is actually present or not. 

### Project Folder
> This shows the location of where the project file will be placed. If this is a new project, the location will be guessed based on the name of the loaded log file.

### Associated Log File
> This is the log file that is currently opened. If you are still opening the project, this will be a dropdown-list of possible log files found in the project folder.

### Local Video Link
> This show the location of the local video file that is used if present.

### Parse Rules File
> This show which [[Rules File|Rules Files]] is current associated with the project. If the current [[Engine|Engines]] supports rules, you can click on the button with three dots on the right to open the Rules Select Dialog box to change this value.

### Decryptor to use
> If the current [[Engine|Engines]] supports or requires different decryption values, the will be a dropdown-list where you can select a different value.

## Project Information

### Add Tags
> You can add tags to the project by typing values in the textbox and pressing enter or pressing the _Add Tag_ button. The textbox supports auto-complete based on parsed values once the file has been opened, or predefined values in the engine if opening.
> You can click on the tags to remove them from the list.

***

# Community Settings
![image](https://user-images.githubusercontent.com/8280756/155849614-7db8c60d-0e92-46f1-99dd-855d78726d68.png)

## Online Files

### Video URL
> You can put the URL pointing to a online copy of the video file in this textbox. If it's a supported URL type, this will also enable the download button to download the video locally. This is handy if somebody has send you only the project file.
> Currently supported as of this writing is YouTube, Google Drive and MEGA

### Capture Data URL
> You can put the URL pointing to a online copy of a project archive _(see community settings below)_ in this textbox. If it's a supported URL type, this will also enable the download button to download the video locally. This is handy if somebody has send you only the project file.
> Currently supported as of this writing is Google Drive and MEGA


## Actions
Next to the accolade next to the Create and Extract Archive buttons, this will show the current project archive file

### Create Archive
> If not archive is found, you can use this button to create a 7-zip file of the current project, excluding the video file(s). It will compress the entire project folder, and open Windows Explorer to that location when it's done.

### Extract Archive
> If you are opening a project without valid extracted log files, you can use this button to extract all files related to the project if a valid project archive is found.


_Note: The **Upload to YouTube** and **Upload Logs** functions are currently not implemented yet._

***

## Open / Save
> At the bottom-left there is the Open _(or Save if the project was already opened)_ button that will save the current settings to the [[Project File]].

## Copy Summary
> Pressing this button will copy a summary of the project to the clipboard. The used text format for this is ideal to paste in places like [Discord](https://discord.com/).
