### Purpose

The purpose of this project was to create a 3D game portraying aspects of WWI trench warfare.  Although I have met a lot of my objectives, I feel like I could have accomplished a much better looking and more interactive game had I spent my time more wisely.

### Statement

There have been many games that have portrayed open battlefields.  But few that
have portrayed the first world war and the dreads of trench warfare on the western front.

In this game, we will have a bird's eye view of a battlefield made up of hills,
multiple lines of trenches and other natural barriers. The user will navigate the terrain
by hovering over the screen using the W,A,S,D keys.  The objective of the game
will be to kill as many of the enemy as possible in a certain time limit. You will be able
to spawn units as well as shell specific targets at your enemy's trenches which will fall in
close to but random targets based on the changing direction of the wind.

To make the battlefield realistic, I will need to model craters from shelling using gouraud bump mapping[1].  My idea here is to start with a sandy coloured field and randomly create holes of different sizes to give the idea of craters.

Simulating the explosions of shells in enemy trenches will be quite a challenge.  I will not be simulating the fire, only the shockwave.  The targets will be indicated by the player.  However, deviations will be made based on random wind directions that change over time[2].  I will be using a collision detection algorithm for multiple 3D polyhedral objects[4].

### Technical Outline

To implement synchronized audio, I’ll be using the OpenAL library because it seems fairly easy to use and has a lot of documentation and support[6]
The soldier units being spawned will be puppets created using hierarchical rendering similar to what we did for assignment 3
I’ll be using OpenGL’s API for texture mapping to plaster image files onto different parts of the puppet[5]
I will be splitting the scene into a grid and making my puppets move forward one step per second automatically after being spawned

### Organization

All of the files are under the A5.  The project used A3’s final code as boilerplate, but most of the code is in A5.cpp and A5.hpp.  Thus the files to create the puppet from A3 are also here.

SceneNode.{cpp, hpp}, JointNode.{cpp, hpp}, GeometryNode.{cpp, hpp} - Used for hierarchical modelling for creating the soldier puppet.
Assets/puppet.lua - Contains the code for the puppet to be rendered as well as the missile. The puppet’s physical features can changed, but the id’s of the different body parts need to exist as is with their specific organization, since the program looks for those specific id names.
A5.{cpp, hpp} - Contains the bulk of the logic to create the game.

---

##Implementation

### Data Structures

To create an outline of the field, I imagined the field to be a series of 2D points on a caresian plane.  The x coordinates and z coordinates were spaced equally based constants that determined the length and width of the field and how many segments would be in the x and z direction respectively.  The y was perturbed to be able to create hills and trenches on the field(Figure 1).  The 2D array of vec3’s called fieldArray holds the points to map the field.  The array fieldTriangesArray holds the points generated from fieldArray to create the triangles to make the field.

The program also has the following constants that could be changed to create the field:
* _FIELD_LENGTH_X - Length of field in the x direction_   
* _FIELD_LENGTH_Z - Length of field in the z direction_   
* _FIELD_SEGMENTS_X - Number of segments in the x direction_   
* _FIELD_SEGMENTS_Z - Number of segments in the z direction_   

Note: you can find these fields in A5.hpp

