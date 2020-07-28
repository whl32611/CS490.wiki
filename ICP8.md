# Introduction
For the ICP 8, we had to work with Node-red. The lecture explored some of the important nodes in node-red like switch node, change node, RBE node and Range node. We had to work with those for the ICP.
# Requirements
Node-Red
Process
# Change Node
The change node allows user to change a message payload or add new properties on the existing ones. To demonstrate this, like the lecture, we inserted an inject node with msg,payload hello. Then we inserted a switch node where the rule was to set msg.payload to "this is not being analyzed". Finally, we connect the change node with a debug node. 

![](C:\Users\mannix\Desktop\Change Node.png)

# Switch Node
For the switch node, we made a random number generator in node-red as shown in the lecture. For the random number Generator, we first inserted an inject node which would provide the time stamp. The inject node was then connected to a function node where we wrote a code for random number generation. The function node would then be connected to a switch node which would have 3 options, less than 49, equals to 50 and greater than 50. This would lead to 3 different debug nodes. 
![](C:\Users\mannix\Desktop\Random Number Generator)
# Range Node
The purpose of the range node is to linearly scale an input value. To demonstrate this, we had had three inject nodes that injected three seperate numeric values. These three inject would be linked to the same range node. The range node would then map the input range from 1 to 10 and to the target range of 0 to 255. 

![](C:\Users\mannix\Desktop\Range Node.png)
# RBE Node
The RBE (Report by exception) node passes data only when it has been changed. This works on both number and string. For the demonstration, we had two inject nodes with different values. Both these inject nodes were then connected to a RBE node. The RBE node had the condition to block the msg.payload unless the value changed. This node was then connected to a debug node to print out the result. With this demonstration, if we injected the same inject node in succession, it would only print out once then block the subsequent injection unless it was changed. 
![](C:\Users\mannix\Desktop\RBE Node.png)