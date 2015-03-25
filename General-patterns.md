Here are some general patterns I've picked up. Hopefully if you see them, this may give you a better idea at what's going on and assist debugging. 

##idname
A lot of components will have a string, referred to as an `idname`. There will then be functions for looking up items based on their `idname`. I gather this is mainly a way to allow C and Python to interoperate without Python having direct access to parts of the C code. With raw raw C, if you wanted to share objects, I imagine you'd just you'd store a pointer to the object somewhere other parts of the code can access. Examples are `PanelType`, `wmOperatorType`, menus, and a few more. Therefore, this name is important, and so is spelling it right! 

##Linked lists
Lots of Blender's structures are stored in doubly-linked lists. A lot of structs have a `ListBase` member which simply contains two `void*` (i.e. untyped) pointers pointing the next and previous elements, and blender provides functions for manipulating lists of this type, such as `BLI_addtail`, `BLI_addhead`, `BLI_pophead`, etc. So don't be surprised if you see `prev` and `next` pointers everywhere! 

##Prefixes
A lot of the functions in the codebase have prefixes to indicate what area they relate to. Unfortunately, there doesn't seem to be a definitive list, but here are some I've found: 