[[https://github.com/aamunye/Storm-of-Steel/blob/master/img/f1.png]]

**Figure 1**

### Keyframe based animation - using a Linear system

There are 2 objects being animated.  The puppet of the soldier moving from left to right, and the rocket shell that’s flying from right to left.  Both of these objects are in the Assets/puppet.lua file.  The same process of hierarchical modeling used in A3 was reused to model the 2 objects.  The rocket shell was hierarchically lower than the puppet, so it was rendered after the puppet.  When the ‘shellRoot’ node was detected in the node traversal, the animation matrix was applied to it.

Note: you can find the rocket and puppet in Assets/puppet.lua.  The top half models the puppet and the bottom half the rocket.

### Physics Engine

When the spacebar is pressed, the puppet appears on the left side of the plane with the z-coordinate FIELD_LENGTH_Z/2 and moves from left to right with a constant x velocity until it reaches the right edge of the field or is hit by the missile.  It calculates the y position by finding the y-coordinate of the closest point on the field.  Thereby it tracks the curvature of the field, however the puppet jumps up and down abruptly since it is only looking for the closest field position.  Had the program instead looked for the closest triangle and interpolated the y position by finding a point inside the triangle, then the animation would be smoother.

When you click on a point on the field, the rocket appears and will target a point close to the position on the field that was clicked, but with randomly generated offsets in the x and z directions between in the range [-FIELD_LENGTH_X/7,FIELD_LENGTH_X/7] and [-FIELD_LENGTH_Z/7,FIELD_LENGTH_Z/7] respectively.  A number of components went into animating the rocket movement.  As well as following a trajectory, the rocket spins on its own z direction and tips up and down based on its current position on the trajectory.  The shellTimeInterval variable is used to calculate the current position of the rocket.  It starts at 0 when a position on the field is clicked, and it stops and disappears the rocket, when the rocket collides with either the field or the puppet.

Most of the code for positioning the shell is in A5::shellMat() in A5.cpp.  The trajectory of the rocket follows the shape of a parabola.  Using the current shellTimeInterval value and a speed constant that can be changed, we calculate the rocket’s movement in the x direction.  We then use this x-offset to calculate the y-position and z-positions.  To calculate the z position, we find the x-offset with respect to the ratio between the xDistance and zDistance.  So,   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img src="http://latex.codecogs.com/png.latex?currentZ%20%3D%20%5Cfrac%7BxDistance%7D%7BzDistance%7D%20%5Ccdot%20currentX">

[[https://github.com/aamunye/Storm-of-Steel/blob/master/img/f2.png]]

**Figure 2**

To find the current y position, we construct a parabola that starts at (dx,dy) = (0,0), goes up and ends at (xDistance,0).  So given a gravitational constant g>0, we start with the parabola,

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img src="https://latex.codecogs.com/png.latex?y%20%3D%20-g%5Ccdot%20x%5E%7B2%7D">

[[https://github.com/aamunye/Storm-of-Steel/blob/master/img/f3.png]]

**Figure 3**


We then move the curve to the right by xDistance/2 to get,

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img src="http://latex.codecogs.com/png.latex?y%20%3D%20-g%5Ccdot%20%28x-%5Cfrac%7BxDistance%7D%7B2%7D%29%5E%7B2%7D" />

[[https://github.com/aamunye/Storm-of-Steel/blob/master/img/f4.png]]

**Figure 4**

Next, we shift up by the the y at x=0 to get,

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img src="http://latex.codecogs.com/png.latex?y%20%3D%20-g%5Ccdot%20%28x-%5Cfrac%7BxDistance%7D%7B2%7D%29%5E%7B2%7D%20+%20g%5Ccdot%28%5Cfrac%7BxDistance%7D%7B2%7D%29%5E2">


[[https://github.com/aamunye/Storm-of-Steel/blob/master/img/f5.png]]

**Figure 5**


Lastly, we determine the angle by which to rotate the rocket.  The rocket start horizontally, with the head pointed to the left end of the field.  The rotation occurs in the x direction of the rocket’s torso.  We can take the first derivative of the above formula to obtain the slopes at each x, and then we can use that to figure out how much to rotate the rocket’s torso.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img src="http://latex.codecogs.com/png.latex?%7By%7D%27%20%3D%20-2%20g%5Ccdot%28x-%5Cfrac%7BxDistance%7D%7B2%7D%29%5E2">   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img src="http://latex.codecogs.com/png.latex?%5Ctheta%20%3D%20%5Carctan%20%28%7By%7D%27%29">   

where y’ is the slope(y/x) at any given x and Θ is the angle by which to rotate the rocket’s torso.

Note: You can find the code for the motion of the shell in the A5::shellMat() function in A5.cpp.

### Static Collision Detection

This was implemented to detect the collision between the centre of the rocket’s warhead and each individual triangle on the field.  This was done using bounding boxes.  To calculate the box around the warhead, the current centre of the warhead was determined and a buffer of a certain value was given to make a cube around the point.  So given a warhead at point (x,y,z) and a buffer sz around the point, we can create a cube from the two points (x-sz,y-sz,z-sz) and (x+sz,y+sz,z+sz).  To determine the box around the triangle, the smallest and largest x’s, y’s and z’s were determined, and the points A and B were determined such that A had the smallest x,y, and z coordinates and B had the largest x,y, and z coordinates.

After finding the bounding boxes, we need to determine if the two boxes intersect or not.  To do that, we need to check that the x lengths, y heights, and z widths all intersect between the warhead’s cube and the triangle’s box.

To determine if the x’s intersect given 2 boxes A and B, we check if any of the following conditions are true:

* <img src="http://latex.codecogs.com/png.latex?A.lowerX%20%5Cleq%20B.lowerX%20%5Cleq%20A.higherX">
* <img src="http://latex.codecogs.com/png.latex?A.lowerX%20%5Cleq%20B.higher%20%5Cleq%20A.higherX">
* <img src="http://latex.codecogs.com/png.latex?B.lowerX%20%5Cleq%20A.lowerX%20%5Cleq%20B.higherX">
* <img src="http://latex.codecogs.com/png.latex?B.lowerX%20%5Cleq%20A.higher%20%5Cleq%20B.higherX">  

If any of these 4 conditions are true, then A and B’s x collide.  If A and B’s x, y, and z’s collide, then A and B collide.

Note: The code for static collision detection can be found between lines 907-934 in A5.cpp.


### Dynamic Collision Detection

The process of detecting collisions between the soldier puppet and the rocket’s warhead is similar to that of static collision detection as described above.  A bounding box was created around the rocket’s warhead and the puppet, and if the x’s, y’s, and z’s intersect then a collision is detected and both the warhead and the puppet disappear.

Note: The code for dynamic collision detection can be found between lines 839-905 in A5.cpp.

### Sound(synchronized)

My objective for sound was to have a couple of songs playing in the background including “Mad World” by Gary Jules[7].  In addition I would have had sound effects for the moving missile[8] and explosions after collision detection[9].  I tried using OpenAL and irrKlang[10], but wasn’t successful in getting either of them to work consistently.  I ran into problems linking these APIs in the premake4.lua file.  For reference, I do still have some code in premake4.lua, A5/premake4.lua and A5.cpp from my attempts at integrating sound into the project.

Note: You can find some commented out code in A5.hpp between lines 22-50, and A5.cpp between lines 57-64.

---

##Bibliography

[1] Ernst, I., et al. "Gouraud bump mapping." Proceedings of the ACM SIGGRAPH/EUROGRAPHICS workshop on Graphics hardware (pp. 47-53). ACM, 1998.   
[2] Millington, Ian. "4.1 Particle Physics Engine - Ballistics" Game Physics Engine Development: How to Build a Robust Commercial-grade Physics Engine for Your Game. Amsterdam: Morgan Kaufmann, 2010. N. pag. Print   
[3] http://www.opengl-tutorial.org/intermediate-tutorials/tutorial-16-shadow-mapping/   
[4] Canny, John. "Collision detection for moving polyhedra." Pattern Analysis and Machine Intelligence, IEEE Transactions on 2 (1986): 200-209.   
[5] http://web.engr.oregonstate.edu/~mjb/cs553/Handouts/Texture/texture.pdf   
[6] https://ffainelli.github.io/openal-example/   
[7] https://www.youtube.com/watch?v=ECUrx_HHN2E   
[8] https://www.youtube.com/watch?v=1qUN59Oebe0    
[9] https://www.youtube.com/watch?v=ka7nDPgsiTY    
[10] http://www.ambiera.com/irrklang/    