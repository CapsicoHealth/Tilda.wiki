<-- [[Object Syntax|Tilda JSON Syntax: Objects]]

# Cloning



  * **name**: the name that will be appended to the main object's name, so that if a main object is called "Organization" and a clone is defined as "xxx", the new cloned object will be called "Organizations_xxx".
  * **description**: a mandatory description for the cloned object. The placer "?{}" can be used to copy the description of the main object, so that if the main object's description is "blah blah" and the clone defined "?{} - And re-blah", then the cloned object's description will be "blah blah - And re-blah". This is useful to reuse base descriptions, yet customize the final description that is relevant to the cloned object.


