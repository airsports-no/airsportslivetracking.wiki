# Implementing a new task type
Implement a new task type can be quite simple or quite complex depending on is how different it is from the existing task types in ASLT. In general it consists of the following steps.

##  Define the new navigation task type
In [navigation_task_type_definitions.py](https://github.com/airsports-no/airsportslivetracking/blob/main/src/display/utilities/navigation_task_type_definitions.py) define a new task type and add it to the NAVIGATION_TASK_TYPES list.

## Create the route
The routes used by navigation tasks are constructed from EditableRoute objects. An EditableRoute is created and modified through the [route editor](https://airsports.no/routeeditor/) and currently supports the following elements:
* 0 or more takeoff gates
* 0 or more landing gates
* Exactly one track.  The track has to have a starting point, a finish point, and 0 or more waypoints in between. There is some experimental support for unknown legs in the track, but this is not well documented and will probably be changed.
* 0 or more polygons of types information, penalty, prohibited, or gate.
* * Information polygons show with a blue shade and displays the polygon name as information on the map. Flying through these has no effect.
* * Penalty zones show as orange on the map and flying through these incurs a penalty per second inside the polygon.
* * Prohibited zones show as red on the map and flow through these incurs a fixed penalty per entry.
* * Gate polygons have to wrap a waypoint in the track. The purpose of these is to have a wider definition of a gate than the straight-line that is typically employed. Currently this is only utilised in the poker run task type to relax the requirements for hitting the gate.

The [Route](https://github.com/airsports-no/airsportslivetracking/blob/main/src/display/models/route.py) object is generated from the [EditableRoute](https://github.com/airsports-no/airsportslivetracking/blob/main/src/display/models/editable_route.py), and its construction depends on 