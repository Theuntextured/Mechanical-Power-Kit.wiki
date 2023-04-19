Below is an example of a rotating material (ExampleContetn/Materials/M_Wood):

![image](https://user-images.githubusercontent.com/69459631/233073592-cf4a7a3c-1233-408c-a58c-2ba7045bfe7f.png)

In order for a material to rotate, it should include the "MF_RotatingMaterial" function. 

To use it, connect "Normal" to the normal node and the offset to the "World Position Offset". Then, create vector parameters called "AxisDirection" and "Pivot" exactly (naming these differently will cause the rotation handling to not work). Then create a scalar parameter called RPM. Connect these as shown in the image and customize your material as you wish.

**WARNING** Attempting to use additional normal or WPO information may result in visual artifacts. Only do this if you know what you're doing.