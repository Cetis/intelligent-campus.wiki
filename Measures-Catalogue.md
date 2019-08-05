## Table of Contents
*	[List of Measures](./Measures-Catalogue#list)  
	1 [Unstructured feedback](./Measures-Catalogue#unstructuredfeedback)  
	2 [Structured feedback](./Measures-Catalogue#structuredfeedback)  
	3 [Sentiment/emotion and facial recognition](./Measures-Catalogue#sentimentemotion)  
	4 [Formal assessments](./Measures-Catalogue#formalassessments)  
	5 [Environment monitoring](./Measures-Catalogue#environment)  
	6 [Traffic monitoring](./Measures-Catalogue#trafficmonitoring)  
	7 [Assessment of needs of students with disabilities](./Measures-Catalogue#disabilities)  
	8 [Assessment of students circumstances](./Measures-Catalogue#assessmentofcircumstancess)  
	9 [Physical well-being](./Measures-Catalogue#physical)  
	10 [Student preferences](./Measures-Catalogue#studentpreferences)  
	11 [Environmental accessibility](./Measures-Catalogue#environmentalaccessibility)  
	12 [Student location](./Measures-Catalogue#studentlocation)  
	13 [Location](./Measures-Catalogue#location)  
	14 [Occupancy](./Measures-Catalogue#Occupancy)  
	15 [Waste](./Measures-Catalogue#waste)  
	16 [Wear and usage](./Measures-Catalogue#Wearandusage)  
	17 [Energy use](./Measures-Catalogue#energyuse)  
	18 [Utilisation](./Measures-Catalogue#utilisation)  

<a name="list"></a>
## List of Measures

<a name="unstructuredfeedback"></a>
## 1 Unstructured feedback
Unstructured text (or speech-to-text) captured from a range of methods.

<table>
<tr><th align="left">Methods</th><td>Online form on kiosk<br/>
			Online form on mobile<br/>
			Online form on VLE or website<br/>
			Microphone (connected to voice recognition software)<br/>
			Passive social media harvesting</td></tr>
<tr><th align="left">Contexts</th><td>
	                Time<br/>
			Location (if method has geo metadata)<br/>
			Place (if locations are mapped)<br/>
			Module (if time and place connected to timetable)<br/>
			Student (if student ID is used to activate recording or is passively captured)<br/>
			Student on Module Instance (if student and module both captured)<br/>
			Passive social media harvesting can make use of context data captured at source, as well as hashtags and QR codes. <br/>
</td></tr>
<tr><th align="left">Algorithms</th><td>
Unstructured feedback analysis (e.g. Keatext https://www.keatext.ai/)<br/>
			Sentiment analysis (e.g. Lexalytics: https://www.lexalytics.com/technology/sentiment)<br/>
			Text mining<br/>              
</td></tr>
<tr><th align="left">Privacy</th><td>
Form-based capture requires explicit permission.<br/> 
Mic-based capture has serious privacy issues.<br/> 
Passive social media harvesting has serious privacy issues.<br/>     
</td></tr>
<tr><th align="left">Activity sources</th><td>
VLE<br/> 
CRM<br/> 
Kiosk software<br/> 
Mobile feedback apps<br/> 
Social media sites<br/> 
</td></tr>
</table>

<a name="structuredfeedback"></a>
## 2 Structured feedback

This can be either a simple “happiness rating”, or a rating in response to a specific contextual prompt, e.g. “How safe does it feel on campus?”, “How are the lunch queues today?”
<table>
<tr><th align="left">Methods</th><td>Dedicated physical button device <br/>
Online form on kiosk <br/>
Online form on mobile <br/>
Online form on VLE or website <br/>
</td></tr>
<tr><th align="left">Contexts</th><td>
Time <br/>
Location (if method has geo metadata)  <br/>   
Place (if locations are mapped) <br/>
Module (if time and place connected to timetable) <br/>
Student (if student ID is used to activate) <br/>
Student on Module Instance (if student and module are both captured) <br/>
  </td> </tr>
<tr><th align="left">Algorithms</th><td>
This measure lends itself to all standard forms of machine learning and analytics, such as linear regression, logistic regression, etc. <br/>
</td></tr>
<tr><th align="left">Privacy</th><td>
Form-based capture requires explicit permission. <br/>
Possible issues if identity is passively captured rather than user-initiated <br/>
</td></tr>
 <tr><th align="left">Activity sources</th><td> 
HappyOrNot terminals: https://www.happy-or-not.com/en/ <br/>
VLE<br/>
CRM<br/>
Kiosk software<br/>
</td></tr>
</table>

Notes: Physical button feedback devices are typically anonymous and placed in general use locations, so only provide limited context. However, it is possible they could read a student or staff ID card by RFID or NFC to obtain an identity. They could also be placed in existing teaching spaces rather than general use areas. 


<a name="sentimentemotion"></a>
## 3 Sentiment/emotion and facial recognition
Passive capture of emotion or sentiment. Can be derived from a range of modalities - textual, auditory, and visual. 
<table>
<tr><th align="left">Methods</th><td>
Passive microphone<br/>
Passive social media<br/>
Passive communications monitoring<br/>
Passive facial / emotional recognition<br/>
CCTV and such like (doesn’t have to be passive)<br/>
Online form on kiosk<br/>
Online form on mobile<br/>
Online form on VLE or website<br/>
Scanning of students' faces, particularly in libraries and other hot-spots
</td></tr>
<tr><th align="left">Contexts</th><td>Passive Camera <br/>
Time<br/>
Location (if method has geo metadata)<br/>
Place (if locations are mapped)<br/>
Module (if time and place connected to timetable)<br/>
Student (if student ID is used to activate or is passively captured)<br/>
Student on Module Instance (if student and module are both captured)<br/>
Requires initial image of face in system.<br/>
</td> </tr>
<tr><th align="left">Algorithms</th><td>
Textual sentiment analysis, e.g. Lexalytics: https://www.lexalytics.com/technology/sentiment<br/>
Facial emotion recognition, e.g. NViso: http://www.nviso-insights.com/en<br/>
Audio emotion detection, e.g. Affectiva https://www.affectiva.com<br/>
Match of captured image in database of images. Link to attendance system.<br/>
 </td></tr>
<tr><th align="left">Privacy</th><td>
Potentially serious concerns if capture is not triggered by the subject but is collected passively and context is also collected and retained.<br/>
Passive facial / emotional recognition has extreme privacy issues.
 </td></tr>
 <tr><th align="left">Activity sources</th><td> 
VLE<br/>
Email<br/>
Kiosk software<br/>
Security camera system<br/>
Social media sites<br/>
</td></tr>
</table>

<a name="formalassessments"></a>
## 4 Formal assessments
Grades and results that have been given or award from an institution. Not limited to results from the current institution. May also include timetable information.
<table>
<tr><th align="left">Methods</th><td>
Grading systems<br/>
Entry information<br/> </td>

</tr>
<tr><th align="left">Contexts</th><td>
Student<br/>
Subject<br/>
Time<br/>
Place of study<br/>
Grade<br/>
Student on Module Instance (if student and module are both captured)<br/>
</td> </tr>
<tr><th align="left">Algorithms</th><td> </td></tr>
<tr><th align="left">Privacy</th><td>Concerns regarding results and grades of student</td></tr>
 <tr><th align="left">Activity sources</th><td>VLE
Timetabling system<br/>
Student Record System<br/>
 
</td></tr>
</table>

<a name="environment"></a>
## 5 Environment monitoring
Environment monitoring collects data about the environment on campus.
<table>
<tr><th align="left">Methods</th><td>
IoT connected hardware to collect environmental data<br/>
CCTV<br/>
Thermometers<br/>
Hygrometers<br/>
Microphone<br/>
CO2 monitoring device<br/>

Third party environmental data collection such as Met Office data points
</td>   </tr>
<tr><th align="left">Contexts</th><td>
Time<br/>
Location<br/>
Occupancy<br/>
Temperature<br/>
Humidity<br/>
CO2 levels<br/>
Lighting levels<br/>
Sound and noise levels<br/>
Network and wireless usage<br/>
  </td> </tr>
<tr><th align="left">Algorithms</th><td> </td></tr>
<tr><th align="left">Privacy</th><td>
Data should be about environment regarding buildings and places and should not be related to an individual person.
 </td></tr>
 <tr><th align="left">Activity sources</th><td> 
</td></tr>
</table>

<a name="trafficmonitoring"></a>
## 6 Traffic monitoring
<table>
<tr><th align="left">Methods</th><td> >Unspecified in the Use Case, presumably traffic data collection via wifi and traffic monitoring, coupled with analysis of flows over time. Wifi “presence” data.<br/>
Road traffic via cameras (video monitoring and analysis)<br/>
Various types of road sensors (pneumatic, piezoelectric, inductive loop, magnetic, acoustic, passive infrared, microwave and radar)
   </tr></td
<tr><th align="left">Contexts</th><td>Student and staff location data
Integration: access to / from city data hub</td> </tr>
<tr><th align="left">Algorithms</th><td>Links to traffic lights. Congestion notifications to users. </td></tr>
<tr><th align="left">Privacy</th><td>Likely that anonymised data only is needed, so less privacy issue.
“Issues of privacy and security will be of great concern to all of the stakeholders.”
 </td></tr>
 <tr><th align="left">Activity sources</th><td> City data hub <br/>
Other road traffic nodes in campus or outside campus<br/>
Wifi nodes

</td></tr>
</table>

<a name="disabilities"></a>
## 7 Assessment of needs of students with disabilities
<table>
<tr><th align="left">Methods</th><td>Personal assessment and categorisation. Suggests an ontology of “disabilities” - academic work already done on this, particularly in relation to elearning. Linked to relevant ontology of learning styles that may be specific to disabilities, for example text-to-speech technologies. </td>   </tr>
<tr><th align="left">Contexts</th><td>Disability policies. Individual needs assessments usually required. Increasing number of students with disabilities, and recognition of need to handle demand. Pressure on resources, so intelligent solutions seen as needed. Greater emphasis on equality of access.  </td> </tr>
<tr><th align="left">Algorithms</th><td> </td></tr>
<tr><th align="left">Privacy</th><td>Paramount. Some individuals do not want to participate. “Students need to be confident that their information is kept private and shared appropriately with service providers. For universities there may be challenges in deciding on priorities and technical implementation of a wide range of devices and adjustments.” </td></tr>
 <tr><th align="left">Activity sources</th><td> HEP systems containing disability data. Student_course_membership. Main source would be university assessments of needs at induction. Depends on student co-operation. Likely to be qualitative, rather than quantitative. Use case is very general, but there are specific technologies in use already - for example, text-to-speech and speech-to-text. These suggest analysis of use of the systems over time, so as to prioritise the most important.
</td></tr>
</table>

<a name="assessmentofcircumstances"></a>
## 8 Assessment of students' circumstances

Personal assessment and categorisation of social and personal circumstances

<table>
<tr><th align="left">Methods</th><td>Banking/financial data<br/>
Student records system </td>   </tr>
<tr><th align="left">Contexts</th><td>Student<br/>
Type of circumstance (health, financial)<br/>
Weighting 
  </td> </tr>
<tr><th align="left">Algorithms</th><td> </td></tr>
<tr><th align="left">Privacy</th><td>Paramount. Some individuals do not want to participate. Contains data about the student outside the institution </td></tr>
 <tr><th align="left">Activity sources</th><td>
Personal banking applications<br/>
Student records system<br/>
Health apps and fitness trackers<br/>

</td></tr>
</table>

<a name="physical"></a>
## 9 Physical well-being
<table>
<tr><th align="left">Methods</th><td>Health apps<br/>
Fitness trackers<br/>
Student record system<br/>
 </td>   </tr>
<tr><th align="left">Contexts</th><td>Student<br/>
Health Attribute<br/>
Result<br/>
 </td> </tr>
<tr><th align="left">Algorithms</th><td>Targeted Offers: use health combined with preferences and other data to create “healthy nudges” such as discount codes for healthy foods and drinks. </td></tr>
<tr><th align="left">Privacy</th><td> </td></tr>
 <tr><th align="left">Activity sources</th><td> 
</td></tr>
</table>


<a name="studentpreferences"></a>
## 10 Student preferences

<table>
<tr><th align="left">Methods</th><td>Online form on kiosk <br/>
Online form on mobile<br/>
Online form on VLE or website<br/>
 </td>   </tr>
<tr><th align="left">Contexts</th><td>Student<br/>
Preference type<br/>
Preferencing setting<br/>
  </td> </tr>
<tr><th align="left">Algorithms</th><td> </td></tr>
<tr><th align="left">Privacy</th><td>Privacy of the student is a concern. Data will contain information on the services the students use as well as the preferences themselves</td></tr>
 <tr><th align="left">Activity sources</th><td> 
</td></tr>
</table>


<a name="environmentalaccessibility"></a>
## 11 Environmental accessibility of locations

 <table>
<tr><th align="left">Methods</th><td>Heat and light sensors with automatic adjustment triggered by automatically sensed student need based on individual. Visual and audio signal reactions relating to position (for example, at lifts). </td>   </tr>
<tr><th align="left">Contexts</th><td>
Primarily geared to student location at appropriate level of granularity.
  </td> </tr>
<tr><th align="left">Algorithms</th><td> </td></tr>
<tr><th align="left">Privacy</th><td>
Paramount. Some individuals do not want to participate. “Students need to be confident that their information is kept private and shared appropriately with service providers. For universities there may be challenges in deciding on priorities and technical implementation of a wide range of devices and adjustments.”
Environmental reaction for 1 individual may point up that individual’s disability. </td></tr>
 <tr><th align="left">Activity sources</th><td> Sensors at locations. Students’ devices. With base-line and in real-time.
</td></tr>
</table>


<a name="studentlocation"></a>
## 12 Student location

 <table>
<tr><th align="left">Methods</th><td>Built-in mobile device functions<br/>
GPS, mapping, inertial systems<br/>
Mobile phone transmitter tower locations<br/>
Wi-fi certified location and other wi-fi positioning systems<br/>
Devices' internal sensors -  inertia, compass, accelerometer and gyroscope<br/>
Bluetooth beacons<br/>
Physical addresses and postcodes<br/>
 </td>   </tr>
<tr><th align="left">Contexts</th><td>Location: geo-location broadly<br/>
Place (within a geo-location): Accuracy of pin-pointing > depends on technology used; integration with maps (if any)<br/> 
Module or course: Learning opportunity (module), or ad hoc learning - informal learning link (not sure how this context could be captured)?<br/>
Student<br/>
Student on module instance<br/>
Student on course instance<br/>
Institution / inst_tier: campus-based location data<br/>
City (or other broader location context than campus / institution)<br/>
  </td> </tr>
<tr><th align="left">Algorithms</th><td> </td></tr>
<tr><th align="left">Privacy</th><td>Data capture for explicit tracking of individuals <br/>
Anonymisation <br/>
How is location data to be used in relation to interventions or other actions?
</td></tr>
 <tr><th align="left">Activity sources</th><td> Mobile devices <br/>
Wi-fi nodes and other campus infrastructure sensors<br/>
Bluetooth nodes<br/>
Traffic flow data<br/>
More devices, including wearable devices and implants. These are likely to be similar to smart phone sources?! Headsets, glasses, watches and wristbands.<br/>

</td></tr>
</table>


<a name="Location"></a>
## 13 Location

 <table>
<tr><th align="left">Methods</th><td>QR codes (perhaps usage records location of student as the measure)?<br/>
Geo-location via GPS; integration with maps<br/>
Location, traffic and people flow data (eg open traffic data)<br/>
Augmented reality technologies<br/>
Mobile and wearable technologies<br/>
Simultaneous localization and mapping (SLAM)<br/>
 </td>   </tr>
<tr><th align="left">Contexts</th><td>Location: geo-location broadly<br/>
Place (within a geo-location): Accuracy of pin-pointing > depends on technology used; integration with maps (if any) <br/>
Module or Course: Learning opportunity (module), or ad hoc learning - informal learning link (not sure how this context could be captured)?<br/>
Student<br/>
Student on module instance<br/>
Student on course instance<br/>
Institution / inst_tier: campus-based location data<br/>
City (or other broader location context than campus / institution) <br/> </td> </tr>
<tr> <th align="left">Algorithms</th><td>Way-finding <br/>
Integration with maps<br/>
Integration with timetables<br/>
 </td></tr>
<tr><th align="left">Privacy</th><td>Data capture for explicit tracking of individuals <br/>
Anonymisation <br/>
How is location data to be used in relation to interventions or other actions? </td></tr>
 <tr><th align="left">Activity sources</th><td> Mobile devices <br/>
Wi-fi nodes and other campus infrastructure sensors<br/>
Bluetooth nodes<br/>
Traffic flow data<br/>
More devices, including wearable devices and implants. These are likely to be similar to smart phone sources?! Headsets, glasses, watches and wristbands.

</td></tr>
</table>

<a name="occupancy"></a>
## 14 Occupancy
Using a range of methods, measure the level of occupancy of a space - this could be a room, but also a thoroughfare. This can be used for a range of purposes - for example locating less busy spaces for wayfinding, as well as adapting the heating and lighting based on the current occupancy levels.

 <table>
<tr><th align="left">Methods</th><td>Passive infrared<br/>
Wi-fi triangulation<br/>
Swipe cards<br/>
Smart cards/lanyards and NFC<br/>
 </td>   </tr>
<tr><th align="left">Contexts</th><td>Time<br/>
Location (if method has geo metadata)<br/>
Place (if locations are mapped)<br/>
Module (if time and place connected to timetable)<br/>
Student (if student ID is passively captured, e.g. by NFC and smart card)<br/>
Student on Module Instance (if student and module both captured)<br/>
Bookings (if resource is bookable)<br/>
 </td> </tr>
<tr><th align="left">Algorithms</th><td>Way-finding<br/>
Integration with maps<br/>
Integration with timetables<br/>
Predictive occupancy levels for timetabling and room booking or for environmental control, or for providing “busy times” <br/>
Information for users<br/>
 </td></tr>
<tr><th align="left">Privacy</th><td> </td></tr>
 <tr><th align="left">Activity sources</th><td>Building management systems
</td></tr>
</table>


<a name="waste"></a>
## 15 Waste
Measure the volume, weight and/or composition of waste to help manage collection and disposal.

 <table>
<tr><th align="left">Methods</th><td>Bins with built-in weighing scales or fill mark sensors<br/>
Using cameras to detect the level of ambient litter<br/>
QR codes to scan bins when they need emptying<br/>
QR codes on articles to aid choice of disposal </td>   </tr>
<tr><th align="left">Contexts</th><td>Time<br/>
Location (if method has geo metadata)<br/>
Place (if locations are mapped)<br/>

  </td> </tr>
<tr><th align="left">Algorithms</th><td>Predicting time-to-full based on previous patterns to schedule preventative clean-up </td></tr>
<tr><th align="left">Privacy</th><td>Cameras may unintentionally capture individuals, so footage should not be retained. </td></tr>
 <tr><th align="left">Activity sources</th><td>Waste management systems such as Smartbin: https://www.smartbin.com/markets/level-sensor-general-waste-recyclables/
</td></tr>
</table>
 
<a name="Wearandusage"></a>
## 16 Wear and usage
Measure the level of wear and/or usage of a facility to schedule preventative maintenance.

<table>
<tr><th align="left">Methods</th><td>Usage counters <br/>
Usage timers, for example on PCs<br/>
Built-in internal diagnostic sensors <br/>
 </td>   </tr>
<tr><th align="left">Contexts</th><td>Time<br/>
Location (if method has geo metadata)<br/>
Place (if locations are mapped)<br/>
Facility/Item<br/>
  </td> </tr>
<tr><th align="left">Algorithms</th><td>Predictive preventative maintenance </td></tr>
<tr><th align="left">Privacy</th><td>Data should only relate to the facility, not the user </td></tr>
 <tr><th align="left">Activity sources</th><td>Estate management systems <br/>
IT Service management systems
 
</td></tr>
</table>

Many complex facilities already have built-in systems for this, such as vending machines and printers, that work with external services contracts. However, the same approach can be adapted for in-house facilities and systems without internal diagnostics.

<a name="energyuse"></a>
## 17 Energy use
Using smart metering or similar, provide a measure of energy usage.

<table>
<tr><th align="left">Methods</th><td>Smart meters</td>   </tr>
<tr><th align="left">Contexts</th><td>Time<br/>
Location (depending on granularity of metering system)<br/>
Research infrastructure (again, depending on granularity)<br/></td> </tr>
<tr><th align="left">Algorithms</th><td>Predictive analytics for projected energy use.<br/>
Predictive pricing analytics for reducing energy cost.<br/>
Predictive analytics for yield from on-campus solar and wind generators (connecting with external weather data)<br/>
</td></tr>
<tr><th align="left">Privacy</th><td>
Not applicable
 <tr><th align="left">Activity sources</th><td>Estate management systems.</td></tr>
</table>


<a name="utilisation"></a>
## 18 Utilisation
The level of utilisation of a bookable or shared resource, such as parking, or PCs. This could be at a granular level (e.g. which PCs have been booked), aggregate level (e.g. % of parking spaces occupied), or on a waiting time basis (e.g. how long until a pod will become free).

<table>
<tr><th align="left">Methods</th><td>Direct reporting from information systems, such as timetabling and resource booking.</td>   </tr>
<tr><th align="left">Contexts</th><td>Time (both the start time and end time of booking are possible)<br/>
Location of the resource<br/>
Place (if locations are mapped)<br/>
Purpose of utilisation (if provided; for example, a room may be booked for a particular use, and this could update signage)<br/>
The type of resource<br/>
Module (if booking connected to module)<br/>
Student (if student ID is used in the booking)<br/>
Student on Module Instance (if student and module both captured)<br/>
</td> </tr>
<tr><th align="left">Algorithms</th><td>Predictive usage - for example how long it is likely to be until the resource is freed up.
</td></tr>
<tr><th align="left">Privacy</th><td>
Not applicable
 <tr><th align="left">Activity sources</th><td>Timetabling<br/>
Other resource booking systems<br/>
Estate management<br/>
</td></tr>
</table>

## 2.0 Blank Template

<table>
<tr><th align="left">Methods</th><td> </td>   </tr>
<tr><th align="left">Contexts</th><td>  </td> </tr>
<tr><th align="left">Algorithms</th><td> </td></tr>
<tr><th align="left">Privacy</th><td> </td></tr>
 <tr><th align="left">Activity sources</th><td> 
</td></tr>
</table>
 