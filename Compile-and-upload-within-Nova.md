To really leverage Nova for Arduino code development you need to be able to compile and upload from within Nova. Fortunately those guys over at Arduino have a set of command line tools that allow you to do exactly this.

## Arduino-CLI

Arduino-CLI is essentially an interface free version of the Arduino environment. It allows you to perform code compilation and uploading direct from the command line. Nova can use this ability within its 'Tasks' feature to run terminal commands. 

## Installation

Installation of Arduino-CLI is pretty straight-forwards and can be achieved a number of different ways as outlined on the [official installation support page](https://arduino.github.io/arduino-cli/latest/installation/) The method I used was to install it using homebrew:

```
brew update
brew install arduino-cli
```

## Setting up the working environment

Just like the regular IDE, you will also need to install the library for your particular board. 

The first thing to do is update the index by issuing the following command from the terminal

```arduino-cli core update-index```

After connecting the board to your PC by using the USB cable, you should be able to check whether it's been recognized by running:

```arduino-cli board list```

In this example, the MKR1000 board was recognized and from the output of the command you see the platform core called arduino:samd is the one that needs to be installed to make it work.

```
$ arduino-cli board list
Port         Type              Board Name              FQBN                 Core
/dev/ttyACM1 Serial Port (USB) Arduino/Genuino MKR1000 arduino:samd:mkr1000 arduino:samd
```

Go ahead and install it

```arduino-cli core install arduino:samd```

You can verify if it is installed by running the command:

```arduino-cli core list```

Which will list the installed core

Cool. That's basically it. Now the compile and upload commands will work.

There's a lot more detailed instructions including how to install 3rd party boards on the official [Arduino-CLI support page](https://arduino.github.io/arduino-cli/latest/getting-started/)

### Compiling

![Nova-tasks](https://user-images.githubusercontent.com/3038710/129142040-6943fff2-4ae8-4e03-8202-9a5878927429.jpg)

I have a Nova build task set up for compiling. You can create a build task by clicking on the Project name from within Nova to open the project settings dialog. Next to the section labelled 'Tasks' you will see a '+' button. Hit it to add a new task. I called Mine 'Arduino'

The terminal command you need to invoke will differ depending on your port and board. There may also be additional parameters that you need to pass to the compiler, for instance, with the ESP32 board you need to pass the partition scheme information.

```arduino-cli compile -p /dev/cu.usbserial-020P1QCF -b esp32:esp32:esp32:PartitionScheme=no_ota ESP32/DIY-Flow-Bench/DIY-Flow_Bench -v```

A quick breakdown of the above command...

- **-p /dev/cu.usbserial-020P1QCF** This is the port. You can get most easily this info from the regular Arduino editor. 
- **-b esp32:esp32:esp32** This is the FQBN (Fully Qualified Board Name). You can get this from the board list command above 
- **PartitionScheme=no_ota** Additional parameters are here (if required)
- **ESP32/DIY-Flow-Bench/DIY-Flow_Bench** The project path is next
- -v this signifies verbose output

### Uploading

Uploading uses a similar command and again may require additional parameters, depending on the requirements for your particular board

```
arduino-cli upload -p /dev/cu.usbserial-020P1QCF -b esp32:esp32:esp32:FlashMode=qio,UploadSpeed=115200,PartitionScheme=no_ota ESP32/DIY-Flow-Bench/DIY-Flow_Bench -v
```

You should consider the Arduino integration on a project-to-project basis. When you create the tasks for compiling and uploading they are tied to the project, additionally the port and path to the project are also hard within the terminal command. As such there's no real point in trying to manage this a global script, it's far easier to just set it up for each project.

## Compiler Errors

<img width="2009" alt="Compile Errors" src="https://user-images.githubusercontent.com/3038710/128175447-c706d38d-9905-49e1-8b5c-73433802f21c.png">

You can see the compiler output in the 'Arduino Build' task in the bottom panel. Also note that the errors are displayed in the sidebar as well as highlighted in the editor. 

Clicking on the error in the sidebar will take you to the relevant line in the code. Note that errors in the sidebar are also grouped by file. 

A tad more user friendly than the Arduino editor.

