## Overview: <br> 
	 * This page provides an overview of work done by Rishab Shah in AESD Final Project - Health Monitoring System
## Video Link:<br> 
[Link to Project Video](https://drive.google.com/file/d/1lTasZAMR3vrqRyqHv8jKZ9AR6WonrP2z/view?usp=sharing)
## Video Outline: <br> 
	 * Setup the required Yocto environment on Raspberry pi 3 b+.  
	 * Setup the required Wifi, SSH configuration to enable wifi support for the Raspberry pi 3b+. Automated the process to configure wifi and connect to the required wifi network at boot.
	 * Researched and enabled the I2C support for a yocto environment and autoload the I2C module at boot.  
	 * Developed the user-space application for the MLX90614 non-contact temperature sensor and created the receipe for adding the package to the image.
	 * Developed the client code as a part of the server-client communication. Incorporated data processing in client code to display the values only when the person is near-by sensor. 
## Challenges: <br> 
	 * Understanding the yocto build system to bring-up the raspberry-pi.
	 * Making use of BMAP tool as the system did not boot up when it was flashed using DD tool.
	 * Getting the I2C based non-contact temperature sensor up and running.
	 * Setting up the yocto receipe for a reference using file based approach as opposed to the github based repo.
	 * Setting up the client side network using the correct IP address.
## Lessons Learned: <br> 
	 * I prepared the SD card for a hardware (R-pi) for first time and grapsed the idea of building a customised embedded linux system.
	 * I learnt about the agile methodology, markdown language and how the scrum system works as well as usage of github in issue tracking.
	 * I understood how Yocto is more convenient to use compared to buildroot once the process is understood and the importance of an incremental build approach.
	 * I learnt how to create yocot receipies, meta-layers and add packages. I learnt the difference and the similaritites when working on bare-metal against driver based approach.
	 * I learnt about how researching before working can significantly reduce the number of issues that could arise.
	
 
 
 
 
