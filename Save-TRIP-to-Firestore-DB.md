## How to use the Trip class to save a "trip" to Firestore DB.

Only save a Trip to firestore if the user is authenticated.    
```
FirebaseAuth auth = FirebaseAuth.getInstance();
        if (auth.getCurrentUser() != null) {                            // If user is signed in:

            // ************************************************************
            // When Trip a new trip is started:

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

            // Update kms travelled from GPS.
            int kmsTravelled = 0;
            trip.setKMsTravelled(kmsTravelled);

            // Update average speed form GPS.
            int averageSpeed = 0;
            trip.setAverageSpeed(averageSpeed);

            // Update total time.
            trip.setTotalTime(trip.getEndTime() - trip.getStartTime());

            // Save the trip to Firestore DB.
            trip.saveTripToDB();
        }
```