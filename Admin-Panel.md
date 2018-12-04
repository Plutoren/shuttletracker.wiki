Shuttle Tracker has a very dynamic way for administrators to create instances of routes, stops, and vehicles for their application. By navigating to the Shuttle Tracker admin page for example localhost:8080/admin or shuttles.rpi.edu/admin, you will be able to edit the application’s routes stops and vehicles.

Authentication
Shuttle Tracker currently uses RPI’s student information system (SIS) to verify administrators. An administrator’s RCS ID (RPI Student ID) must first be added to the application on the backend before they are able to login to the admin page. If a user’s RCS ID is listed as an admin and the user logs in through SIS with a valid admin ID, then they will be able to access the admin panel. Shuttle Tracker does not store any user passwords in this way. 
