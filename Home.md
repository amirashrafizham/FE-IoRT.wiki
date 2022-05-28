# :robot: Blazor Robotics IoT Dashboard

## :thought_balloon: About
This is a Blazor WebAssembly dashboard project and has the following features :
- Remotely maneuvre a robot through a web browser [Feb 2022 Release]
- Retrieve and monitor IoT sensor data displayed on the dashboard [Feb 2022 Release]
- Camera video streaming in real-time [Apr 2022 Release]
- Ultrasonic sensor integration [Jun 2022 Release]


![MicrosoftTeams-image (4)](https://user-images.githubusercontent.com/59201954/157059323-35ff4bd5-6491-4976-825f-8644b4d21c55.png)

## :film_strip: Demo

<h6>Controlling the rover from a mobile device</h6>

<img src="https://user-images.githubusercontent.com/59201954/158006331-2770bfc3-a9bc-4d32-8133-aac5ad348dfb.GIF" height=100% width=100%>

   
<h6>Real-time camera stream from a tablet</h6>
   
<img src="https://user-images.githubusercontent.com/59201954/164914069-fded2c8c-8261-4e46-9780-7ad273335cc5.GIF" height=100% width=100%>


### Features to be added in the future: 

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