**1. Determine APIs to use [2 hours]**
 - Research messaging APIs. Determine best one to use. [1 hour]
 - Research map data API (Google Places, Foursquare, Yelp). Determine best one to use. [1 hour]

**2. Set up Firebase [10 hours]**
- Create new app + connect with iOS app [0.5 hours]
- Create logic + structure for data [9.5 hours]
  - How do we authenticate each user?
  - How do we store the data attached to each user in a way that other users can pull that information?
  - How do see which users in Firebase are part of a user's contacts?
  - How do we save data to combine Map Data API + Messaging API? Does this happen on backend?
- Manually add sample data that we can use to practice querying

**2. Set up chatbot [10 hours]**
- Figure out how to verify phone number sign up
- Figure out how to send messages
- Figure out how to parse the responses
- Figure out how to save the data to Firebase in the right way. 
    - We have to make sure that the way we save the data allows us to use API.
    - We have to make sure that the way we save data makes it easy to query on MapVC.

**3. Create log in page [5 hours]**
- Add phone number
- Connect API logic to log in with code
- Save user 

**4. Create MapVC [11 hours]**
- Create map using mapKit [0.5 hrs]
- Request notifications/location permissions [0.5 hrs]
- Query data from Firebase + add it to the map [5 hours]
- Create map pop-out view [2 hours]
- Handle duplicate locations on map with pop-out view [2 hours]
- Filter button using category provided by API [0.5 hrs]
- Get user's current location logic [0.5 hrs]

**5. Create WhereAreYouGoingVC [1 hr]**
- Textfield so user can add where they are going [0.5 hrs]
- Button that allows them to segue to next screen + save data [0.5 hrs]

**6. Create AdviceVC [2 hour]**
- Connect with contacts logic [0.5 hrs]
- Create tableView/collectionView [0.5 hrs]
- Create send button logic + connect with Messaging API [1 hour]

**7. Other [3 hours]**
- Firebase --> push notifications when user has uploaded new content [3 hours]
