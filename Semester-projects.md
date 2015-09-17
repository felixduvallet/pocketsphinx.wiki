
Getting set up with ros pocketsphinx:

    cd /path/to/workspace
    cd src
    git clone git@github.com:felixduvallet/pocketsphinx.git
    cd /path/to/workspace
    catkin_make

    source devel/setup.bash
    roslaunch pocketsphinx robot_voice_control.launch