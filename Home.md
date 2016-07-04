Welcome to the Process-Centric-Service wiki!

# Process-Centric-Service
This service only works when there is Update operation. When request comes from the user service it updates the information by using REST technologies and JSON type messages.

# Operations

https://secure-refuge-96261.herokuapp.com/

* introsde/user/updategoal/{goalId} - update goal by id
* introsde/user/updateLs/{LsId} - update ls by id

# Example to put as JSON object to update lifestatus
`{"value":"165","measureName":"height"}`

# To run the code
go to the folder in your terminal and run 
`ant start`
