## Node Red Command Prompt Install.
Installing into Node Red, via a command prompt is fairly straightforward.

1. CD into the `.node-red` directory (this is usually `%home%/.node-red`)
1. Then install via npm

`cd /home/pi/.node-red`  
`npm install node-red-contrib-zwave-js`

You will need to restart node-red, for the nodes to be picked up.

If the `.node-red` directory, resides in the home folder for root (`/root`)
you will need to sudo the npm command  `sudo npm install node-red-contrib-zwave-js`

Evan if you have entered into a sudo context via `sudu su`  
`npm` I find doesn't pick up the root context, unless the process is executed with sudo
