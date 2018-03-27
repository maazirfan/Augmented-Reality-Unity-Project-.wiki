Hi this project is created in Unity 3d by using C#
Without using any AR API or SDK created Augmented Reality Marker less Application.

> By following simple steps you can make your own Augmented Reality Application by using Unity

1. Create a Unity project , set your camera position to 0,3.39,0
2. Add 3d plane which you are going to used it as ground and set its position values to 0,0,0 and same for rotation and then 
   on scale 23,23,23
3. You will see in view camera window your plane (ground)  
4. Unchecked it mesh rendered component because we want user to see a open world through camera. 
5. Now right click on camera and add 3d plane,which is a child of camera,and set it positions 0.01999991,0.14,8.42 and then 
   on Rotation 0.8791, 270 , 90 and on scaling set it 1 , 1 , 1
6. To show some object in open world you need to add some 3d object for this purpose i am using unity default character to 
   use this right click on project import package > characters after extraction go on prefab use third person controller, 
   and place it in your scene over ground plane.
7. Now the tricky part which make your normal app into AR yes the piece of code 