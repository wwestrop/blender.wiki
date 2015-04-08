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

If you're used to Blender scripting, this will look very familiar to you. In principle, any layout code that you might use elsewhere in Blender could be used here - although of course things may or may not work out exactly as they would somewhere else. 

I'll show the code that is used to create the following simple example: 
![Image showing a simple example layout on the ribbon, consisting of one tab that holds four buttons](https://github.com/wwestrop/blender/blob/wiki/wiki/exampleTab.png)

To add tabs to the ribbon, we first add a panel which will hold the buttons. This is declared as a Python class deriving from `bpy.types.Panel`

```
class INFO_PT_Ribbon_ExampleTab(Panel):
    bl_space_type = 'INFO'
    bl_region_type = 'TOOLS'
    bl_category = "Label on the tab"
    bl_label = "Label on the panel (it's actually hidden, though)"
    bl_context = ""
```

There are a few things to note here:
- The name of the class - `PT` is used by [convention](https://github.com/wwestrop/blender/wiki/General-patterns#prefixes) to denote a Panel. As this panel lives within the info region, the `INFO_` prefix is also conventional. 
- Blender needs to know which region to add the panel to. This is the purpose of `bl_space_type`, and in this instance, the region occupied by our ribbon is called the "info" region. 
- `bl_category`. "Category" in Blender terminology is the name displayed on the tab (see [[here|Tabs]] for a fuller explanation)
- `bl_label`. This is the label that you see at the top of other vertically-oriental panels within Blender. It appears as a header, and it can be clicked to roll/unroll the panel. In the ribbon's case, this label isn't shown anywhere. 
- `bl_context` I'm currently not using this. However, it could sort-of be used to implement contextual tabs (it doesn't work very well as-is). For example, if set to `"objectmode"`, the tab is only visible in "object manipulation mode". If you enter "object edit mode" with the `Tab` key, the panel disappears. (I don't know the correct terminology for these modes). 

This class declaration can be repeated to create multiple tabs within the same region. 