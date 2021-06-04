Before you continue:  
This is a self contained Z-Wave driver for Node Red, it will not work along side the Z-Wave add-on for Home Assistant.  

If however, you use the Node Red add-on, and want Z-Wave to be managed from with-in Node Red, then continue below. 

  - Do not attempt to install this node, via the palette menu.
  - Edit the Node Red add-on configuration as below (specifically  **system_packages** and **npm_packages**)
  - Restart the add-on/Node Red - and you should be ready to go.  

```yaml
system_packages:
  - make
  - python3
  - g++
  - gcc
  - linux-headers
  - udev
npm_packages:
  - serialport
  - node-red-contrib-zwave-js
```