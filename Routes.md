# Routes
## Frontend
/login

/signup

/dashboard - current logged in user outstanding IOUs* 

/friendship/:friendId - will show all owes between current user and friend* 

/group/:groupId - will show all owes within group* 
* (will have button to modal to create new owe)


## API Endpoints

### user related backend routes

get "/search", to: "users#search" - returns the user information for the User Search feature

POST /api/users - sign up

### owe related backend routes

GET /api/owes - returns owes for logged in user
GET /api/owes/:friendId - returns owes between logged in user and friend
POST /api/owes - create owe

(dashboard will have ability to create new owe in either a friendship or group by search, but that will then fire off the route under friendship or group)

### payment related backend routes

POST /api/:oweId/payment - create payment under specific owe

### friendship related backend routes

GET /api/friends/:friend_id

POST /api/friends/:friend_id/owe

### group related backend routes
GET /api/group/:group_id

POST /api/friends/:group_id/owe