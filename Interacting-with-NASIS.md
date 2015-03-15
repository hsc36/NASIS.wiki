## Gateway Interaction - RESTful API Endpoints
### node_id

- #### list
 * _**GET**_: Returns a list of Rocket/Launcher IDs for the given Node.

- #### command
 * _**GET**_: Returns the Command for a Node, if there is one available.
 * _**POST**_: Posts a new Command for a Node. 
    * Check: `{'command':'check'}` Runs a system health check.
    * Launch: `{'command':'launch'}` Launches the Node's Rockets.
 * _**DELETE**_: Removes the Command for a Node.

- #### status
 * _**GET**_: Returns the Status for a Node, if there is one available.
 * _**POST**_: Posts a new Status for a Node. 
    * Check: `{'status':'checking'}` 
    * Launch: `{'status':'launching'}` 
 * _**DELETE**_: Removes the Status for a Node.

- #### response
 * _**GET**_: Returns the Response for a Node, if there is one available.
 * _**POST**_: Posts a new Response for a Node. 
    * Response: `{'response':{_DATA_}}`  
 * _**DELETE**_: Removes the Status for a Node.

- #### flight_data
 * _**GET**_: Returns all of the Flight Data for a Node, if it is available.
 * _**POST**_: Enables the Addition of Flight Data for a Node. 
    * ABC: `{'ABC':'ABC'}` 
 * _**PUT**_: Adds a new point of Flight Data.
    * ABC: `{'ABC':'ABC'}` 
 * _**DELETE**_: Removes the Flight Data for a Node.
- #### /from=_X_&to=_Y_
 * GET

- #### log
 * a
 * b