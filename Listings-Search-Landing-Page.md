# GET /api/listings/
GET /api/listings/?zipcode=&query=&radius=&count=&latitude=&longitude  
Returns the listings search given parameters provided by the url query parameters, search results sorted by distance 

Query strings:
* zipcode - location focus point - required 
* latitude - location focus point - optional  
* longitude - location focus point - optional  
* radius - search radius in miles - optional  
* count - number of search results returned - optional
* query - search query string - optional  

Please note that if latitude and longitude are provided, the api will use that instead of zipcode to calculate distance. 

Example: GET `/api/listings?zipcode=92648&radius=10&count=10&query=ca` returns  
> [  
>>     {  
>>         "listing_id": 1,  
>>         "donor_id": 90,  
>>         "type": "swap",  
>>         "title": "Caprice",  
>>         "description": "Quisque id justo sit amet sapien dignissim vestibulum. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Nulla dapibus dolor vel est. Donec odio justo, sollicitudin ut, suscipit a, feugiat et, eros.",  
>>         "zipcode": "92648",  
>>         "longitude": -118.0127534,  
>>         "latitude": 33.6781963,  
>>         "image_url": "http://dummyimage.com/249x100.png/5fa2dd/ffffff",  
>>         "donor_email": "ptolomei2h@multiply.com",  
>>         "donor_avatar_url": "https://randomuser.me/api/portraits/women/43.jpg",  
>>         "distance": 0  
>>     },  
>>     {
>>         "listing_id": 12,  
>>         "donor_id": 13,  
>>         "type": "swap",  
>>         "title": "Grand Caravan",  
>>         "description": "Duis bibendum, felis sed interdum venenatis, turpis enim blandit mi, in porttitor pede justo eu massa. Donec dapibus. Duis at velit eu est congue elementum.",  
>>         "zipcode": "92648",  
>>         "longitude": -118.0127534,  
>>         "latitude": 33.6781963,  
>>         "image_url": "http://dummyimage.com/155x100.png/dddddd/000000",  
>>         "donor_email": "dhardwayc@nytimes.com",  
>>         "donor_avatar_url": "https://randomuser.me/api/portraits/women/25.jpg",  
>>         "distance": 6.452992131209806    
>>     }
> ]
