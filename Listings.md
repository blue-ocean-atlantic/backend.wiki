* ## GET api/listings/active/:donor_id  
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

* ## GET api/listings/completed/:donor_id  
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

* ## GET api/listings/received/:donor_id  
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
