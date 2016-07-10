
The goal is to use an Arduino, a USB host shield, and a Bluetooth dongle to control an RC car from a PS3 controller. To do this an RC car, Arduino Uno, USB host shield, Bluetooth dongle, PS3 controller, 9V battery, and a 9V clip to 2.1 mm plug will be required.
![](https://s31.postimg.org/we72mmdnf/IMG_0464_1.jpg)


## Step 1: Mounting the USB Shield to the Arduino

The USB Shield simply attaches to the Arduino as shown
![](https://s32.postimg.org/5f49yln45/IMG_0469_1.jpg)

## Step 2: Preparing the PS3 Bluetooth Library in the Arduino IDE

First the USB_Host_Shield_2.0 .zip library was downloaded from the this repository. (Originally developed by [circuitsathome.com](http://www.circuitsathome.com))

Next, the library was added in the Arduino IDE by clicking Sketch -> Include Library -> Add .zip Library
Then select the USB_Host_Shield_2.0 library from your downloads

## Step 3: Preparing the Host Shield

Before the dongle can communicate with the PS3 controller, the Host Shield must know the PS3 master address and the dongle address.

The dongle was plugged into the Host Shield. Next, the Arduino was connected to a computer via USB. Next, the example sketch was uploaded from the library perviously installed just installed. This is done through File -> Examples -> USB_Host_Shield_2.0 -> Bluetooth ->PS3BT

Next, the upload button was pressed. After the sketch was uploaded, the status can be checked in the Serial window which is found by pressing the magnifying glass in the top right corner. Note the baud rate will need to be changed to 115200.

The Host shield should now have the dongle address. Next, the dongle was disconnected and the PS3 controller was plugged into the Host Shield. 

The Host Shield should now have both the dongle and the PS3 addresses. PS3 controller was unplugged and the dongle was plugged in. The PS3 controller was connected to the dongle by pressing the PS button. The lights should flash and eventually the 1 light should remain lit. This means the controller was successfully connected.

## Step 4 Observing the Original RC Receiver Pulse Width Modulation Outputs (PWM).
This step's goal is to observe the original pulse waves the receiver sends to the steering servo and the Electronic Speed Controller (ESC) so the pulses can be closely replicated by the Arduino.

3 states were observed for both the steering servo and the ESC.
ESC: normal, full throttle, full reverse
steering servo: normal, full right, full left

An oscilloscope was used to capture these images of the waveforms. Below is an example capture of the resting waveform for the ESC.
![](https://s32.postimg.org/edz94bajp/Orig_Period_and_Amp.png)

## Step 5 Uploading the RC code to the Arduino

Now that the PS3 controller can communicate with the Arduino through the USB Host Shield, the code to control the Arduino can be uploaded. The code can be found in a text file on this repository.

A new sketch was created and the code was copy-pasted and uploaded.

## Step 6 Observe the Arduino PWM
In a repeat of step four but this time for the Arduino, the original code maps the analog stick to the same waveform so specifying between ESC and steering servo is not necessary.

The oscilloscope recorded the following waveforms:

## Step 7 Calculating Vout of the PWM signals
In order to determine if the Arduino PWM signals will be effective at controlling the RC car, the output voltage of the signals were calculated. Output voltage is given by this equation   
Vout= (Time on(ms)/period(ms))*Amplitude(V).

### RC PWM signals:
Steering:  
Resting:       (1.40/16) * 3.2625 = .285469 V  
Full Left:     (1.78/16) * 3.2625 = .362953 V  
Full Right:    (1.04/16) * 3.2625 = .212063 V

ESC:  
Resting:       (1.48/16) * 3.2625 = .301781 V  
Full Throttle: (1.78/16) * 3.2625 = .403734 V  
Full Reverse:  (.960/16) * 3.2625 = .19575 V  
### Arduino PWM Signals  
Resting:       (1.48/20) * 4.40 = .3256 V  
Maximum:       (2.42/20) * 4.40 = .5324 V  
Minimum:       (.560/20) * 4.40 = .1232 V

### Comparison
The Original RC signals were compared to the Arduino Signals and it became clear the code would have to be adjusted to control the RC car well.  

##Step 8: Best fitting the code
The code was revisited and through trial and error was modified several times to best fit the original RC PWM signals. There were some problems with this as the number were not lining up exactly. The code was tested on the car an the resulting code was uploaded to the repository under PS3BlueToothRevised.txt. The resulting output voltages are as follows:  
Steering:  
Resting:       (1.48/20) * 4.4 = .3256 V  
Full Left:     (1.99/20) * 4.4 = .4378 V  
Full Right:    (.957/16) * 4.4 = .21054 V

ESC:  
Resting:       (1.46/20) * 4.4 = .3212 V  
Full Throttle: (2.0/20) * 4.4 = .44 V  
Full Reverse:  (.936/20) * 4.4 = .20592 V  

##Step 9: Wiring the Arduino to the ESC and the steering servo
The Arduino was wired per this schematic
![](https://s31.postimg.org/caq5p10xn/schematic.png)
here is a picture of the real life model
![](https://s32.postimg.org/oxpdnzprp/IMG_0434_1.jpg)
##Step 10: Creating a mounting plate for the Arduino and battery
A plexiglass piece was attached to the top of the RC car to mount the Arduino and 9v battery