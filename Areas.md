# Area system
From version 2.5.0 and onward, Ambience Mini comes with a client-side-based system for configuring named areas which can be used for selecting which music to play. If the mod is installed on the server, it is also possible to share areas among players.

There are three *area views*, `Off` (for hiding areas, the default), `Selection` (for editing existing areas), and `Construction` (for creating new areas), which can be cycled through by pressing `Home` (or whatever key you rebind it to). 

![Three area views](images/ThreeViews.png)

The table below shows the key bindings used for area configuration.

| Binding            | Default Key | Description |
|--------------------|-------------|-------------|
| Toggle area view   | `Home`      | Toggle between `Off`, `Area Selection`, and `Area Construction` views. |
| Confirm            | `Insert`    | Select an area or confirm the dimensions of an area. |
| Cancel             | `Delete`    | Cancel the construction or editing of an area. |

## Constructing a new area
To construct a new area, first activate the `Area Construction` view. All your areas, shared areas, and public areas will new be visible, and you will see a white translucent box whereever you look (within a distance of 40 blocks). Simply look at where you want the area to start and press the "confirm" key (by default, `Insert`), then look to at where you want the area to end and press confirm again. You can, always press the "cancel" key (by default, `Delete`) to deselect the start point of the area.

As shown in the image below, selecting the two points of an area creates a white box where the area will be and opens a confirmation menu for the creation of the area. Here you must enter the name and ownership information for the area. Area names can have up to 50 characters and there are four kinds of ownership. 

1. **Private:** The area can only be seen by the owner and is stored in the world itself *(requires server support)*.
2. **Shared:** The area be seen by all players but can only be edited by the owner. The area is stored in the world itself *(requires server support)*.
3. **Public:** The area does not have an owner and can be seen, edited, and even claimed by other players. The area is stored in the world itself *(requires server support)*.
4. **Local:** The area is stored separately on the Minecraft client (outside of the world data) meaning only the exact client which created the area can see it *(works even with no server support)*.

From here, you can press "Save" in the area menu to save the area, "Cancel" to discard the area, and "Edit bounds" to change the size of the ares (see the "Resizing an area" section further below).

![Construct area](images/ConstructArea.png)

## Editing or deleting an existing area
To edit an existing area, first activate the `Area Selection` view. All your areas, shared areas, and public areas will new be visible and by looking at an area (within 40 blocks), you will see a pup-up or overlay with the name and owner of the array, in addtion to the looked-at area changing color. Press confirm (`Insert`) when looking at an area to open the area menu for that area. *You can only edit public, local, and your own areas.* Existing areas can be deleted from this menu as well.

You can now edit the area as you see fit. When satisfied, press "Save" to persist the changes. Press the "Cancel" button in the menu to discard all changes.

![Resizing an area](images/EditArea.png)

## Resizing an area
Pressing the "Edit bounds" button in the area menu will close the menu and allow you to select individual sides/faces of areas for resizing. To start resizing, first look at the side/face you want to resize and press "Confirm" (`Insert`). Then look to the point you want to extend the area to and press "Confirm" again. If you change your mind, you can always press "Cancel" (`Delete`) to stop the resizing.

To confirm the new size of the area, *look away* from the area and press "Confirm". This will reopen the area menu and leave the area with its new size. The changes will naturally only persist after pressing "Save".

![Resizing an area](images/ExtendArea.png)

## Area save locations
For reference, these are the locations at which areas are saved. An area file is created for each dimension that contains one or more areas, and these area files are in JSON format. These files have names of the form `[dimension_name].areas.json`.

**Client storage:**
```
- .minecraft
  - am_local  // Save location for local areas.
    - sp      // Multiplayer
    - mp      // Singleplayer
  - saves
    - world
      - am_storage  // Save location for private, shared, and public areas
      
```

**Server storage:**
```
- server
  - world
    - am_storage  // Save location for private, shared, and public areas
```
