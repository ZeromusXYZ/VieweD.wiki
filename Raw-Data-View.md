![image](https://user-images.githubusercontent.com/8280756/231159006-f5bbebe5-0313-4e92-861c-6a61f8901947.png)

### Main Window
> This is located at the bottom-right of the window, and shows (decoded) raw data from the selected packet in the [[Packet List]].
Highlight color correspond to the same data in the [[Field Grid View]]

***

### Data Preview
![image](https://user-images.githubusercontent.com/8280756/231159828-6f1aea8b-305f-418a-ab8d-986db0de9769.png)
> When you make the program window large enough, then on the right of the raw data view there will be a area that shows possible data for the selected position instead the raw data view. You can move around the cursor inside the raw data, and it will show possible values based on entries in the [[Lookup Tables]] for this [[Engine|Engines]] and loaded file.
In the above example it confirms that the value at byte _0x21B33_ correlates to the value for the _PlayerId_ for player _Mahouko_ as represented in the custom saved fields _@players_ and _@actors_
This can be a very handy tool for finding and decoding unknown data if look-ups are created during parsing, or loaded from static sources.