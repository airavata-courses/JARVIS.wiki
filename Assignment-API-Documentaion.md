## API Output Standard
* Success:
```
{
    "status" : "success",
    "session_id"  : "", etc
}
```
* Failure:
```
{
    "status" : "error",
    "message"  : "" 
}
```

## DBAccess API
* http://localhost:8088/api/users/{id} - GET (fetch one user resource)
* http://localhost:8088/api/users  - POST (create new user)
* http://localhost:8088/api/users - GET (fetch all users)
* http://localhost:8088/api/users/{id} - DELETE (delete one user)
* http://localhost:8088/api/users/{id} - PUT (Update the user resource)
* http://localhost:8088/api/fetch_history - POST (Getting History data based on Logged in user)
* http://localhost:8088/api/post_history - POST (Entry and update in history table)

## DBAccess API - UPDATED
* http://localhost:8088/addUser (POST)- add user data 
* Inputs needed: {
    "user_unique_id" : "Snehal",
    "status" : 1,
    "modified_by" : 123,
    "modified_at" : " 2022-02-06 18:31:36"
}


* http://localhost:8088/addUserSearchRecord (POST) - add user history data 
* Input needed :
{
    "place_name" : "MN",
    "user_unique_id" : "Snehal",
    "data_link" : "C:temp",
	"searched_time" : "Hello",
    "location_searched_at" : " 2022-02-06 18:31:36"
}

* http://localhost:8088/getUserSearchHistory (GET)- add user history data
*Input Needed:{
    "user_unique_id" : "Snehal"
}



## Login API's
https://www.getpostman.com/collections/88b4fd5c61104463f5a3

- http://127.0.0.1/api/login
- http://127.0.0.1/api/logout
- http://127.0.0.1/api/signup

## Auth Server API's
https://www.getpostman.com/collections/e36f64b1787ffda3260d

- http://localhost/login_auth/login
- http://localhost/login_auth/verify_token
- http://localhost/login_auth/signup