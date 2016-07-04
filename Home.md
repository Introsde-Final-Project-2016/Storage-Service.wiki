Welcome to the Storage-Service wiki!

# Storage-Service
This Service collects all kind of necessary data from data-service and external services. While it uses SOAP technologies with data-service, it is using REST technologies with external services. Communication between them is made by using JSON messages. This service sends the data to Business-Logic and Process-Centric services by using JSON type message and REST technologies.

# Operations

https://afternoon-bayou-12442.herokuapp.com/

* introsde/user/getGoals - get all goals
* introsde/user/getOne - get random quote
* introsde/user/getDetail - get user details
* introsde/user/getBmi/{weight}/{height} - get bmi and other related data
* introsde/user/goalId/{goalid} - get goal by id
* introsde/user/getLifeStatus - get all life status data 
* introsde/user/getLS/{lsId} - get life status by id 
* introsde/user/updategoal/{goalId} - update goal by id
* introsde/user/updateLs/{LsId} - update ls by id

# Example JSON result of /introsde/user/getDetail
`{"idPerson":1,"gender":"Male","name":"Goksel","lastname":"Tolan","age":24,"email":"Gmail"}`

# To run the code
go to the folder in your terminal and run 
`ant start`


