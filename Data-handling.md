## User side
* Request
 > user : user id
 > project : project id
 > parameter : param

* Response
 > return : return value

## Juggler side

* Request
 > function call is composed of user, project, function, params
 * function_call : { "user" : "kim", "project" : "rune", "function" : functionOjbect, "params" : [ "seoul", "kr", "nano" ] }
 * function : function object{ "uFid" : uid, "function_path" : path, "timestamp" : timestamp, "validation_required" : T/F} 

* Response
 > * [To Sentinel] function elapsed time : functionElapsedTime object { uFid, revisionSequence, time }
 > * [To Sentinel] instance resource state : resource state object { , , , .. }

 
## Sentinel side

* Request
 * resolver : instance id

* Response
 > * The function result contains resource state of instances and function result which the sentinel called 
 >  * [From Wisp] functionResult : {"result" : "result of API", "instance_state" : system_state , "execution_time": "10.0"}
 >  * [From Wisp] system_state : You could see data it contains of  [#8](https://github.com/hoonkim/rune/issues/8)
