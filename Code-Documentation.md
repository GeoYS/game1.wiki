# Current Directory Structure
* All the client code is in _client_ in the root directory.
* All test related code in in _tests_ in the root directory.
* The remaining code in the root directory is server/node code

# Client
Code is split into states. 

# Server
Client interface defined in server.js. Interface calls route the user requests to the manager objects. These in turn digest the action and return relevant information to the client.

