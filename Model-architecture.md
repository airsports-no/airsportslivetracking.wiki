# Architectural overview
The below figure shows the main models of ASLT, and part of the flow when creating a navigation task.

![Basic models](https://github.com/airsports-no/airsportslivetracking/assets/1871212/342134ca-5843-4728-874e-635087af3f8e)

Not shown in the figure is a user object with  object level permissions granted to the various models where required.

## Contest
The contest is the high level wrapper for a competition that can span several days.  It has a name, a location, and an active time period, together with publicity data such as a web page link and banner images. A contest may contain multiple navigation tasks, and multiple teams may have signed up to a contest.

## Team
A team is the combination of a crew and an aircraft, the crew may consist of one or two persons.   The team exists outside of contests as a persistent object across multiple contests. It is therefore possible to track the performance of a team across multiple competitions.

## Navigation task
The navigation task is an actual flying task that is to be performed. Creating a navigation task involves creating a Route object which is an internal representation of the route to be flown. This is usually generated from an EditableRoute.  The Route is generated based on the chosen scorecard and optional additional input parameters depending on the chosen task type (e.g. the corridor width for an ANR task). A Contest may contain multiple navigation tasks.

## EditableRoute
The EditableRoute is the representation of a route in the Route editor GUI. It is basically a list of dictionaries that define the various elements of the route (the track, takeoff and landing gates, and any polygons that are defined). EditableRoutes  Can be created either from the Route editor, or by importing specific KML or CSV files. Additionally import of the Flight Contest GPX file format is supported.

## Route
Internal representation of a route as used by a navigation task. It contains explicit waypoints that are created based on scorecard and navigation task input, corridor lines, bearings and distances between their waypoints, et cetera.

## Contestant
A contestant is one flight of a Team in a navigation task.  A contestant owns a tracker, either using the mobile app or a hardware tracker, from tracker_start_time to finished_by_time. During this time interval it cannot overlap with any other contestant of which any of the persons, aircraft, or trackers in the associated team are a member. 

A Team can have multiple contestants in a navigation task as long as they do not overlap in time.