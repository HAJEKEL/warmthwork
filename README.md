Docker:
If you want to see the graphical applications, you can open it directly, you might need to run first:
xhost +local:

you can open it in your browser with:
If you remove --network=host from the devcontainer.json. 
Then you can go to localhost:6080 and then you can type in the default password: vscode


Lesson 1: 
This lesson was about running the following two nodes:
ros2 run demo_nodes_cpp talker
ros2 run demo_nodes_cpp listener
To show that they can communicate. 
You can use rqt_graph to display the communication. 