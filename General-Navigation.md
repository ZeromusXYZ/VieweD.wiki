Below you can find a quick explanation on how to use the app.
You can check [[Opening Files]] on how to open a (new) project.

![Example Screenshot of VieweD with a loaded project](https://user-images.githubusercontent.com/8280756/232197423-13fde600-a0f6-4d6a-a0a0-a182b550c53c.png)

***

# Packet List
## The ListBox
This list show a overview of all parsed packet data. Each line in the list represents one parsed packet. You can navigate this list by just clicking in it, using arrow keys etc. list you would on any list box.
The shown name and color gives you a quick idea what the data is about. By default the left facing green arrow indicates data that is incoming (from the capture's perspective), and the blue right facing arrows are for outgoing. The background color is the same by default. You can change these colors in the [[Program Settings]] if you want.

## Video Icon
If there is a [[video linked|Video Link]] to the project, and the video window is open, it will also show a film-strip icon next to the direction arrows of the data that falls within the video's length.

## Sync Bar
If the data you are viewing supports what we call a ``Sync ID``, then on the right you will also see a _black bar_ of which packets are grouped together.

## Header Text
The rest of the ListBox's line consist of what we call the ``Header Text``. This generally includes, the capture timestamp, The direction as ``IN/OUT/UNK``, the related stream's short name _(if the project has multiple streams)_, the PacketID and the packet's name _(if applicable).
The exact format can be different depending on the [[Input Reader]] and [[Input Parser]] used.

## Popup Menu
You can right-click on a packet in the list to get a popup-menu with different options.

![Packet List Popup Menu](https://user-images.githubusercontent.com/8280756/232200533-10500e43-8bf9-4695-8570-b82e9d59ef4e.png)

The first item is simply a iteration of what you clicked on, the PacketID and name.
The following 5 entries are quick [[filter|Search and Filters]] options. The last option on the list will open the [[Rules Editor]] that is attached to the selected packet. If no rule is attached yet, it will ask you if you want to create one for it. Note that this will only work on full project, and not on things imported from clipboard.

# Field Grid View
Also called Field View, shows the results of the parsed data.

# Raw Data View

# Suggestions View
