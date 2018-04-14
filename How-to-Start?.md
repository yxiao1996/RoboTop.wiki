## How to Start?

* This note is intended written for future upper-layer engineers involved in Robocon at BIT, other readers are also welcomed

* This repo contains code which I written mainly in spring 2018, used accompanied with a STM32F407 microcontroller as lower-layer controller

* the task of controlling our robot is divided into two main part: upper-layer(ROS, Python, OpenCV...), lower-layer(Timer interupts)

* in one sentence, the upper-layer controller perform tasking planning and generate control message for lower-layer

* to start, please clone this repo first(in case you do not know how to clone):
    
    cd [where you always coding]

    git clone https://github.com/yxiao1996/RoboTop.git

* compile the code with catkin_make:

    cd RoboTop/catkin_ws

    catkin_make

* set up ROS environment:

    cd RoboTop

    source environment.sh
