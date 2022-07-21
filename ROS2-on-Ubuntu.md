# In this tutorial, we will explain how to install ROS2 on Ubuntu and some other concepts related to the installation process

## The First concept you must know is **Docker**
**Docker** is a service that provides portable stand-alone containers that come bundled with pre-installed software packages.


***

## Docker Installation
Now, we need to install Docker by following the link below and choosing the appropriate version for your system: https://docs.docker.com/get-docker/

- after you had installed Docker, open the terminal window within Ubuntu and write the command `mkdir new_folder` to create a new folder.

- now you need to pull Docker container which comes already with ROS2 and This docker container comes from [this GitHub repository](https://github.com/Tiryoh/docker-ros2-desktop-vnc)
`sudo docker pull /tiryoh/ros2-desktop-vnc:foxy`
- after that we need to start the docker container and mount the folder on it `sudo docker run -it -p 6080:80 -v /new_folder --name ros2_new_folder tiryoh/ros2-desktop-vnc:foxy`

## TurtleBot3 Installation

-Click the menu icon in the very bottom left of the container.
to do that **Go to System Tools -> LX Terminal.**

- now download TurtleBot3 >> `mkdir -p ~/turtlebot3_ws/src` >>` cd ~/turtlebot3_ws` >> `wget https://raw.githubusercontent.com/ROBOTIS-GIT/turtlebot3/ros2/turtlebot3.repos `>> `vcs import src < turtlebot3.repos`

- you may need to wait till TurtleBot3 downloads into the container.

- Compile the source code using the following command `colcon build --symlink-install`

- to see the environment variables follow up these commands: 
`echo 'source ~/turtlebot3_ws/install/setup.bash' >> ~/.bashrc`
`echo 'export GAZEBO_MODEL_PATH=$GAZEBO_MODEL_PATH:~/turtlebot3_ws/src/turtlebot3/turtlebot3_simulations/turtlebot3_gazebo/models' >> ~/.bashrc`
`echo 'export TURTLEBOT3_MODEL=waffle_pi' >> ~/.bashrc`
`source ~/.bashrc`

- Compile the source code using the following command `colcon build --symlink-install`

