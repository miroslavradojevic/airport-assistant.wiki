## **Airport robot assistant** info-graphics 2D animation 
## script - screenplay
### Scene 1 
Introduction, title _Airport robot helper_ comes out with single-color background and animated robot object entering the scene - driving from left to right. Title letters are animated, and the word _robot_ follows the animated robot object.

![Scene 01 - Intro](https://github.com/miroslavradojevic/airport-assistant/blob/master/assets/sketch/scene_01.jpg)

### Scene 2 
Airport graphic comes into the scene, airport building is shown as the place where the animation scenario occurs. Building appears and disappears but makes it clear that what would happen later occurs at the airport. 

Hint: Importing layered SVGs into inheritly 3D Blender environment means that all objects need to be distributed along z-axis of the orthogonal projection with respect to their appearance in the SVG file.

### Scene 3
Location: airport terminal hall. There is waiting lounge with people sitting, some other are walking and robot moves around them casting laser rays that simulate lidar sensing.

Issue: when importing SVG files into blender, to avoid [loss of color and definition](https://blender.stackexchange.com/questions/51962/when-importing-svg-from-inkscape-losses-of-color-and-definition), components need to be layered in the same sequence they are layered in the SVG file. To accmplish that, use [Oscurart tools plugin](https://blender.stackexchange.com/questions/5156/how-to-distribute-objects-evenly) to distribute object evenly along z-axis. That way SVGs will othogonally be seen in the same way they are layered in the imported SVG drawing.

### Scene 4
Introduce the collision avoidance and indoor navigation functionalities - do it graphically, with symbols for each feature and affiliate with robot.

![Scene 04 - AI features: Collision avoidance and indoor navigation](https://github.com/miroslavradojevic/airport-assistant/blob/master/assets/sketch/scene_04.jpg)

### Scene 5
Demonstrate both by showing robot movement in a crowded terminal hall. Robot moves from left to right among passengers and shows rays representing either camera or laser (lidar).

### Scene 5.1 (TODO)
Give an overview of what is happening from the bird view: show the robot moving ahead with lidar rays reaching the surrounding objects. Put markers for the people and walls.

TODO: add drawing

### Scene 6
Similarly as with Scene 5, show symbols for the next set of AI functionalities: passenger guidance and passenger following. Animate it and show each feature with a symbol.

### Scene 7
Passenger with luggage stands in front of the robot while robots scans the passenger (again with simulated rays and symbol in the corner). The idea is that visual features of the passenger are learned for the subsequent following task.

![Scene 07 - Visual scan passenger](https://github.com/miroslavradojevic/airport-assistant/blob/master/assets/sketch/scene_07.jpg)

### Scene 8
Boarding pass is presented to the robot so that it knows what the destination is. It is scanned in a similar way as the passenger and symbols indicate that the destination gate is inferred from the scan.

![Scene 08 - Scan boarding pass, determine the destination gate](https://github.com/miroslavradojevic/airport-assistant/blob/master/assets/sketch/scene_08.jpg)

### Scene 9
Guidance mode: robot goes ahead while the passenger follows the robot in the direction towards the gate. Symbol in the top corner indicates that they are heading towards the gate read in the Scene 8

![Scene 09 - Move towards the destination gate](https://github.com/miroslavradojevic/airport-assistant/blob/master/assets/sketch/scene_09.jpg)

### Scene 9.1 (TODO)
Extend it with the bird-view mapping of the navigation, similarly as in Scene 5.1

### Scene 10
Passenger and robot reach the destination gate. Passenger picks up the luggage and reports at the gate desk before boarding - mission accomplished.

### Scene 11 (TODO)
Show and exploded view of the key hardware components used within the robot: lidar, camera, depth and inertial measurement. They can be seen as symbols that expand from the robot body.

### Scene 12 (TODO)
Give here (or perhaps at an earlier point in the animation) infomation about the numbers of transit passengers on some well-known transit airports. Some research info on transit passengers on key airports
[https://www.worldairportawards.com/worlds-best-transit-airports-2019/](https://www.worldairportawards.com/worlds-best-transit-airports-2019/)
[Schiphol](https://opendata.cbs.nl/statline/#/CBS/en/dataset/37478eng/table?dl=30C5B)
[Frankfurt](https://www.fraport.com/en/misc/binaer/traffic-figures/air-traffic-statistic/current_air_traffic_statistics/_jcr_content.file/air-traffic-statistics-2018.pdf)
[Heathrow](https://www.heathrow.com/company/about-heathrow/company-information/facts-and-figures)
Show pie chart for each airport and share of the transit passengers along with absolute numbers (there are millions). This gives info on how intensive such transport is and reasons for having a robot helper as changing gates can be tedious especially in an unknown environment.
 
### Scene 13
Show Nuctech logo at the very end.



