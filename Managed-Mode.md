In Managed Mode, the Module uses the Command Class API, offered by the Z-Wave JS lib.  
This mode is easy to start using, and will quickly get you up and running.

 - Locating the correct internal CC method, is taken care of by the module.
 - CC Support needs to be developed, to work with the Module.
 - Setting a value for a node, does not check if the value actually got updated.  
   It is down to the device to send an unsolicited value update.