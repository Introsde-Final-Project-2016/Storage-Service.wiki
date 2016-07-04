Welcome to the Storage-Service wiki!

# Storage-Service
This Service collects all kind of necessary data from data-service and external services. While it uses SOAP technologies with data-service, it is using REST technologies with external services. Communication between them is made by using JSON messages. This service sends the data to Business-Logic and Process-Centric services by using JSON type message and REST technologies.

# Operations

* https://afternoon-bayou-12442.herokuapp.com/introsde/user/getGoals - get all goals
* https://afternoon-bayou-12442.herokuapp.com/introsde/user/getOne - get random quote
* https://afternoon-bayou-12442.herokuapp.com/introsde/user/getDetail - get user details
* https://afternoon-bayou-12442.herokuapp.com/introsde/user/getBmi/{weight}/{height} - get bmi and other related data
* https://afternoon-bayou-12442.herokuapp.com/introsde/user/goalId/{goalid} - get goal by id
* https://afternoon-bayou-12442.herokuapp.com/introsde/user/getLifeStatus - get all life status data 
* https://afternoon-bayou-12442.herokuapp.com/introsde/user/getLS/{lsId} - get life status by id 
* https://afternoon-bayou-12442.herokuapp.com/introsde/user/updategoal/{goalId} - update goal by id
* https://afternoon-bayou-12442.herokuapp.com/introsde/user/updateLs/{LsId} - update ls by id

# Example JSON result of /introsde/user/getDetail
`{"idPerson":1,"gender":"Male","name":"Goksel","lastname":"Tolan","age":24,"email":"Gmail"}`


