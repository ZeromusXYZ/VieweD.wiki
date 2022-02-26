![image](https://user-images.githubusercontent.com/8280756/155845845-e317f8ca-7ec7-48e2-8209-4a2ef68f3c7c.png)

### Main Window
> This is located at the bottom-right of the window, and shows (decoded) raw data from the selected packet in the [[Packet List]].
Highlight color correspond to the same data in the [[Field Grid View]]

### Show Original Data
> When you enable this checkbox, the view will show the source data (not decoded) that is used for this packet. For text-based parsers this will be the original text block, for binary parsers this will be a raw hex representation of the data instead.

### Position
> This shows where the cursor currently is inside the raw data view. The value between the brackets is the byte number to which this represents.

### Copy Source
> When you press this button, the contents of the raw data view text box will be copied to clipboard in plain text format. This can be useful to share packet data for engines that support paste from clipboard

***

### Data Preview optional section
![image](https://user-images.githubusercontent.com/8280756/155846214-ab99c2dd-7b73-4024-a884-b30be11cfd4f.png)
> When you make the program window large enough, then on the right of the raw data view there will be a area that shows possible data for the selected position instead the raw data view. You can move around the cursor inside the raw data, and it will show possible values based on entries in the [[Lookup Tables]] for this [[Engine|Engines]] and loaded file. In the above example it confirms that the value at byte _0x24_ correlates to the value for the _PlayerId_ for player _Nenon_ as represented in the custom saved fields _@players_ and _@actors_
This can be a very handy tool for finding and decoding unknown data if look-ups are created during parsing, or loaded from static sources.