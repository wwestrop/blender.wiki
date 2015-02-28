Blender does not use a third party UI toolkit, all controls and layout are drawn manually with OpenGL. Various conditionally-compiled pieces handle differences between operating systems. Hopefully you'll never need to go that low-level. 

Many (perhaps the majority?) of controls are implemented as buttons. Pushbuttons obviously, but radio buttons, sliders, collapsible panels, the splash screen, etc, etc, are all implemented as buttons, just drawn differently. 

#The drawing pass
"Drawing" is a bit of a misnomer and I spent a long time struggling because of misconceptions I had about how this worked. 

Consider, for example the `draw` function pointed to by `ARegionType` or `PanelType` (and probably many more). I was expecting this to `draw` to function analogously to `Paint` in GDI applications. This paints the visual representation of the control onto the window surface, as expected. But these painted visuals are not just static images; they respond to being clicked on. This is because as well as physically painting the controls onto the screen, the drawing function also registers them with the window manager. 

This is done by adding them to several linked lists. Every control you add contains a `next` and `prev` pointer - these link controls to their peers and in this way every control within a region can be traversed. As well as the controls linking to eachother, they are also added to a linked list of items within `uiBlock`, and a uiBlock itself also has `next` and `prev` pointers to chain together all the blocks in a region. You'll see this pattern quite a lot, at least in the UI code. The event manager will walk these chains in response to user inputs to find the relevant control. 

Every time the display needs to update an area, these `draw` functions are called again. This means as well as repainting, the whole structure described above is torn down and recreated every time. 