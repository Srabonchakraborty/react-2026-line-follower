# REACT 2026 line follower

A line follower robot built for REACT 2026, the national robotics competition of the IEEE Student Branch at Southeast University. It reads the track with 16 sensors and has one mode for the obstacle track and two for the maze.

<img src="REACT%2026/sketch_sep24a/image1.jpeg" alt="The robot, with green wheels and a curved row of sensors at the front" width="420">

## Modes

| Mode | What it does |
| --- | --- |
| Obstacle Track | Follows the line with PID control. Where the line splits, it takes the left branch |
| Maze Dry Run | Explores the maze, turning left whenever it can, and records up to 39 turns |
| Maze Fast Run | Drives the recorded turns again |

The robot stops by itself on the black finish box.

## How it steers

Sensors far from the middle count for more, so a sharp bend gives a large error. As the error grows, the steering gets stronger and the robot slows down. If the line is lost, it turns towards the side where it last saw it.

The defaults are Kp 0.85, Ki 0, Kd 0.35, base speed 160 and top speed 210. All of them can be changed from the menu and are saved in EEPROM.

## Parts and pins

Written for an Arduino Nano or Uno.

| Part | Pins |
| --- | --- |
| 16 line sensors through a multiplexer | S0 to S3: 3, 4, 5, 6. Signal: A0 |
| Left motor | AIN1 12, AIN2 11, PWMA 10 |
| Right motor | BIN1 7, BIN2 8, PWMB 9 |
| SSD1306 screen, 128 x 64, I2C address 0x3C | SDA A4, SCL A5 |
| Buttons, connected to GND | Up A2, Down A1, Select A3, Back 2 |

## How to use it

1. In the Arduino IDE, install **SSD1306Ascii** and **ezButton**.
2. Open [`sketch_sep24a.ino`](REACT%2026/sketch_sep24a/sketch_sep24a.ino), choose your board and upload.
3. Put the robot on the line and choose **Calibrate**. It turns on the spot for 3.5 seconds.
4. Pick a mode in **Mode Select**, then choose **Start Run**.

## Still to do

- Shorten the maze path. The fast run repeats every turn of the dry run, dead ends included.
- Clear the old path from the menu. A second dry run now adds to the first one.
- Replace the timed left and right turns, which need retuning when the speed or battery changes.
