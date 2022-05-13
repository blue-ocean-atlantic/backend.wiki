* ## GET /api/user/:id
> Given a user id, returns user information
> Example: GET `/api/user/1` returns
>>{  
>>>    "user_id": 1,  
>>>    "username": "fscotter0",  
>>>    "first_name": "Don",  
>>>    "last_name": "Scotter",  
>>>    "zipcode": "60604",  
>>>    "email": "fscotter0@netlog.com",  
>>>    "photo_url": "https://randomuser.me/api/portraits/men/38.jpg",  
>>>    "ratings": [3, 4, 5]  
>>}  

***

* ## POST /api/user/
Create a new user. Please provide the following information with the specified field names in the http post request body:  
> {  
>     first_name,  
>     last_name,  
>     username,  
>     password,  
>     email,  
>     zipcode  
> }  
If successful, a response with status code 201 and the new user info json object will be returned
***

* ## PUT /api/user/:user_id
Example: `PUT /api/user/1`  
Update user information of user_id. Please provide the following updated information with the specified field names in the http post request body:  
> {  
>     first_name,  
>     last_name,  
>     username,  
>     email,  
>     zipcode,  
>     photo_url,  
>     biography  
> }  
If successful, the new updated user info json object will be returned
