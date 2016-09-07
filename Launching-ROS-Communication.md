This is the steps needed for starting communication with the BlueROV:
* Ensure that the host **yoga** can ping the host **odroid**.
* Login to the **odroid** host using: `ssh odroid@odroid`.
* Ensure that the host **odroid** can ping the host **yoga**.
* Start the master node using: `roslaunch rovexp_apps teleop_xbox.launch`.
* On the **odroid**, start the mavros node using `roslaunch bluerov bluerov_r1.launch`.