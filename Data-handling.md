## User
* Request
 > user : user id
 > project : project id
 > parameter : param

* Response
 > return : return value

## Wisp

* Request
 > 1 . Function Result
 > * [To Sentinel] 
 > 2 . 

* Response
 >  1 . 

## Juggler

* Request
 > 1 . function call is composed of user, project, function, params
 > * [To Wisp] function_call : { "user" : "kim", "project" : "rune", "function" : functionOjbect, "params" : [ "seoul", "kr", "nano" ] }
 > * [To Wisp] function : function object{ "uFid" : uid, "function_path" : path, "timestamp" : timestamp, "validation_required" : T/F} 

* Response
 > * [To Sentinel] function elapsed time : functionElapsedTime object { uFid, revisionSequence, time }
 > * [To Sentinel] instance resource state : resource state object { , , , .. }

 
## Sentinel

* Request
 * resolver : instance id

* Response
 > 1 . The function result contains resource state of instances and function result which the sentinel called  
 > * [From Wisp] functionResult : {"result" : "result of API", "instance_state" : system_state , "execution_time": "10.0"} 
 > * [From Wisp] system_state : You could see data it contains of  [#8](https://github.com/hoonkim/rune/issues/8)
