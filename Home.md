Welcome to the portProto wiki!

###  Scripts

* selector.cs - basic script that allows you to select a ship and also controls when the 'setPath' mode is active. This monobehavior class contains a 'selected' gameobject field as well as a gameobject list containing all selectables as well as a bool object selectormode which tells other classes when we wish to set a path and move an object. This selectormode will probably be more useful as a enum later.  This script is implemented in the game as a component of the 'masterController' object.  Which as it stands is an empty container for this script. 

* swipe.cs - another monobehavior, this one is poorly named.  If the selector class field sets setPath to true, then swipe will both draw and save (Vector3[]) a click-held drawn path (based on click ray hits with the 'waterCollider') and then call the appropriate shipController to initiate a move.  This script is implemented as a component of the pathTrail gameobject, which is outdated and originally used the trailRenderer component to draw paths.  

* pathAnimator.cs - this rather large script accomplishes the simple task of drawing the path read by swipe.cs.  The previous method included creating a cylinder object between each set of two points created by the path vector3 array.  The new implementation draws a simple quadrilateral containing two triangles and some width between each set of two points.  This method creates way less verts/tris and is much more malleable. The cylinder or 'tube' method can still be called but begins to kill performance easily.  This script is implemented as a component on each ship object. 

*  shipController.cs  - this monobehavior is tasked with all actual movement and control of ships (doesnt take direct input but it executes changes).  Its main function is to move ships along the path defined by swipe.cs.  It also controls the lighting which indicates that a ship is selected.  This script is implemented as a component on each ship object. 

