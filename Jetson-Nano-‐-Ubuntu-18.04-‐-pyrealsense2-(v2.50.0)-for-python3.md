Written 04-2024
This is a guide for getting pyrealsense2 (v2.50.0) for python3 to work on a Jetson Nano running Ubuntu 18.04. 
This will enable the use of the Intel Realsense T265 tracking camera with python. The T265 camera is only supported up to version v2.50.0.3812, with newer versions the camera will not work.



# 1) Download Source code:
Download the file "Source code (zip)" for Intel® RealSense™ SDK 2.0 (v2.50.0) from the following link:
https://github.com/IntelRealSense/librealsense/releases/tag/v2.50.0


# 2) Extract .zip flie:
Extract the 'librealsense-2.50.0.zip' file to the folder home


# 3) In extracted file create a dir called build:
Cd into the extracted file:

	cd ./librealsense-2.50.0

Create a dir called build:

	mkdir /home/librealsense-2.50.0/build

# STEP 4:
- cd ind i mappen fra home:
	cd ./librealsense-2.50.0/build

# 4) Cd into build and run CMake command:
Cd into the created build dir:

	cd ./librealsense-2.50.0/build

Run the following CMake command:

cmake ../ -DFORCE_RSUSB_BACKEND=ON -DBUILD_PYTHON_BINDINGS:bool=true - DPYTHON_EXECUTABLE=/usr/bin/python3.6 -DCMAKE_BUILD_TYPE=release -DBUILD_EXAMPLES=true -DBUILD_GRAPHICAL_EXAMPLES=true -DBUILD_WITH_CUDA:bool=true


# 5) Still in the build dir, make -j4:
Still in the build dir (/home/librealsense-2.50.0/build), run the following command:

make -j4

But note:
* That this process requires a lot of memory. It is therefore recommended to close all other programs running.
* The process may result in the Jetson Nano crashing/freezing. If this happens repower the Jetson Nano and run the command `make -j4` again. Repeat this step until the command results 100% complete.
* If the process fails try to run the command `make -j4` again.

# 6) make install:
When the step 5 successfully has been completed run the following command (still in the build dir):

	sudo make install

# STEP 8:
- Tilføj følgende til bunden af .bashrc file (ellers skal disse køres hver gang en ny terminal åbnes):
`	export PATH=$PATH:~/.local/bin`
	`export PYTHONPATH=$PYTHONPATH:/usr/local/lib`
	`export PYTHONPATH=$PYTHONPATH:/usr/local/lib/python3.6/pyrealsense2`


# STEP 9:
- efter at have kørte comandoerne fra step 8, i terminalen eller føjet dem til .bashrc filen



