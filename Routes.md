# Routes
## Frontend
/login
/signup
/dashboard - current logged in user outstanding IOUs* 
/friendship/:friend_id - will show all owes between current user and friend* 
/group/:groupid - will show all owes within group* 
* (will have button to modal to create new owe)


## API Endpoints

### users

GET /api/users - returns the user information for the User Search feature

POST /api/users - sign up

### dashboard

GET /api/dashboard - returns dashboard for logged in user

(dashboard will have ability to create new owe in either a friendship or group by search, but that will then fire off the route under friendship or group)

### friendship page

GET /api/friends/:friend_id

POST /api/friends/:friend_id/owe

PATCH /api/friends/:friend_id - update status of an owe

### group page
GET /api/group/:group_id

POST /api/friends/:group_id/owe

PATCH /api/friends/:group_id - update status of an owe