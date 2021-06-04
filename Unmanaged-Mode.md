In this mode, the Module uses the Value API, offered by the Z-Wave JS lib.  
This mode is a little more involved, but is preferred by the Pro's

 - CC Support is only limited by what Z-Wave JS supports
 - Setting a value for a node, is followed up with a check, on the now updated value.
 - Complex values are not supported, i.e. you cant provide a [Duration](Object-Duration) for CC's that support a duration.
 - Payloads are generally larger