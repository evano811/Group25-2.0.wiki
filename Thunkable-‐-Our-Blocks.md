# Login Screen


[[https://github.com/evano811/Group25-2.0/blob/main/img/Screens/LoginScreenUI.jpg]]

# Login Screen Blocks

[[https://github.com/evano811/Group25-2.0/blob/main/img/Screens/LoginScreenBlocks1.jpg]]

[[https://github.com/evano811/Group25-2.0/blob/main/img/Screens/LoginScreenBlocks2.jpg]]

# Map Screen

[[https://github.com/evano811/Group25-2.0/blob/main/img/Screens/MapScreenUI.jpg]]

# Map Screen Blocks

[[https://github.com/evano811/Group25-2.0/blob/main/img/Screens/MapScreenBlocks1.jpg]]

[[https://github.com/evano811/Group25-2.0/blob/main/img/Screens/MapScreenBlocks2.jpg]]

The second section of code for Map Screen has several functions. getDirections connects the Google Directions in Maps API to stored variables from objects in database in order to display directions on the display map. Create Markers function is what is used to populate the map with events. It loops through a list of created events objects, and for each element, creates a marker given the object's latitude and longitude, along with naming the marker according to their title and adding a description. All these data points are members of each element object in the list.

[[https://github.com/evano811/Group25-2.0/blob/main/img/Screens/MapScreenBlocks3.jpg]]

# Profile Screen

[[https://github.com/evano811/Group25-2.0/blob/main/img/Screens/ProfileScreenUI.jpg]]

# Profile Screen Blocks

[[https://github.com/evano811/Group25-2.0/blob/main/img/Screens/ProfileBlocks.jpg]]

First screenshot of Profile Screen Blocks shows the major data structure in database for storing profile data. More specifically, it shows how it is called in the form of nested nodes.
Data is stored in nested nodes, with the first node being the largest. In our case, Users/ is the first node, which can then be broken down further into General/userID/ and then the specific profile attribute such as name/ or school/. If it is the case that it is the first time a user loads, all attributes are set to null. So if one were attempting to find the school that a user goes to, it would be ``` Users/General/userID/birthday ```

[[https://github.com/evano811/Group25-2.0/blob/main/img/Screens/ProfileScreenUI2.jpg]]

[[https://github.com/evano811/Group25-2.0/blob/main/img/Screens/ProfileScreenUI3.jpg]]

[[https://github.com/evano811/Group25-2.0/blob/main/img/Screens/ProfileScreenUI4.jpg]]

The code blocks for changing the specific user profile attributes also are in accordance with the data structure of the data base, in that it is essentially just changing the text at the end of the tree. 

# List Screen

[[https://github.com/evano811/Group25-2.0/blob/main/img/Screens/ListScreenUI.jpg]]

# List Screen Blocks

[[https://github.com/evano811/Group25-2.0/blob/main/img/Screens/ListScreenBlocks.jpg]]

# Add Events Screen

[[https://github.com/evano811/Group25-2.0/blob/main/img/Screens/AddEventsScreen.jpg]]

# Add Events Screen Blocks

[[https://github.com/evano811/Group25-2.0/blob/main/img/Screens/AddEventsBlocks.jpg]]

Events and their attributes are stored as objects following similar data structure as mentioned before for the data in Profile Screen. The only difference is the addition of Lat and long for coordinates to be used in the Google Maps API.



