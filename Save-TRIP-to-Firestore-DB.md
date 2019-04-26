## How to use the Trip class to save a "trip" to Firestore DB.

Only save a Trip to firestore if the user is authenticated.    
```java
FirebaseAuth auth = FirebaseAuth.getInstance();
if (auth.getCurrentUser() != null) {

      // ************************************************************
      // When a new trip is started:

      // Creates a new trip for the user.
      Trip trip = new Trip(auth.getCurrentUser().getUid());

      // Set the date for the trip.
      String datePattern = "dd-MM-yyyy";
      SimpleDateFormat dateFormat = new SimpleDateFormat(datePattern);
      String date = dateFormat.format(new Date());
      trip.setDate(date);

      // Set the start time of the trip.
      long unixTimeStart = System.currentTimeMillis() / 1000L;
      trip.setStartTime(unixTimeStart);


      // ************************************************************
      // When a trip is done:

      // Set the end time of the trip.
      long unixTimeEnd = System.currentTimeMillis() / 1000L;
      trip.setEndTime(unixTimeEnd);

      // Update kms travelled from GPS.
      int kmsTravelled = 0;
      trip.setKMsTravelled(kmsTravelled);

      // Update average speed from GPS.
      int averageSpeed = 0;
      trip.setAverageSpeed(averageSpeed);

      // Update total time.
      trip.setTotalTime(trip.getEndTime() - trip.getStartTime());

      // Save the trip to Firestore DB.
      trip.saveTripToDB();
  }
        
```