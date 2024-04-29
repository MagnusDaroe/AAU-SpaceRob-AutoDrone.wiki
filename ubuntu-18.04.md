Guide til at få pyrealsense2 til python3 til at funger, så man kan bruge T265 på Jetson Nano.


# STEP 1:
- Download filen "Source code (zip)" til Intel® RealSense™ SDK 2.0 (v2.50.0) fra følgende link
	-https://github.com/IntelRealSense/librealsense/releases/tag/v2.50.0

	NOTE:
		Intel Realsense T265 er kun suportet i versionerne til og med v2.50.0.3812, ved nyere versioner vil T265 ikke fungere!

# STEP 2:
- Udpak .zip filen i mappen Home

# STEP 3:
- opret en Build mappe i /home/librealsense-2.50.0/ med følgende comando:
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



