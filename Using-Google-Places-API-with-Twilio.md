### 1. Twilio gets Inputted Query Data from User
Example --> "Kenka New York City" 

### 2. This response is stored *temporarily* in an "undocumentedResponses" collection on Firebase on the requesting User's Account 
Example --> Jack sends Twilio to Jane. Jane responds with "Kenka New York City". This response is saved under Jack's "undocumentedResponses" collection on Firebase 

### 3. Whenever the app is opened by User, it immediately checks to see if the "undocumentedResponses" collection in Firebase is populated. If it is, it will parse through it and do the following: 
3a. Creates web request
3b. Web Request returns JSON file 
3c. Get first value of the value set, store its value 
3d. Create Places custom object from Places class that was made 
3e. Save this on firebase and add a marker with appropriate coordinates

