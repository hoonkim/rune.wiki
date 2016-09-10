## User side


## Juggler side

* Request
 > function call : user, project, function, params 

   { "user" : "kim", "project" : "rune", "function" : functionOjbect, "params" : [ "seoul", "kr", "nano" ] }
 > function : function object{ uFid, functionPath, revisionSequence, validationRequired} 

* Response
 > function elapsed time : functionElapsedTime object { uFid, revisionSequence, time }
 > instance resource state : resource state object { , , , .. }

 
## Sentinel side