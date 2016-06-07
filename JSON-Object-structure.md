## 3DuF feature object structures

3DuF has the ability to output into SVG and JSON file formats. In the latter, it outputs parameters pertaining to the device as a whole, as well as a list of the layers, namely the flow and control layers. For a device consisting of two features in the flow layer and none in the control layer, for example, the JSON would look like the following:

{"name":"My Device","params":{"width":(int),"height":(int)},"layers":[{"name":"flow","color":"indigo","params":{"z_offset":(int),"flip":false},"features":{"(unique hash 1)":{object 1 data},"(unique hash 2)":{(object 2 data)}}},{"name":"control","color":"red","params":{"z_offset":(int),"flip":true},"features":{}}],"groups":[]}

The structure of the objects describing each of the different types of feature objects is as follows:

### Port

{"id":"(unique hash)","name":"New Feature","type":"Port","set":"Basic","params":{"position":[(int),(int)],"radius1":(int),"radius2":(int),"height":(int)}}


### CircleValve

{"id":"(unique hash)","name":"New Feature","type":"CircleValve","set":"Basic","params":{"position":[(int),(int)],"radius1":(int),"radius2":(int),"height":(int)}}

### Channel

{"id":"(unique hash)","name":"New Feature","type":"Channel","set":"Basic","params":{"start":[(int), (int)],"end":[(int),(int)],"width":(int),"height":(int)}}