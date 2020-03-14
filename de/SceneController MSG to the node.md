# FLOW MESSAGE

The Scene Controller node reacts primarly to KNX telegrams and rely to that to recall and save scenes.<br/>
You can, however, recall and save scenes by sending a msg to the node.

**RECALL A SCENE** <br/>
<pre>
// Example of a function that recall the scene
msg.recallscene = true; 
return msg;
</pre>

**SAVE A SCENE** <br/>
<pre>
// Example of a function that saves the scene
msg.savescene = true; 
return msg;
</pre>


