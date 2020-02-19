This is a document describing the structure of the project. It contains descriptions of the different modules, their purpose and their APIs. It also contains images showing the structure graphically. 

The program is structured into specialized modules. This may be a bit overkill just for velocity estimation, but it will allow for easier generalization and extension of the project scope later (e.g. implementing some other measurement in addition to velocity), as well as a more clean environment for working in parallell (with everything in a single Python file git commits could be more messy).

The figure below shows the program cycle for a velocity estimation use case. It is a single cycle generating one velocity estimate from two sequential frames. For an entire video, the cycle will run until all sequential frames have been processed.
  
 # Program cycle - velocity estimation use case
![Program cycle](https://i.imgur.com/lOE3B3X.jpg)

# Details
## image_functions module
### Main purpose 
Retrieve raw data from the frames. In the case of velocity estimation we need a function to get the displacement of pixels.

### API
`get_pixel_displacement(img1, img2)` - Gets the displacement of points in the image between two consecutive frames.

**Parameters**
* `img1`, `img2`: two consecutive grayscale frames

**Returns**
* `init_pos`, `new_pos`: N x 2 Numpy arrays. Initial and new positions of _N_ tracked points. Each position is defined by a tuple (pixel_pos1, pixel_pos2)

## data_processing module
### Main purpose 
Process the raw data retrieved from the frames. In the case of velocity estimation this means calculating a velocity estimate from the displacement of points.

### API
`get_velocity(img1, img2)` - Returns a velocity estimate and error for the frames.

**Parameters**
* `img1`, `img2`: consecutive grayscale frames from video sequence. Each frame is represented by a list on the format `[image grayscale, image metadata]`. The metadata is a list of numbers as defined in the `dataformat.txt` file in the `oxts` folder. 

**Returns**
* `velocity_estimate` : float 
* `error` : float

## display module:
### Main purpose 
Display any relevant data, minimum the velocity estimate.

### API
`display_velocity(img1, img2)` - Outputs the velocity estimate for the frames.

**Parameters**
* `img1`, `img2`: consecutive grayscale frames from video sequence. Each frame is represented by a list on the format [image grayscale, image metadata]. The metadata is a list of numbers as defined in the `dataformat.txt` file in the `oxts` folder. 

**Returns**
* `void`


## velocity_estimation (main) module
### Main purpose 
Program entry point. If project scope is extended, `velocity_estimation()` could be just one of many functions the program can perform.

### API
`run()` - Loops through the frames of a video sequence, initiating the cycle.

**Parameters**
* none

**Returns**
* void