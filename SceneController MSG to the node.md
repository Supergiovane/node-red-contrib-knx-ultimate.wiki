# FLOW MESSAGE
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SceneController-MSG-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-SceneController-MSG-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-SceneController-MSG-to-the-node"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>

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


