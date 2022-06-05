
![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

[![Build Status](https://dev.azure.com/amirashrafizham7/IoT%20RaspberryPI/_apis/build/status/Frontend%20-%20IoRT%20Raspberry%20Pi?branchName=master)](https://dev.azure.com/amirashrafizham7/IoT%20RaspberryPI/_build/latest?definitionId=5&branchName=master) 
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=amirashrafizham_FE-IoRT&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=amirashrafizham_FE-IoRT)


![Azure DevOps builds](https://img.shields.io/azure-devops/build/amirashrafizham7/3cd2d062-7beb-450b-835a-acb34a7cc906/5)
![Azure DevOps releases](https://vsrm.dev.azure.com/amirashrafizham7/_apis/public/Release/badge/3cd2d062-7beb-450b-835a-acb34a7cc906/5/5)

## :thought_balloon: About
This is a Blazor WebAssembly dashboard project and has the following features :
- Remotely maneuvre a robot through a web browser [Feb 2022 Release]
- Retrieve and monitor IoT sensor data displayed on the dashboard [Feb 2022 Release]
- Camera video streaming in real-time [Apr 2022 Release]
- Drone Control Panel [June 2022 Release]

<img width="1511" alt="Screenshot 2022-06-05 at 10 08 14 PM" src="https://user-images.githubusercontent.com/59201954/172054848-697d0874-22b1-4f3c-9234-f1d27ae31943.png">

<img width="1510" alt="Screenshot 2022-06-05 at 5 45 46 PM" src="https://user-images.githubusercontent.com/59201954/172054856-5666cf3b-7668-4293-9e47-77b180e06f6e.png">

## :film_strip: Demo

<h6>Controlling the rover from a mobile device</h6>

<img src="https://user-images.githubusercontent.com/59201954/158006331-2770bfc3-a9bc-4d32-8133-aac5ad348dfb.GIF" height=100% width=100%>

   
<h6>Real-time camera stream from a tablet</h6>
   
<img src="https://user-images.githubusercontent.com/59201954/164914069-fded2c8c-8261-4e46-9780-7ad273335cc5.GIF" height=100% width=100%>


### Features to be added in future release  

1. **Robot Control Panel module**
   - SignalR and BackgroundService to enable real-time IoT sensor monitoring (Temperature, Humidity, Pressure)
   - Ultrasonic sensor chart to detect collision
   - Robot speed sensor chart to monitor the rover's speed
   - Battery status chart to monitor the leftover battery on the RaspberryPi

2. **Weather Station module**
   - Line chart to monitor sensor trends for T-10 seconds 

3. **DevSecOps**
   - Perform Static Code Analysis with SonarCloud :white_check_mark:
   - Perform unit testing with XUnit
   - Integrate unit testing into CI Pipeline and generate code coverage

![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)