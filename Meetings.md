## Meeting 01

### Standup

* getting a overview
* testing [OpenCV in Python](https://pypi.org/project/opencv-python/)
* some diagrams
* opend issues

## Meeting 02 (19.10.21)

### Standup

* finalise requirements
* feature detection -> prototypes
* opened more issues

### General concept:

![](https://i.imgur.com/7WLPWLp.png)

provider is seperate for testing, rewriting

### Conditions:
* camera stream hd ready
* maybe good lighting conditions with an extern led


### Configs:

* decided on json (xml not completly out yet) format -> not incscape (overhead)
* could be saved local/database -> probably best as a zip online in a cloud

### Debug/log

Could serve in terminal/log files

### Code Style

* Pep 8 style 
* docu -> sphinx basic

## Meeting 03

### Standup

 - orb algorthim did not work -> scaled/3d boards do not work
 - feature detection for outlining the board (rectangle)
 - trying to move, rotate and scale the picture to map the leds from the confing to the picture
 - if cornors are put in manualy it works
 - began writing a config editor within a incscape plugin 

### For next week

 - working on detecting the board without user input
 - extracting LEDs from pares picture
