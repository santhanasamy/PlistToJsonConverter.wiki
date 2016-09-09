###PlistToJsonConverter

Simple java application to convert Plist to json.

Find the jar file present in the __release__ directory.
Execute the jar file with the input plist and output json file.

Ex: 
(java -jar source-plist-file-path resultant-json-file-path)

##Limitation
* Output json will be in the level of one.
* Directory name/key's will be appended to form the single key value pair.