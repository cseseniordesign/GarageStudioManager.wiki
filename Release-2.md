# Description:
This release represents sprints 3 & 4 for the Kiewit Garage Studio Manager project. The majority of this time was spent on developing and implementing all user stories from the Initial Config feature and the User Creation Overhaul feature. Below, you'll find detailed information about each feature.

# Features Included in This Release:

Initial Config

Work Completed: 
* 24-hour Reservation
     *
* Show 24-hour Reservations
     *
* Addition of NUID to users
     * Altered existing user database table to add NUID 
     * Developed code logic to automatically retrieve NUID of a user if applicable
* Addition of new categories for events and alerts 

Significance of Completed Work:
This feature ensures that only authorized users can see the Material Pricing tab, protecting sensitive data while keeping the feature accessible to those who need it.

Additional Note:
This pull request also contains code related to Disable Parking due to shared dependencies.

Statistics:

Number of commits: 4 commits
Story points completed: 1 story point
Lines of code added/changed:
208 lines added
196 lines deleted
Tests added: No automated tests were added in this sprint.
Issue closed: Closes [Issue #144]
Disable Parking Section

Work Completed:
We modified several files (edit_user.erb, users.erb, me.erb, and new_member_signup.erb) to hide vehicle-related information from users who don’t have specific SS IDs. This ensures that only the right users can see and interact with vehicle-related details on the site, such as parking and vehicle registration.

Significance of Completed Work:
By limiting the visibility of parking-related data, we streamline the website for users who don’t need to see this information while adding a layer of security for those who should have access.

Additional Note:
While changes were made to new_member_signup.erb, we were unable to visually verify them due to limited access to that part of the website. The code is in place and will be reviewed when access becomes available.

Statistics:

Number of commits: 2 commits
Story points completed: 2 story points
Lines of code added/changed:
109 lines added
106 lines deleted
Tests added: No automated tests were added.
Issue closed: Closes [Issue #140]
Verify Page Copy Reflects Kiewit Garage

Work Completed:
We manually reviewed the entire Kiewit Garage website to ensure there were no remaining references to “NIU” anywhere in the text. This was a branding cleanup task to replace all instances of "NIU" with "Kiewit Garage."

Significance of Completed Work:
This was an important step to maintain consistent branding across the site, which helps avoid confusion and creates a professional, trustworthy appearance for users.

Statistics:

Number of commits: No code commits (manual task).
Story points completed: 1 story point
Lines of code added/changed: None
Tests added: Manual verification, no automated tests.

# Additional Notes/Resources:
As mentioned, much of this sprint was focused on setting up the development environment, which reduced the time available for feature development. Now that the environment is fully configured, we expect to accelerate feature completion and implement automated testing in future sprints.
[Release_1.zip](https://github.com/user-attachments/files/17624791/Release_1.zip)
Thank you for your patience as we get everything up and running!