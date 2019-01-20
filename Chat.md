![jesta developer](https://user-images.githubusercontent.com/27515937/50386008-80d27900-06e7-11e9-9c57-f5918c6667cf.png)
# Chat
Data classes related to chat:

## Author
Contains all data necessary for user chat in order to display proper name and avatar.
* dbID
* dispayName
* imageUrl 

## Message
Contains all data necessary for messaging between two users.
* dbID
* author
* date
* msg
 
## ChatRoom
Created when two users related to same jesta wants to chat.
* asker
* poster
* jesta
