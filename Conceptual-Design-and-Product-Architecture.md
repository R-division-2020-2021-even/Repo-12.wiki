# 2.Conceptual Design and Product Architecture

## 2.1 Establishing Functions 
                                   Table 1:List of all identified functions
|Sl.No|	Functions|
|-----|----------|
|1|Fill media in machine|
|2|	Sense the plates|
|3|Start the process|
|4|Hold the plates|
|5|	Load the media|
|6|	End the process|
|7|Fill the plates with media|
|8|	Disposing media	Trial,Error if not working|
|9|Moving of plates|
|10|	Refilling media again|
|11|	Stop for safety|

## 2.2 Function tree
|Fill media in machine|	Sense the plates|	Start the process|
|Hold the plates|	Load the media|	End the process|
Fill the plates with media	Disposing media	Trial ,Error if not working
Moving of plates	Refilling media again	Stop for safety

**Morphological Chart**

|SI.no| Functions                  |Option 1|Option 2|Option 3|Option 4|
|-----|----------------------------|--------|--------|--------|--------|
|1|Placing petri plate |	Vertical pipe| 	Slider mechanism |	Robotic arm| 	Conveyer belt |
|2|Sensing the plates |	Infrared sensor |	Ultrasonic sensor |	Photoelectric sensor | 	Vision and imaging sensor |
|3|Working of device |	Digital |	Button |	Elementary operation by computer |
|4|Moving mechanism| Belt drives| Cams and followers| Linkages| Oscillating|
|5|Petri plate holder| Mechanical arm| Edge clamping| Gripper belt| Robotic clamp|
|6|Process completion indicator| Buzzer| LCD screen display| LED indicator| Speaker| 	 