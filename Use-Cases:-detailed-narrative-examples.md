## Using Environmental Data
_(Words in italic parentheses relate to the [information model diagram](https://github.com/Cetis/intelligent-campus/wiki/Information-Model).)_

Supports the Use Cases: _What do you mean all the rooms are booked?_, _Intelligent Spaces for learning_, _There’s no room!_, _Building Analytics_ and _If the walls could talk_.

An HE institution installs Safehouse environmental sensors _(Activity Source)_ in its buildings. Via these sensors the institution can collect real-time data about humidity, temperature and sound levels _(Activity Measures)_. It already has the estate mapped using a BIM system _(Application providing Context Source)_, so that information about locations and some learning and teaching capabilities are captured _(Activity Context)_. The data here includes identification and location of rooms, geolocation of specific points such as entrances, the shapes of buildings and some of characteristics of rooms _(Activity Context)_. Real-time occupancy of rooms is also measured _(Activity Measure)_.

The institution has integrated occupancy information with their timetable system _(Application providing Context Source)_, so that staff can manage timetable loading and identify available or underutilised space _(Algorithm)_. The environmental sensor data is linked to geolocations, but not yet fully integrated. Data feeding into a Data Hub will enable this [sensor data](https://github.com/Cetis/intelligent-campus/blob/master/sensors/ReadMe.md) to be linked to individual [rooms in buildings](https://github.com/Cetis/intelligent-campus/blob/master/udd/README.md) over time _(Algorithm)_. Extending integration to timetabling means that the sensor data from individual rooms can be linked to specific teaching and learning events that form parts of modules _(Analytics)_. In addition, student participation in these events can be obtained and reviewed from activity data collected from attendance monitoring systems _(Analytics and Applications)_.

The institution develops a tool to show the utilisation and expected utilisation of rooms for a range of modules that have regular lectures and other easily modelled events. These questions can be reviewed through 1 integrated tool and are in addition to questions about student attendance that could be picked up directly from attendance monitoring. The information enables staff to:
* Review the past attendance of students on the module at specific lectures, compared with expected attendance, and project into the future (high or low?)
* Compare the times of room bookings with occupancy, both occupied/empty and approximations of student numbers (are there rooms that are over- or under-utilised?)
* Spot whether cancelled lectures have led to others picking up the empty room (can we handle cancellations better?)


