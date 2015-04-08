It may be useful to give an overview of how this distribution differs from regular Blender in order to support the ribbon. If you don't care and just want to customise it, skip to the next section. 

#Broad overview of changes
This is semi-hidden, but if you drag down on the menu bar at the top, you will expose Blender's "info" window. This is a diagnostic console, or event log of sorts, and it looks like this:
![Image of info window expanded to show the log of actions taken](https://github.com/wwestrop/blender/blob/wiki/wiki/infoWindow.png) 

Essentially I've replaced this area of the screen with the ribbon. As the existing feature is hidden, the majority will never use it or even know it's there. If they did find it, it would probably be by accident, and cryptic coded text appearing in a graphical interface is bewildering and intimdating to a user that don't know what it means. It serves a purpose for power users, but these users would be equally capable of accessing this tool via another method (I'm considering a separate console window - but at this point, nothing is implemented)

I've added some changes so that when buttons and panels are added to this replaced region, they are presented more "ribonny". These changes are:

- Panels in the ribbon have a `type` of `PNL_NO_HEADER`. They don't display their label and are not collapsible. 
- I don't want some of the standard region behaviours for the ribbon
 - The ribbon cannot be split into sub-ribbons horizontally (I've removed the [AZones](https://github.com/wwestrop/blender/wiki/SpaceTypes#azone) with the new `preventRegionSplitting` field on `PanelType`)
 - I don't want the region to be vertically sizable. Perhaps in future allow for auto-hiding or changing the icon size, but there's no need for it to be continuously variable. 
 - Any region can be made to show the ribbon, by picking "info" from the view switcher menu. This could be adapted to place the ribbon on the bottom, or vertically up the sides of the window; but in the general case, placing it just anywhere doesn't work. 
 - The region's header (the bar underneath the ribbon containing the menu, layout and rendering options, and statistics) will be removed in future when all of its functions have been subsumed by the ribbon or placed elsewhere. 
- Changes to the panel layout code to work better on horizontal layouts (if the layout direction is `BUT_HORIZONTAL`). Currently many assumptions are made about the layout being vertically oriented.
 - If tabs are to be drawn, their orientation is also based on the area's layout direction
- A function `operatorButton` which creates buttons for [[Operators]]. It takes only the operator name and works out the rest from there. 
 - This function sets the new `UI_BUT_RIBBON_VISUAL` bit on the created button's `drawflag`. It behaves like a standard pushbutton, but changes the way the icon and text is presented visually. 

#Customising the ribbon
As mentioned above, the ribbon simply replaces the "info" region. As such it can be scripted in Python like most other pieces of UI in Blender. You can also do this in the C codebase, but it's much harder. There are plenty of Blender Python (bpy) tutorials on the web, however I find an easy way of working things out is to right-click on a UI element and select "View source". This will open a script editor within Blender, with the cursor already on the line that created your selected element. 

>This editor may very well be invisible. If so, use the view switcher widget to open it. (That's the thing that appears in the corner of each region and looks like this: ![](https://github.com/wwestrop/blender/blob/wiki/wiki/viewSwitcherWidget.png)

If you're used to Blender scripting, this will look very familiar to you. 