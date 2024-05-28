Nice to have commands:<br>
Disable firewall:<br>
sudo ufw disable<br>

source ro2<br>
source /opt/ros/foxy/setup.bash<br>

Source install<br>
source install/local_setup.bash<br>

## create a bash script

	nano ~/.bashrc
 
insert at the button of the file:

	fc() {
	    cd &&INSERT PATH&&
	    source /opt/ros/ROSDISTRO/setup.bash
	    source install/local_setup.bash
	    echo "Commands executed successfully."
	}
 Now when "fc" is typed in the terminal, the terminal is ready to perform ros2 operations.

###Example for jetson nano

`fc() {`
    `cd AAU-SpaceRob-AutoDrone/`
    `source /opt/ros/dashing/setup.bash`
    `source install/local_setup.bash`
    `echo "Commands executed successfully."`
`}`







