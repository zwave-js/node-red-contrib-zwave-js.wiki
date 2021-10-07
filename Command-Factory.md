The `cmd-factory` node is used to formulate messages which are ready to be sent to your Z-Wave device nodes. Messages output from this node should be passed directly to the Input of a `zwave-device` or `zwave-js` node.

### Setup

The node can formulate messages to a Z-Wave device using either [Value API](https://github.com/zwave-js/node-red-contrib-zwave-js/wiki/Value-API) or [CC API](https://github.com/zwave-js/node-red-contrib-zwave-js/wiki/CC-API). Little to no knowledge of the inner workings of Z-Wave JS are needed in order to use this node.

Generally it is recommended to use the `CCAPI` option, as it is simpler to put together the commands.

**Command Class** 

Please choose the `CC` which you would like to control (see the UI on your device to learn which it supports). Choose the `Method` which corresponds to the message you are wanting to send.

`Await Result (Get)` should be checked when you are polling the Z-Wave device for it's current state.

If the JSONata expression in `Force Update` evaluates to anything but `undefined` then the Z-Wave JS library will poll the device for a current status after the command has been sent. Use this option if you have a device which seems to ignore your CCAPI messages.

**Command Parameters**

`Node` - this field should evaluate to an integer which will determine to which node the output message is sent. This may evaluate to `undefined` if you are sending to a device node set to `Specific Node`, `Multicast`, or `Multiple Nodes`.

`Endpoint` - this field should evaluate to an integer which matches your device endpoint.

`Params` - this field should evaluate to an array containing the parameters for your selected `Method` under **Command Class**. Click the link "View Parameter Definition" for details on how the specific Params array should be formatted for this message.