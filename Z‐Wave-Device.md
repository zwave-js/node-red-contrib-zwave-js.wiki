This node allows you to target a specific device, for both sending and receiving.  
Whilst the main [Z-Wave JS](Z‐Wave-JS) node, can do it all, only 1 instance of the main node can be deployed.

This node however, can be used in multiple places.  
This node will require the instance of the main [Z-Wave JS](Z‐Wave-JS) node in a deployed state.  

To set the node of interest, simply double click, and select the node ID from the drop down.  
When sending commands to this node, you can omit the `node` property in your messages, which you will read upon later.

![Z-Wave Device](https://raw.githubusercontent.com/zwave-js/node-red-contrib-zwave-js/main/FilterNode.PNG)

