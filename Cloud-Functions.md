Our app uses two cloud functions in particular which are vital to it's operation.
Here's the `getEventsByDate` function, which retrieves all events for a given date from a Firebase Realtime Database:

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
});  ```
This function take a date (YYYY/MM/DD) as a request body, and returns all events in the database that are saved in that directory as a list of JSON objects. This is used for search by date filter, where a user will input a date, and the app will receive a new list of currently available events which it will then use to produce markers and updates the list screen.  
### `addGeoToEvent = functions.database.ref()`
with a reference body:
**`/Events/{year}/{month}/{day}/{pushId}`**