Written 04-2024
This is a guide for getting pyrealsense2 (v2.50.0) for python3 to work on a Jetson Nano running Ubuntu 18.04. 
This will enable the use of the Intel Realsense T265 tracking camera with python. The T265 camera is only supported up to version v2.50.0.3812, with newer versions the camera will not work.



# 1) Download Source code:
Download the file "Source code (zip)" for Intel® RealSense™ SDK 2.0 (v2.50.0) from the following link:
https://github.com/IntelRealSense/librealsense/releases/tag/v2.50.0


# 2) Extract .zip flie:
Extract the 'librealsense-2.50.0.zip' file to the folder home


# 3) In extracted file create a dir called build:

Create a dir called build:

	mkdir ./librealsense-2.50.0/build

# 4) Cd into build and run CMake command:
Cd into the created build dir:

	cd ./librealsense-2.50.0/build

Run the following CMake command:

`cmake ../ -DFORCE_RSUSB_BACKEND=ON -DBUILD_PYTHON_BINDINGS:bool=true -DPYTHON_EXECUTABLE=/usr/bin/python3.6 -DCMAKE_BUILD_TYPE=release -DBUILD_EXAMPLES=true -DBUILD_GRAPHICAL_EXAMPLES=true -DBUILD_WITH_CUDA:bool=true`

If error occur try to run: `export CUDACXX=/usr/local/cuda/bin/nvcc` and then the command above again.





# 5) Still in the build dir, make -j4:
Still in the build dir (/home/librealsense-2.50.0/build), run the following command:

`make -j4`

But note:
* That this process requires a lot of memory. It is therefore recommended to close all other programs running.
* The process may result in the Jetson Nano crashing/freezing. If this happens repower the Jetson Nano and run the command `make -j4` again. Repeat this step until the command results 100% complete.
* If the process fails try to run the command `make -j4` again.

# 6) make install:
When the step 5 successfully has been completed run the following command (still in the build dir):

	sudo make install

# 7) Add to the .bashrc file
Add Run the following to add "export PATH=$PATH:~/.local/bin", "export PYTHONPATH=$PYTHONPATH:/usr/local/lib", and "export PYTHONPATH=$PYTHONPATH:/usr/local/lib/python3.6/pyrealsense2" the end of your .bashrc file:

	echo "export PATH=$PATH:~/.local/bin" >> ~/.bashrc
	echo "export PYTHONPATH=$PYTHONPATH:/usr/local/lib" >> ~/.bashrc
	echo "export PYTHONPATH=$PYTHONPATH:/usr/local/lib/python3.6/pyrealsense2" >> ~/.bashrc

# 8) Validate that the T265 camera can be detected:
To validate if the T265 camera can be detected lunch the Intel Realsense Viewer by running the following command:

`realsense-viewer`

If T265 camera can not be detected in the Intel Realsense Viewer program:
* Look for any error messages
* If an error message is visible: Click on the 3 dots to elaborate, and copy the suggested command for fixing the error into the terminal.
* Close the Intel Realsense Viewer program and go to step 9

# 9) Deal with python package restructuring:
Because your pyrealsense2 package is not necessarily in site-packages. You will fist need to identify where your pyrealsense2 is, by running the following command:

	python -c "import sys; print(sys.path)"

Mine was in "/usr/local/lib/python3.6/pyrealsense2"

Then copy the __init__.py file in your package's folder, by modifying (with the path found) and running the following command:

	sudo cp ~/librealsense-2.50.0/wrappers/python/pyrealsense2/__init__.py /usr/local/lib/python3.6/pyrealsense2/

# 10) Ready to use the T265 camera in python3 with pyrealsense2:
You should now be ready to use the T265 camera in python3 with pyrealsense2.

You could for example try to run the following python code. It will display the images from the to lenses side by side.
* You can quit the program by pressing the key "q".


`#Get images from T265 camera`

`# First import the library`
`import pyrealsense2 as rs`
`import numpy as np`
`import cv2`


`# Declare RealSense pipeline, encapsulating the actual device and sensors`
`pipe = rs.pipeline()`

`# Start streaming with requested configuration`
`pipe.start()`

`stop = True`
`try:`
    `while stop==True:`
        `frames = pipe.wait_for_frames()`
        `left_frame = frames.get_fisheye_frame(1)`
        `right_frame = frames.get_fisheye_frame(2)`
        `if left_frame:`
            `image_left = np.asanyarray(left_frame.get_data())`
            `image_right = np.asanyarray(right_frame.get_data())`
            `images = np.hstack((image_left, image_right))`
            `cv2.namedWindow('RealSense', cv2.WINDOW_AUTOSIZE)`
            `cv2.imshow('RealSense', images)`
            `key = cv2.waitKey(1)`
            `if key == 27 or key==ord('q'): # ESC or 'q'`
                `stop=False`

`finally:`
    `pipe.stop()`
