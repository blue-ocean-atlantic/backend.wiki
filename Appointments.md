* ## POST /api/appointment/
Create a new appointment. Please provide the following information with the specified field names in the http post request body:  
> {  
>>    donor_id, - listing creator  
>>    receiver_id,  - user interested in doing the deal  
>>    listing_id, - the listing of interest  
>>    time  - appointment time  
> }    

If successful, a response with status code 201 and the new appointment info json object will be returned

***

* ## GET /api/appointments/user/:user_id
Given a user id, returns user's appointments (both as donor and receiver)  
Example: GET `/api/appointments/user/90` returns  
> [
> >     {
> >         "appointment_id": 1,
> >         "donor_id": 90,
> >         "receiver_id": 94,
> >         "listing_id": 1,
> >         "time": "2022-03-09T10:58:50.000Z"
> >     },
> >     {
> >         "appointment_id": 23,
> >         "donor_id": 90,
> >         "receiver_id": 100,
> >         "listing_id": 98,
> >         "time": "2021-09-01T01:25:03.000Z"
> >     }
> ]


