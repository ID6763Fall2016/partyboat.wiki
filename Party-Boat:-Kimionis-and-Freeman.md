By John Kimionis and Colin Freeman.

<iframe src="https://player.vimeo.com/video/181874919" width="800" height="450" frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen></iframe>
<p><a href="https://vimeo.com/181874919">PartyBoat: overloading an Arduino board with sensors and outputs</a> from <a href="https://vimeo.com/user8622045">Colin Freeman</a> on <a href="https://vimeo.com">Vimeo</a>.</p>

Introduction:

The Goal of this project was to connect and combine as many sensors and outputs to an Atmega controller board as possible.  We started the project working with the Intel Galileo Version 1 board, which we dropped after about 1 hour of trying to debug the board's firmware and realizing that the total DC output current on all I/O lines was 80 mA.  This seemed problematic for the total number of inputs and outputs we had in mind.  John had an Arduino Mega clone board with many more outputs so we decided to work with that.

We started by adding the humidity sensor, the keypad input, a light sensor, a buzzer, a potentiometer, the ultrasound sensor and an LED using individual sketches to debug each module.  Then we added the barometric pressure sensor with its own breadboard because it used 3.3 volts versus the 5 volts the other addons were using.

Issues:

When we added the LED strip we started to hit the limit in terms of current draw on the board using the standard loop that the Arduino IDE offers.  In addition, we wanted the lights to blink slower without having to add a costly "loop" with a delay. To fix this we added a library for events in order to control the LED with a force sensor separate from the keypad and other device loops which needed to run at a faster rate.  You can check the library out at https://github.com/igormiktor/arduino-EventManager.

We wanted to add a serial monitor and a servo to raise the party flags.  However, the power to the LED for the monitor and the servomoter power requirements were finally too much for the board and it started to reset on its own.  We added an extra 5 volt power supply just for the servo and LED back light and everything worked fine.

When we started printing serial output messages based on each sensor's safety event, we ran into a problem with uploading the sketch to the board. It turned out to be a problem with adding three exclamation points in a string which causes problems with the analog output from the IDE.  We found a post related to this bug and other issues with uploading sketches here http://arduino.stackexchange.com/questions/13292/have-i-bricked-my-arduino-uno-problems-with-uploading-to-board.