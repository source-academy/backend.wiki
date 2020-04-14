# AY1920 Semester 2 CP3108: Staff Dashboard (cadet frontend)
The aim of the Staff Dashboard project is to make the administrative workflow easier for the staff over the course of a semester.

The three main components of the Staff Dashboard Project are:
+ [Avengers Leaderboard](#avengers-leaderboard) 
+ [Assessment Uploader](#assessment-uploader)
+ [Playground Default Source Version Selector](#playground-default-source-version-selector)

# Avengers Leaderboard
The Source Academy does not have way for staff to keep track of each avenger's grading progress and this is a very important information for staffs to know over the course of a semester as it allows for staffs to intervene should any Avenger fall behind in terms of grading.

### Pull Requests
+ Frontend: [Refer to the frontend repository](https://github.com/source-academy/cadet-frontend/wiki/Staff-Dashboard#avengers-leaderboard)
+ Backend: [PR 582](https://github.com/source-academy/cadet/pull/582)

### Changelog
+ Added a HTTP `GET` route to `/groups` that returns the overviews of each group in the course. The overview contains the id of the group, the group name and the name of the group's Avenger.
+ Added a corresponding `GroupController` to handle the aforementioned `GET` request.

### Outstanding Issues
+ Writing new tests for this component.

# Assessment Uploader
To be added

# Playground Default Source Version Selector
To be added