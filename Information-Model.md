# Information Model

Early information model supporting data and information requirements for Jisc Intelligent Campus project
![Jisc Intelligent Campus information model](https://github.com/Cetis/intelligent-campus/blob/master/InformationModel.png)

## Narrative example in relation to environmental data

An HE institution installs Safehouse environmental sensors (Activity Source) in its buildings. Via these sensors the institution can collect real-time data about humidity, temperature and sound levels (Activity Measures). It already has the estate mapped using a BIM system (Application providing Context Source), so that information about locations and some learning and teaching capabilities are captured (Activity Context). The data here includes identification and location of rooms, geolocation of specific points such as entrances, the shapes of buildings and some of characteristics of rooms (Activity Context). Real-time occupancy of rooms is also measured (Activity Measure).

The institution has integrated occupancy information with their timetable system (Application providing Context Source), so that staff can manage timetable loading and identify available or underutilised space (Algorithm). The environmental sensor data is linked to geolocations, but not yet fully integrated. Data feeds into a Data Hub will enable this sensor data to be linked to individual rooms in buildings over time (Algorithm). Extending integration to timetabling means that the sensor data from individual rooms can be linked to specific teaching and learning events that form parts of modules (Analytics). In addition, student participation in these events can be obtained and reviewed from activity data collected from attendance monitoring systems (Analytics and Applications).

