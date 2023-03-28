ROBOTIC PARTS:

•	Chassis: Aluminum plate 10 inches x 12 inches, 3mm thick

•	Motor: Mount 3D printed Motor Mount, using Allen bolt & nuts M3 x 10

•	Motor: DC gear motor with encoder 

•	Controller: 2WD/4WD controller 

•	Computer: Single Board Computer 

•	Wheels:  100mm wheels

•	Part One: Assembly of the robot (hardware)

**Part One: Assembly**
1.	Aluminum plate: Begin by attaching the motor mounts to the aluminum plate using M3 bolts and nuts. Make sure the motor mounts are level and straight. Next, attach the wheels to the motors using bolts and nuts. If you're building a four-wheel drive robot, attach the two additional motors to the other motor mounts. Finally, connect the motors to the controller using wires and the encoder wires to the appropriate pins on the controller.

2.	3D printed Motor Mount: To assemble the 3D printed motor mount, attach the motor to the motor mount using M3 bolts and nuts. Ensure that the motor is securely fastened to the mount. Then, attach the motor mount to the aluminum plate using bolts and nuts.

3.	DC gear motor with encoder: Connect the DC gear motor to the controller using wires. Typically, each motor will have two wires for power and two wires for the encoder. Ensure that the encoder wires are connected to the appropriate pins on the controller. Finally, test the motor using a multimeter to ensure that it is operating correctly.

4.	2WD/4WD controller: To connect the 2WD/4WD controller, use wires to connect the motors and encoder wires to the controller. Install the necessary software on the Single Board Computer to communicate with the controller. Then, configure the controller for two-wheel drive or four-wheel drive, depending on the specific design of the robot. Finally, test the controller to ensure that it can communicate with the motors and encoder correctly.

5.	Single Board Computer: Install the Single Board Computer onto the robot frame. Then, connect the Single Board Computer to the controller using a USB cable or other interface. Install the operating system (e.g., Raspberry Pi OS) onto the Single Board Computer. Finally, install the necessary software (e.g., Python, C++, or Arduino IDE) onto the computer to write code to control the robot.

**Part Two: Installing Arduino**

1.	Install the Arduino Integrated Development Environment (IDE) on your computer. You can download it from the Arduino website.
2.	Connect the Single Board Computer to your computer using a USB cable.
3.	Open the Arduino IDE and select the appropriate board and port settings. This will depend on the specific Single Board Computer and controller you are using.
4.	Upload a basic sketch to test the communication between the Single Board Computer and the controller. You can find example sketches in the Arduino IDE under File > Examples.

**Part Three: Testing**
1.	Power on the robot and ensure that all components are functioning correctly. Check that the motors are moving correctly and the encoder feedback is accurate.
2.	Test the wheels to ensure that they are spinning freely and do not wobble. Adjust as necessary.
3.	Test the motor control to ensure that the robot can move forward, backward, left, and right as expected. Use a simple test script to move the robot in different directions.
4.	Test the encoder feedback to ensure that the robot is moving accurately. Use an encoder reading script to confirm the accuracy of the feedback.
5.	If you encounter any issues, check the documentation and guides for your specific components. Additionally, the Hi-Techno Barrio Github repository contains source code for examples and applications that may be useful in troubleshooting issues.

**Part Four: Programming the Robot**

1.	Write code in the Arduino IDE to control the robot's movement based on encoder data and input from sensors, if applicable. Use the library for your specific controller to interface with it in your code.
2.	Upload the code to the Single Board Computer. Compile the code in the Arduino IDE and upload it to the Single Board Computer using the USB cable.
3.	Test the robot's movement using the new code. Use a script to test different movement patterns to ensure the robot is behaving as expected.
4.	Debug any issues and iterate on the code as needed. Use the Serial Monitor in the Arduino IDE to print debug information and troubleshoot any issues. Additionally, the Hi-Techno Barrio Github repository contains source code for examples and applications that may be useful in developing your code.
6.	The Hi-Techno Barrio Github repository contains a variety of resources for building and programming a XentrinoBot, including source code for examples and applications, documentation for specific components, and guides for building and troubleshooting the robot. Be sure to consult these resources if you encounter any issues or need additional information.
