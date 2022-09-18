### About
The purpose of this tutorial is to guide you through being able to get readings from the ADXL343 accelerometer over the I2C bus on a beaglebone black.

### Hardware
* Beaglebone black/green\
![image](https://user-images.githubusercontent.com/71603173/187028984-e5cfc1a5-efea-4c51-96be-4238ee85f74a.png)
* ADXL343 accelerometer\
![image](https://user-images.githubusercontent.com/71603173/187028992-70a19c23-3cc3-4dfa-b25b-51d546983834.png)
* At least 4 solid core male-female wires
* 1 USB A to mini B cable

### Software
Any IDE or code editor, we recommend using [visual studio code](https://code.visualstudio.com/)\
Language: Python
[Helpful Documentation](https://www.w3schools.com/python/python_intro.asp)

### Data Sheets and Pinouts
Beaglebone Black Pinout\
![image](https://user-images.githubusercontent.com/71603173/187028998-339ef0c3-8bbf-4c99-81d8-ec90cbd61984.png) \
[Adxl343 accelerometer datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/ADXL343.pdf)

#### What is a Beaglebone?
A Beaglebone is essentially a mini computer. It has a processor, ram, memory, and runs an operating system. The operating system we use is Debian, a linux distribution. Using this mini computer, we can run devices such as science sensors, GPS’s, and the accelerometer you are about to hook up.

#### What is an accelerometer?
The ADXL343 is a digital accelerometer that you’ll be using today. This device measures acceleration in all the x, y and z axes and sends this data via a serial line using the I2C communication protocol.

#### What is I2C?
I2C offers two-way communication between a device such as the ADXL343 (slave) and the Beaglebone (master). Notice the SDA (Serial Data) and SCL (Serial Clock) pins on both the accelerometer and the beaglebone. \
I2C relies on the clock line (SCL) to keep time between the devices connected so that they can communicate at the same rate. The data line (SDA) is a shared data line between the devices. \
Each enabled with I2C also has an address. Try to find the address for the adxl343 accelerometer in the documentation sheet. \
[More on I2C](https://learn.sparkfun.com/tutorials/i2c/all)

#### What is SMBUS
SMBUS is a Python library used for reading and writing data using the I2C protocol. These [functions](http://wiki.erazor-zone.de/wiki:linux:python:smbus:doc) will usually run on the master device in order to read data from a slave(s) and to write commands to them. You will be using them to activate the accelerometer and retrieve data from it.

### Wiring and Set up
Pin 2: The GND (ground) cable is your negative power terminal. \
Pin 8: The VIN (voltage in) cable is your positive power terminal. \
Pin 19: The SCL (serial clock) cable is your clock cable. \
Pin 20: The SDA (serial data) cable is your data communication cable. \
Refer to the following wiring diagram: \
![image](https://user-images.githubusercontent.com/71603173/187029004-fc6b9abb-815b-41e2-a159-e2009281afba.png)

### Starter code
To get the started code, open up a new terminal window, clone the embedded test bench repository, and make a beaglebone tutorial branch\
```$ git clone https://github.com/umrover/embedded-testbench/``` (if not already cloned)\
`$ cd embedded-testbench`\
`$ git checkout tutorials`\
```$ git checkout -b <name>-beaglebone-tutorial```\
Open up the accel.py file in the repository found in the beaglebone_tutorial folder in vscode or an IDE of your choice.


#### What is a register?
A register is a direction to a place on a device such as the accelerometer that one can access data from or send commands to. The registers we will be using hold the acceleration data we are looking for. The types of data that can be read and written to each register can be found on the datasheet. You can look up various other addresses on the datasheet.

#### What is an I2C address?
This is the address that allows us to specify which I2C device we are querying since a master device can have multiple slaves.
The accelerometer I2C address and registers we will need to write to and read from are summarized here. They are typically written in hexadecimal.
Useful addresses and registers. These come from the adxl343 datasheet.
![image](https://user-images.githubusercontent.com/71603173/187029012-345eed90-5d60-4e66-911d-1b080bbc2c32.png)

#### What is LSB and MSB?
The Most Significant Bit and Least Significant Bit are a way for the data to be separated by significance. To get a full reading from the accelerometer, we must combine these two numbers. Essentially the data is split into two pieces and these are in two separate registers on the device. \
As an analogy to this, imagine you have the number 2048. In MSB/LSB format it could be split up as 20 and 48. In order to combine the two correctly, you have to shift 20 over 2 decimal places (multiply by 10^2) and then add it to 48.\
When it comes to retrieving and combining the data of the MSB and LSB registers, the idea is the same. \
Splitting the data to be sent in two registers allows for higher precision data to be sent. [More in depth info](https://bit-calculator.com/most-and-least-significant-bit).

#### How interface with the register?
For reading data from registers we will be using the [python smbus module](http://wiki.erazor-zone.de/wiki:linux:python:smbus:doc). \
Specifically we will be using the ```read_byte_data(addr, cmd)``` function inside of your ```read_data(num)``` function. \
To write to a register, we will be using the ```write_byte_data(device i2c address, cmd, data)``` function.

Since this functions are part of a class, we create an SMBus object at the start of your code called `bus` \
All smbus functions in your code must be called using `bus.<function>` \
For example: `bus.read_byte_data(addr, cmd)` 

The first step of this project is to write to the accelerometer's power&sleep register and get it out of sleep mode. \
We must use the `bus.write_byte_data(addr, cmd, data)` function for this. \
As implied by the parameters of the function, we must know three things: 
- the i2c address of the accelerometer
- the hexidecimal value of the register we want to write to (or sometimes it is called the command) 
- the hexidecimal value we want to set that register to be 

The i2c address of the device can be found in the datasheet listed as 'i2c address'. Take a look at page 16 in the datasheet. \
For our use case, the ALT ADDRESS pin is grounded. 

The register we want to write to is the power&sleep register. \
Take a look at page 23 of the datasheet under 'POWER_CTL(Read/Write)' \
Listed next to it is 0x2D, which is the hex value of the register we want to write to. 

How do you know what hexadecimal data to set that register to be? You have to take a further look at the register. \
![image](https://user-images.githubusercontent.com/71603173/187029021-55011d31-57e8-44f6-ba08-55f865c9f4ed.png) \
This is a picture from the datasheet. It shows us that register 0x2D is an 8 bit register, and labels each bit. \
Below this on page 26/27 of the datasheet is a description of each bit, and what setting it to be a 0 or 1 means.

To summarize: \
Bits 7 and 6 are automatically set to be zeros.

Bit 5, the Link bit, has to do with interrupts, which we are not using so it can be set to 0. 

Bit 4, the AUTO_SLEEP bit, automatically puts the device into sleep mode if it detects inactivity. It says\
if the link bit is a zero this bit must also be set to 0. 

Below is a description of bit 3, the Measure bit. \
![image](https://user-images.githubusercontent.com/71603173/187029031-6fc9fb03-5297-4137-9190-27e06a61c811.png)\
According to the description, in order to place the accelerometer into measurement mode, we need to set that bit to 1. 

Bit 2, the Sleep bit, puts the device into sleep mode if it is set to 1, so we want to set this to 0. 

Bits 1 and 0, the Wakeup bits control the frequency of readings in sleep mode, which is off, so we can leave these as 00 \
(since there are two of them).

More in depth descriptions are in the datasheet. \
![image](https://user-images.githubusercontent.com/71603173/187029033-cba385a5-51d5-452b-b5bd-b266f6435be6.png)

Overall, this gives us a bit string of `00001000` which is what we want to set the register to be. \
For ease of readability we usually send this over as a base 16 hexidecimal value. Our bit string is currently in binary (base 2) \
so we need to convert it to base 16. [Here](https://www.rapidtables.com/convert/number/hex-to-decimal.html) is a good online \
converter for going from binary to hex. Go ahead and use that calculator to convert the binary string to hex.\
A thing to note about hex values is that they are all prefixed by `0x`.

With these three pieces of information we can now enable the accelerometer. \
Using write_byte_data you can do this in your accelerometer code like so: \
`bus.write_byte_data(<insert i2c address>, <insert register to write to>, <insert hex value to set register to>)`

#### Further Instructions 
What you need to do for this sensor is pretty similar to what you already have done in the arduino code: \
initalize the sensor, and read x,y,z data from it. The starter code along with this tutorial has some hints om what to do. \
Make sure you're taking a close look at the datasheet and all the registers to verify that you are turning the \
accelerometer on with all the correct bits set in the relevant registers, having it read data correctly, \
and for what values you need for unit conversions to m/s^2. \
Feel free to reach out to the esw lead or other returning members for guidance!

### Compiling 
Before you test your code you will want to see that it can 'compile' (python is interpreted so it doesn't really compile). \
You do not necessarily need any hardware for this. Assuming you have python3 installed on your device, in the terminal run\
`$ python3 accel.py`\
Don't move on to the next step unless the only errors showing up are SMBus or IOErrors.

### Testing
To test the code you’ve written, first you’ll need to log into the beaglebone. Turn on the beaglebone (by plugging in the power USB cable) and wait a minute for it to boot up. You will be logging in via a protocol called SSH. SSH stands for “secure shell” and it is basically a way for logging into the beaglebone securely. It uses a method called public-key cryptography to authenticate access to a computer from a remote user. [More on SSH](https://en.wikipedia.org/wiki/Secure_Shell).
You log in using the following command:\
```$ ssh debian@192.168.7.2``` followed by\
```$ temppwd```\
Debian is the “flavor” of linux running on the beaglebones while 192.168.7.2 is the dedicated address for ssh connections on the beaglebone.
Once you have logged into the beaglebone, you will want to get your code onto it. We will do this via secure copy protocol (SCP). This is a way to securely copy files via an SSH connection. It also uses a similar method of encryption as SSH. [More on SCP](https://en.wikipedia.org/wiki/Secure_copy).
Copying over a file involves the following command structure:
```scp [sender path] [receiver path]```\
Example with accel.py being sent to the beaglebone. This will only work if you are currently in the same directory as accel.py and it will copy accel.py to the home directory of the beaglebone.
```$ scp accel.py debian@192.168.7.2:/home/debian```\
Make sure the path you give is one leading to the file you want to send or receive. These paths can be relative or absolute.
Once you have the file copied over onto the beaglebone, it is time to run it. Navigate to the directory you installed it in and run it using python3:
You should see your acceleration values start to print from the console.

### Debugging
Check your wiring, loose cables do not mix well with I2C. \
Check for typos in your code and commands. \
Check the datasheet to make sure e v e r y t h i n g is set correctly. \
If the beaglebone gets stuck in an infinite loop, ctrl-c or ctrl-d should be able to break it out of the loop.

### Congratulations!
You have completed the Accelerometer on Beaglebone Tutorial! Contact the esw lead for further instructions. 