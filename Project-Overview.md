This page is a template for final project related scheduling tasks

## Helpful markdown links:
[organizing-information-with-tables](https://help.github.com/en/articles/organizing-information-with-tables)
# 2D Object Scanner 
## Overview
The goal of this project is to create a 2D object scanner by creating an array of IR emitter-receiver LEDs or a Light Dependent Photoresistor and send this data over to another application via socket programming. The received data is then transformed into the corresponding shape/outline of the target object and displayed as a matrix. We will use Raspberry Pi for the same and have two Raspberry Pis talking via socket communication. The choice between LDR and IR sensors depends on the sensors available and their sensing angle as each sensor in our array needs to independently aquire data without the neighboring sensor disturbing it. 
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
We shall make use of our learnings in the assignments about socket communication for our project, since we use this to talk between out two Raspberry Pis. We shall also use the learnings and usage of Buildroot that we studied in this course for this project.  

## New Content
The light sensing is new content for us. We also need to explore and verify the socket communication between two Raspberry Pis on buildroot.  

## Shared Material 
NA

## Source Code Organization
Buildroot base will in this [GithubLink](https://github.com/cu-ecen-aeld/final-project-chaisuresh)

Sensor data and other interface code will be in this [GithubLink](https://github.com/cu-ecen-aeld/final-project-Sharath-Jonnala) 

## Team project members
-Chaithra Suresh

-Sharath Jonnala

## Group Overview
Sharath's responsibilities: 
* LED array 
* Make the data ready to Transmit
* Compile and configure Buildroot
* Process the received data to mirror the scanned object


Chaithra's responsibilities: 
* Interfacing and getting sensor data to R-Pi
* Transmit over the socket
* Receive data from the socket
* Display this image in an appropriate format

## Schedule Page

## Status Icons

Please use these status icons for the status column:

:x: Not started (Issue should include DoD)

:heavy_check_mark: Complete (Issue should contain detail about implementation, DoD in description should be up to date)

:heavy_plus_sign: In Progress (Issue have up to date DoD, should contain detail about status)

:red_circle: Blocked (Issue should include DoD and contain link to blocker)

## Project Backlog
| Target Milestone | Status             | Owner            | Issue Link       |
| ---------------- | -------------      | ---------------- | ---------------- |
| Sprint 1     | :x:  |     TBD          |  |
| Sprint 1     | :x:       |   TBD           |  |
| Sprint 1     | :x:                |    TBD           |  |
| Sprint 2     | :x:       | TBD              |  |
| Sprint 2     | :x:       | TBD              |  |
| Sprint 3     | :x:      | TBD              |  |