## 3DuF feature object structures

3DuF has the ability to output into SVG and JSON file formats. In the latter, it outputs parameters pertaining to the device as a whole, as well as a list of the layers, namely the flow and control layers. For a device consisting of two features in the flow layer and none in the control layer, for example, the JSON would look like the following:

{"name":"My Device","params":{"width":(int),"height":(int)},"layers":[{"name":"flow","color":"indigo","params":{"z_offset":(int),"flip":false},"features":{"(unique hash 1)":{object 1 data},"(unique hash 2)":{(object 2 data)}}},{"name":"control","color":"red","params":{"z_offset":(int),"flip":true},"features":{}}],"groups":[]}

The structure of the objects describing each of the different types of feature objects is as follows:

### Port

{"id":"(unique hash)","name":"New Feature","type":"Port","set":"Basic","params":{"position":[(int),(int)],"radius1":(int),"radius2":(int),"height":(int)}}


### CircleValve

{"id":"(unique hash)","name":"New Feature","type":"CircleValve","set":"Basic","params":{"position":[(int),(int)],"radius1":(int),"radius2":(int),"height":(int)}}

### Via

{"id":"(unique hash)","name":"New Feature","type":"Via","set":"Basic","params":{"position":[(int),(int)],"radius1":(int),"radius2":(int),"height":(int)}}

### Channel

{"id":"(unique hash)","name":"New Feature","type":"Channel","set":"Basic","params":{"start":[(int), (int)],"end":[(int),(int)],"width":(int),"height":(int)}}

### Chamber

{"id":"(unique hash)","name":"New Feature","type":"Chamber","set":"Basic","params":{"start":[(int), (int)],"end":[(int),(int)],"borderWidth":(int),"height":(int)}}

### DiamondReactionChamber

{"id":"(unique hash)","name":"New Feature","type":"DiamondReactionChamber","set":"Basic","params":{"flowChannelWidth":(int),"chamberLength":(int),"orientation":(char),"position":[(int),(int)],"chamberWidth":(int),"height":(int)}}

An example of a full JSON output is given below:

{"name":"My Device","params":{"width":75800,"height":51000},"layers":[{"name":"flow","color":"indigo","params":{"z_offset":0,"flip":false},"features":{"92a652b0-2741-11e6-8a1e-ab9e1161cdff":{"id":"92a652b0-2741-11e6-8a1e-ab9e1161cdff","name":"New Feature","type":"Port","set":"Basic","params":{"position":[20000,10000],"radius1":1380,"radius2":1380,"height":1100}},"957be0e0-2741-11e6-8a1e-ab9e1161cdff":{"id":"957be0e0-2741-11e6-8a1e-ab9e1161cdff","name":"New Feature","type":"Port","set":"Basic","params":{"position":[40000,10000],"radius1":1380,"radius2":1380,"height":1100}},"a77ec780-2741-11e6-8a1e-ab9e1161cdff":{"id":"a77ec780-2741-11e6-8a1e-ab9e1161cdff","name":"New Feature","type":"CircleValve","set":"Basic","params":{"position":[30000,10000],"radius1":1400,"radius2":1200,"height":800}},"aaed8870-2741-11e6-8a1e-ab9e1161cdff":{"id":"aaed8870-2741-11e6-8a1e-ab9e1161cdff","name":"New Feature","type":"Channel","set":"Basic","params":{"start":[20000,10000],"end":[30000,10000],"width":410,"height":100}},"acf5db90-2741-11e6-8a1e-ab9e1161cdff":{"id":"acf5db90-2741-11e6-8a1e-ab9e1161cdff","name":"New Feature","type":"Channel","set":"Basic","params":{"start":[40000,10000],"end":[30000,10000],"width":410,"height":100}}}},{"name":"control","color":"red","params":{"z_offset":1200,"flip":true},"features":{}}],"groups":[]}