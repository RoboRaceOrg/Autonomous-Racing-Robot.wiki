## Installing the AVR core
The classic Arduino boards, including the favorites UNO, Nano and Mega, requires the AVR core to be installed to compile and upload sketches to your board.

Fortunately, the classic IDE (Legacy) comes with the AVR core already pre-installed. This means that we only need to download and install the editor to start using our Arduino products.

In this tutorial, we will simply show how to select the right board, choose the right port, and how to upload the classic blink example to our board, a simple program that makes your LED blink every second.

You can download the editor from [Arduino's software page](https://www.arduino.cc/en/software).

Boards using the AVR core
Arduino UNO R3
Arduino Mega2560
Arduino Nano (classic)
Arduino Micro
Arduino Leonardo
UNO Mini LE
Retired boards using the AVR core
There are several retired boards that uses the AVR core, but are no longer available from our store. You can see all of them in the list of boards in the editor.

List of all boards using the AVR core.
List of all boards using the AVR core.

## Downloading and installing
First, we need to download the Arduino IDE, which can be done from the [software page](https://www.arduino.cc/en/software).

Install the Arduino IDE on your local machine.
* [Linux](Arduino-IDE-1-Installation-(Linux))
* [Windows](Arduino-IDE-1-Installation-(Windows))

Open the Arduino IDE.

## Layout of Arduino IDE 1.8.x

![Arduino-IDE-Interface](https://github.com/RoboRaceOrg/Autonomous-Racing-Robot/assets/139197095/08943b5e-89ea-401a-90b9-7826e8cf1056)

## Choosing the board
First, we need to select the right core & board. This is done by navigating to Tools > Board > Arduino AVR Boards > Board. Make sure you select the board that you are using. In this case, we are using an Arduino UNO.

![Arduino-IDE-Board-Manager](https://github.com/RoboRaceOrg/Autonomous-Racing-Robot/assets/139197095/902bc667-ef93-4fb2-b77d-9af944d70ce6)

Select the board.

## Selecting the port
Now, let's make sure that our board is found by our computer, by selecting the port. Regardless what kind of program we are uploading to the board, we always need to choose the port for the board we are using. This is simply done by navigating to Tools > Port, where you select your board from the list.

![Arduino-Serial-Port](https://github.com/RoboRaceOrg/Autonomous-Racing-Robot/assets/139197095/5582f6bd-f1e1-4651-86c1-2924581f0043)

Selecting the right board and port.

This will look different depending on what kind of operative system you are using.

For Windows users, it could look like this:
<COM9> (Arduino Uno)

For MAC users, it could look like this:
/dev/cu.usbmodem14112 (Arduino Uno)

## Uploading a simple example
You are now ready to start using your board! The easiest way to check that everything is working, is to upload just a simple blink example to your board. This is done by navigating to File > Examples > 01.Basics > Blink.

![Arduino-Example-Code](https://github.com/RoboRaceOrg/Autonomous-Racing-Robot/assets/139197095/8aab1c55-735d-42f8-8f77-caf95e1cd21d)

Selecting the blink example.

To upload the sketch, simply click on the arrow in the top left corner. This process takes a few seconds, and it is important to not disconnect the board during this process.

![Arduino-LED-Blink-Code](https://github.com/RoboRaceOrg/Autonomous-Racing-Robot/assets/139197095/12de2c4b-bb64-40cf-885a-09dab09b40a1)

Uploading the sketch.

When the code is uploaded, the text "Done uploading." is visible in the bottom left corner.

![Uploading-Code-on-Arduino](https://github.com/RoboRaceOrg/Autonomous-Racing-Robot/assets/139197095/17546149-a676-4359-9d7c-3ea481493664)

If you look closely at your board, you will notice an orange LED blink with an interval of one second. This means you have successfully uploaded a program to your board.