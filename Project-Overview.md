This page is a template for final project related scheduling tasks

## Helpful markdown links:
[organizing-information-with-tables](https://help.github.com/en/articles/organizing-information-with-tables)
# 2D Object Scanner 
## Overview
The goal of this project is to create a 2D object scanner by creating a 10x10 array of IR emitter-receiver LEDs or a Light Dependent Photoresistor and send this data over to another application via socket programming. The received data is then transformed into the corresponding shape/outline of the target object and displayed as a matrix. We will use Raspberry Pi for the same and have two Raspberry Pis talking via socket communication. The choice between LDR and IR sensors depends on the sensors available and their sensing angle as each sensor in our array needs to independently acquire data without the neighboring sensor disturbing it. 

### Goals and Motivation
The main goal of this project is to interface the light sensor and LED array with an RPi to get appropriate readings corresponding to object blocking the light and implement this interface as a sender-receiver model where the receiver receives the sensor data and converts it into a presentable format. This transmission of data happens over socket communication. The main motivation is to learn interfacing of sensors as the device drivers with Linux kernel and create and dump this kernel image onto the RPi to observe a fully functional 2D scanner.

### Block Diagram 
![block diagram](https://github.com/cu-ecen-aeld/final-project-chaisuresh/blob/master/wiki_images/Block-diagram.png)


## Target Build System
We will use Buildroot for this project. 

## Hardware Platform
We shall use Raspberry Pi as our Hardware for this project. 
We are yet to decide if we will be using LDRs or IR LEDs as our sensing mechanism. 

## Open Source Projects Used
NA

## Previously Discussed Contents
We shall make use of our learnings from the assignments about socket communication for our project, since we use this to talk between our two Raspberry Pis. We shall also use the learnings and usage of Buildroot that we studied in this course for this project.  

## New Content
The light sensing is new content for us. We also need to explore and verify the socket communication between two Raspberry Pis on buildroot.  

## Shared Material 
NA

## Source Code Organization
Buildroot base for Transmitter will be in this [Github Link](https://github.com/cu-ecen-aeld/final-project-chaisuresh)

Buildroot base for Receiver will be in this [Github Link](https://github.com/cu-ecen-aeld/final-project-Sharath-Jonnala) 

Sensor data and other interface code will be in this [Shared Github Link](https://github.com/cu-ecen-aeld/final-project-chaithra-sharath)

## Team project members
-Chaithra Suresh

Role

* Hardware bring-up and interfacing with RPi
* Integrate the sensor interfaced code with buildroot and program it to the RPi

-Sharath Jonnala

Role

* Create algorithm for converting sensor data to a presentable format that represents the scanned object
* Integrate the conversion algorithm with buildroot and program it to the other RPi

## Group Overview
Sharath's responsibilities: 
* Create the 10x10 LED sensor array 
* Process and organize the sensor data 
* Compile and configure Buildroot for Receiver
* Process the received data to mirror the scanned object


Chaithra's responsibilities: 
* Interfacing the sensor array with the R-Pi
* Compile and configure Buildroot for Transmitter
* Transmit over the socket
* Receive data from the socket
* Display this data in an appropriate format

## Schedule Page
Link for schedule Page [Schedule-Page-link](https://github.com/cu-ecen-aeld/final-project-chaisuresh/wiki/Project-Schedule)
