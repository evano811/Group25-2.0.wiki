Our app uses two cloud functions in particular which are vital to it's operation.
Here's the `getEventsByDate` function, which retrieves all events for a given date from a Firebase Realtime Database:
### `getEventsByDate`:
```javascript
exports.getEventsByDate = functions.https.onRequest(async (req, res) => {
  const {year, month, day} = req.query;
  const db = admin.database();
  const ref = db.ref(`Events/${year}/${month}/${day}`);

  // Get all events for the given date
  const snapshot = await ref.once("value");
  const events = snapshot.val();

  if (!events) {
    // If no events are found, return an empty list
    res.send([]);
  } else {
    const validEvents = Object.values(events).filter((event) => event !== null);
    res.send(validEvents);
  }
});
```
This function take a date (YYYY/MM/DD) as a request body, and returns all events in the database that are saved in that directory as a list of JSON objects. This is used for search by date filter, where a user will input a date, and the app will receive a new list of currently available events which it will then use to produce markers and updates the list screen.  
### `addGeoToEvent`:
```javascript
exports.addGeoToEvent = functions.database.ref("/Events/{year}/{month}/{day}/{pushId}")
    .onCreate((snapshot, context) => {
      const event = snapshot.val();
      const address = event.address;

      return googleMapsClient.geocode({address: address})
          .asPromise()
          .then((response) => {
            const location = response.json.results[0].geometry.location;
            return snapshot.ref.update({
              latitude: location.lat,
              longitude: location.lng,
            });
          })
          .catch((err) => {
            console.log(err);
            return null;
          });
    });
```
This function is triggered whenever a new event is created to the database. It retrieves its address attribute, and uses a Google Map Geocode API, which returns the latitude and longitude of the address, and updates the newly created event with these coordinates. This is useful because we want users to be able to create events, but we can't ask them for the exact coordinates for it, and Thunkable needs those coordinates so that it can be used for creating markers and delivering directions with the Google Maps API