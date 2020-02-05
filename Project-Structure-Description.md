This is a document describing the structure of the project. It contains descriptions of the different modules, their purpose and their APIs. It also contains images showing the structure graphically.

The figure below shows the main cycle pipeline, which cycles through all the frames in the video. 
 # Overview
![Project Overview](https://i.imgur.com/efX3TGE.png)

# Details
## Displacement unit
**Main purpose:** get the (pixel) displacement of a point from one frame to the next

Its API would be on the form of `getPixelDisplacement(frame1, frame2)`, where frame1 and frame2 are sequential frames from the video. It can use OpenCV's implementation of Optical Flow to select good points to track, and retrieve their estimated new position in the next frame. 

It should be possible to track several points in the frame, in order to calculate average the average velocity over several points. This should reduce the significance of errors. Its output should therefore be _n_-dimensional arrays, where _n_ is the number of points that are tracked in the frame. 

Each element in the arrays will be a 2-dimensional vector on the form '(x-coordinate, y-coordinate)'. This signifies the position of the pixel in the image.  

## Conversion unit:
**Main purpose:** convert the pixel displacement to a displacement in a unit of measurement, e.g. meters

Its API would be on the form `getDisplacement(init_pos, new_pos)` where 'init_pos' and 'new_pos' are the _n_-dimensional arrays that are passed from the displacement unit. 

It will use some crazy stuff called a disparity map or somesuch and do some crazy ass calculations and math and stuff. Idk ask Kjetil. The point is that it should output a single _n_-dimensional vector where each element is the displacement in meters of each point.

## Velocity unit:
**Main purpose:** calculate the velocity, and pass it to the display unit

Its API should be on the form `getVelocity(displacement)`, where 'displacement' is the _n_-dimensional vector of displacements calculated by the conversion unit. It can use the fact that the video is recorded in 10 FPS, which means that the time between each frame is 0.1 seconds. From this, a velocity can be calculated.

Because the input vector can have displacements for _n_ points, the velocity should calculate the average of all the estimated velocities to find a global estimate, which is passed as a single float to the display unit.

## Display unit:
**Main purpose:** display the calculated velocity in a clean and understandable manner

Its API would be on the form `displayVelocity(velocity)`.

Clean and understandable is open for interpretation. One suggestion could be displaying the 2 images in sequence with the estimated velocity on the screen. This should then allow for the whole video to be played and the velocity continually updating. Could also add global statistics, like average velocity, errors etc.