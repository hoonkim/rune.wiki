## User side
* Request
 > user : user id
 > project : project id
 > parameter : param

* Response
 > return : return value
 > 

## Juggler side

* Request
 > function call : user, project, function, params 

   { "user" : "kim", "project" : "rune", "function" : functionOjbect, "params" : [ "seoul", "kr", "nano" ] }
 > function : function object{ "uFid" : uid, "function_path" : path, "timestamp" : timestamp, "validation_required" : T/F} 

* Response
 > function elapsed time : functionElapsedTime object { uFid, revisionSequence, time }
 > instance resource state : resource state object { , , , .. }

 
## Sentinel side

* Request
 > resolver : instance id

* Function Result