### Document ownership: @torisdream
***

# Default Database setting
## If you want change setting for specific table, please notify reason to members.

 - DB: Mysql (current version 5.5.50) -> Will be change MariaDB

 - Encode: utf8mb4 (for supply special charset - ex. mobile emoji)
 - Table collation: utf8mb4-general-ci
 - Engine: InnoDB (for row-locking)
***

#Database request API (http)


***
## request path: /getUser << not use this
function name: __getUser  
argument: json format   
    
    email: user email
    password: user password
    
***    

***
## request path: /getAuth  << use this
function name: __loginProc  
argument: json format  

    email: user email
    password: user password(plain text)
    
pass return value: user object  
fail return value: None  
***

***
## request path: /getProject
function name: __getProject  
argument: json format   

    "cond": condition json array
***

***
## request path: /getProjectList
function name: __getProjectList  
argument: json format   

    "user_id" : user id(index)
    
pass return value: project list for target user  
fail return value: None  
***

***
## request path: /addProject
function name: __addProject  
argument: json format   

    "user_id" : user id(index)
    "project_name": project name
    
pass return value: last_insert_id (project index)  
fail return value: None  
***

***
## request path: /getFunction
function name: __getFunction  
argument: json format   

    code_id: code id(index)

pass return value: function object  
fail return value: None  
***

***
## request path: /getFunctionList
function name: __getFunctionList  
argument: json format   

    project_id: project id(index)

pass return value: function object list for target project  
fail return value: None  
***

***
## request path: /addFunction
function name: __addFunction  
argument: json format   

    project_id : project id(index)
    code_name: code_name
    code_area: code(real code, plain text)

pass return value: last insert id  
fail return value: None  
***

***
## request path: /updateFunction
function name: __setFunction  
argument: json format   

    code_id: target code id(index)
    project_id : project id(index)
    code_name: code_name
    code_area: code(real code, plain text)
    
pass return value: None  
fail return value: None     
***

#Database specification
 - Rune (Default schema for manage)
  - wisp_list 
  - wlsp_log