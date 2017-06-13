**Randomly Assigning Learners to Experimental Conditions**


1. Locate the learner's edX ID in the DOM

   `var domID = analytics.user()._getId();`

2. Use Modulo operator to 
   `if (userid % 2 == 1) {
            // What learners with ODD userID's should see;
   } else {
            // What learners with EVEN userID's should see
   }`

