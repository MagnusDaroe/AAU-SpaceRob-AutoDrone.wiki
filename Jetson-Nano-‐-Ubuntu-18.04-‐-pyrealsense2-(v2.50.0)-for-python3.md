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

# STEP 5:
- Kør følgende CMake command:

cmake ../ -DFORCE_RSUSB_BACKEND=ON -DBUILD_PYTHON_BINDINGS:bool=true - DPYTHON_EXECUTABLE=/usr/bin/python3.6 -DCMAKE_BUILD_TYPE=release -DBUILD_EXAMPLES=true -DBUILD_GRAPHICAL_EXAMPLES=true -DBUILD_WITH_CUDA:bool=true


# STEP 6:
- Stadig i mappen /home/librealsense-2.50.0/build køre følgende comando:
	make -j4
	
	NOTE:
		Det er en god ide at lukke alle andre programmer før denne comando køres, da den skal bruge meget RAM (hukommelse)!
		
		Hvis Jetson'en crasher, genstart og kør comandoen igen i build mappen. Dette gentages indtil at der opnåes 100%

# STEP 7:
- Stadig i mappen /home/librealsense-2.50.0/build køre følgende comando:
	sudo make install

# STEP 8:
- Tilføj følgende til bunden af .bashrc file (ellers skal disse køres hver gang en ny terminal åbnes):
`	export PATH=$PATH:~/.local/bin`
	`export PYTHONPATH=$PYTHONPATH:/usr/local/lib`
	`export PYTHONPATH=$PYTHONPATH:/usr/local/lib/python3.6/pyrealsense2`


# STEP 9:
- efter at have kørte comandoerne fra step 8, i terminalen eller føjet dem til .bashrc filen



