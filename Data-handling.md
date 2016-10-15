## User
* Request  
 * user : user id
 * project : project id
 * parameter : param

* Response
 * return : return value

## Wisp

* Request  


* Response  

## Juggler

* Request  
  Function call is composed of user, project, function, params  
 * [To Wisp]  
 `function_call` : { "user" : "kim", "project" : "rune", "function" : function_object, "params" : [ "seoul", "kr", "nano" ], "validate" : true }  
 * [To Wisp]  
 `function object` : { "function_path" : path, "timestamp" : timestamp, "validation_required" : T/F}  

 Function call from Sentinel  
 * [From Sentinel]  
 `functionCallFromSentilen` :  { "user" : "kim", "project" : "rune", "function" : function_object, "params" : [ "seoul", "kr", "nano" ] } 
 * [From Sentinel]  
 `function_object` : {"uFid" : did, "function_path" : path, "revision_seq" : seq, "validation_required" : T/F}  
 
 ACK  
 * [To Sentinel]  

* Response  
 * [To Sentinel]  
 `responseOfFunctionCall` : {"functionResult" : result, "instanceState":str(instanceMonitor),"elapsedTime": strftime("%Y/%H/%M/%S",elapsedTime)}


## Sentinel  

* Request  
 * resolver : instance id

* Response  
 The function result contains resource state of instances and function result which the sentinel called  
 * [From Juggler]  
    `functionResult` : {"result" : "result of API", "instance_state" : system_state , "elapsedtime": "10.0"}  
    * system_state : You could see data it contains of  [#8](https://github.com/hoonkim/rune/issues/8)  
