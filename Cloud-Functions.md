## matchDestinations
This function performs the task of using a portion of the user's quiz answers and comparing them against the information that we hold for each destination in the database in order to calculate compatibility. It functions by receiving an HTTP GET request with one parameter, the user's id, and returns a list of the three most compatible destinations in the HTTP json response.

Here is the code for the cloud function:
```
exports.matchDestinations = functions.https.onRequest(async (req, res) => {
  const userId = req.query.user_id;
  const db = admin.database().ref();

  // Fetch user data (user_id is at the top level of the database)
  const userRef = await db.child(userId).get();
  const userData = userRef.exportVal();

  // Fetch destinations data
  const destinationsSnapshot = await db.child("destinations").get();
  const destinationsData = destinationsSnapshot.exportVal();

  // Compare user data with each destination's data
  const scores = [];
  Object.keys(destinationsData).forEach((destination) => {
    const score = compareData(userData.quiz_answers,
        destinationsData[destination]);
    scores.push({destination, score});
  });

  // Sort destinations based on score and select the lowest 3
  // (lowest score = best match)
  scores.sort((a, b) => a.score - b.score);
  const topDestinations = scores.slice(0, 3).map(
      (scoreObj) => scoreObj.destination);

  // Return top 3 destinations
  res.json(topDestinations);
});
```
The TripWise app will make an HTTP GET request with the query parameter `?user_id=` equal to the user's id. The function uses the user's id to fetch the user's quiz answers from the Google Firebase, and then it fetches all of the destinations. It then iterates through each destination and submits the user's quiz answers and the destination to a helper function `compareData`, which returns an integer which represents the difference between the user's answers and the destination's data. This function will be described in more detail next, but it suffices to understand that when the score is lower, the destination is more compatible. The cloud function, `matchDestinations` holds the destination and its score as an object, which is then stored in a list named `scores`. This list is then sorted in descending order according to the score. The top three most compatible destinations are now held at the front of the list, so the first three destinations are sliced out of `scores` and held in their own variable called `topDestinations`. This is then encoded a list in json format and sent back to the app through the HTTP response.

Here is the code for the `compareData` helper function:
```
function compareData(answers, destination) {
  let difference = 0;

  // Compare climate (scale of 1-5)
  difference += Math.abs(answers.climate - destination.climate);

  // Compare environment (keys: beach, city, rural; values: boolean)
  const environmentKeys = Object.keys(answers.environment);
  environmentKeys.forEach((key) => {
    if (answers.environment[key] !== destination.environment[key]) {
      difference++;
    }
  });

  // Compare activities (keys: food, hiking, kayaking, museum, sailboat,
  // sight_seeing, surfing; values: boolean)
  const activitiesKeys = Object.keys(answers.activity);
  activitiesKeys.forEach((key) => {
    if (answers.activity[key] !== destination.activity[key]) {
      difference++;
    }
  });

  return difference;
}
```
This function holds the difference between the user's data and a given destination's data as an integer called `difference`. It first compares the climate info, which is an integer value between 1 - 5. It take the absolute value of the difference between the two values to calculate the difference. The function then iteratively looks at each key value pair in the `environment` key, which are stored as boolean values. If the values between the user's answer and the destination do not match, it increments `difference`. The same is done for the activities, which are stored in the `activity`, because the value of each activity key is also a boolean value. Once this has completed, the total difference has been calculated for the given destination, and it is then returned back to the `matchDestinations` cloud function.