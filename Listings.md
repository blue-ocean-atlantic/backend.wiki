* ## GET /api/listing/:id 
Returns the listing information of the given listing id, and also some information of the listing creator (referred to as "donor")  
Example: GET `/api/listings/active/90` returns  
> {  
>>     "listing_id": 1,  
>>     "donor_id": 90,  
>>     "receiver_id": 27,  
>>     "type": "swap",  
>>     "title": "Caprice",  
>>     "description": "Quisque id justo sit amet sapien dignissim vestibulum. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Nulla dapibus dolor vel est. Donec odio justo, sollicitudin ut, suscipit a, feugiat et, eros.",  
>>     "category": "Nunc nisl.",  
>>     "condition": "Donec diam neque, vestibulum eget, vulputate ut, ultrices vel, augue.",  
>>     "available_date": "2021-05-11T06:24:05.000Z",  
>>     "images_urls": [  
>>         "http://dummyimage.com/249x100.png/5fa2dd/ffffff"  
>>     ],  
>>     "zipcode": "92648",  
>>     "longitude": -118.0127534,  
>>     "latitude": 33.6781963,  
>>     "completed": false,  
>>     "completed_time": null,  
>>     "createdAt": "2022-05-13T15:54:19.832Z",  
>>     "donor": [  
>>         {  
>>             "user_id": 90,  
>>             "username": "ptolomei2h",  
>>             "first_name": "Delphine",  
>>             "last_name": "Tolomei",  
>>             "zipcode": "60078",  
>>             "email": "ptolomei2h@multiply.com",  
>>             "photo_url": "https://randomuser.me/api/portraits/women/43.jpg",  
>>             "ratings": [2,2]  
>>         }  
>>     ]  
> }  


***

* ## GET /api/listings/active/:donor_id  
Returns the active listings of current user (user_id passed as donor_id)  
Example: GET `/api/listings/active/90` returns
>[  
>>     {  
>>         "listing_id": 1,  
>>         "title": "Caprice",  
>>         "description": "Quisque id justo sit amet sapien dignissim vestibulum. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Nulla dapibus dolor vel est. Donec odio justo, sollicitudin ut, suscipit a, feugiat et, eros.",  
>>         "images_urls": [ "http://dummyimage.com/249x100.png/5fa2dd/ffffff" ]  
>>     },   
>>     {   
>>          ...  
>>     },
>>     ...      
>]

***

* ## GET /api/listings/completed/:donor_id  
Returns the completed listings of current user (user_id passed as donor_id)  
Example: GET `/api/listings/completed/90` returns
>[  
>>     {  
>>         "listing_id": 1,  
>>         "title": "Caprice",  
>>         "description": "Quisque id justo sit amet sapien dignissim vestibulum. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Nulla dapibus dolor vel est. Donec odio justo, sollicitudin ut, suscipit a, feugiat et, eros.",  
>>         "images_urls": [ "http://dummyimage.com/249x100.png/5fa2dd/ffffff" ]  
>>     },   
>>     {   
>>          ...  
>>     },
>>     ...      
>]

***

* ## GET /api/listings/received/:donor_id  
Returns the completed listings of current user where user is the receipient in the listing (user_id passed as receiver_id)  
Example: GET `/api/listings/received/90` returns
>[  
>>     {  
>>         "listing_id": 1,  
>>         "title": "Caprice",  
>>         "description": "Quisque id justo sit amet sapien dignissim vestibulum. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Nulla dapibus dolor vel est. Donec odio justo, sollicitudin ut, suscipit a, feugiat et, eros.",  
>>         "images_urls": [ "http://dummyimage.com/249x100.png/5fa2dd/ffffff" ]  
>>     },   
>>     {   
>>          ...  
>>     },
>>     ...      
>]

***

* ## POST /api/listing/
Create a new listing. Please provide the following information with the specified field names in the http post request body:  
> {  
>     donor_id, - the user id of the listing creator
>     type,  
>     title,  
>     description,  
>     available_date,  
>     zipcode,  
>     images_urls, - optional  
>     longitude, - optional  
>     latitude, - optional  
>     category, - optional  
>     condition - optional  
> }  
If successful, a response with status code 201 and the new listing info json object will be returned

***

* ## PUT /api/listing/:listing_id
Example: `PUT /api/listing/1`  
Update listing information of listing_id. Please provide the following updated information with the specified field names in the http post request body:  
> {  
>     donor_id,   
>     type,  
>     title,  
>     description,    
>     available_date,  
>     zipcode,  
>     images_urls,  
>     longitude,  
>     latitude,   
>     category,   
>     condition   
> }  
If successful, the new updated user info json object will be returned

***

* ## PUT /api/listing/:listing_id/completed
Example: `PUT /api/listing/1/completed`  
Mark listing of listing_id as completed. Please provide the following updated information with the specified field names in the http post request body:  
> {  
>     receiver_id,  
>     completed_time  
> }  
If successful, the new updated user info json object will be returned

