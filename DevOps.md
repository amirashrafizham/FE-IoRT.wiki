## :rocket:	CICD
Due to the limitation of the 32-bit Pi-Top OS as of Apr 2022, the project will be built using .NET 6 on local machine and configured to .NET 5 on the server. These are the steps to build and release the code to the RaspberryPi Server

1. From local machine, push the latest code update to Github
2. Azure Pipelines will automatically trigger the CI pipeline
3. The CI pipeline will download `.csproj` and `Dockerfile.dev` hosted on Azure DevOps secure file. These files are configured for .NET5
4. Overwrite `.csproj` and store `Dockerfile.dev` from `$(Agent.TempDirectory)` to `$(Build.Repository.LocalPath)`
5. Build and containerize the code using Dockerfile.dev. The Dockerfile has the following main commands
     - `dotnet restore`
     - `dotnet publish`
     - Copy all files into Nginx runtime
6. Push to Dockerhub for backup
7. Azure Pipelines will then automatically trigger the CD pipeline with the following main commands
   - `docker stop` old image
   - `docker remove` old image
   - `docker run` new image with privileged access, detached mode, restart-unless-stop and point to port 5005
   - `docker remove` images on the server with `<None>` label

![Screenshot 2022-03-07 232948](https://user-images.githubusercontent.com/59201954/157064781-43e44d84-d6b8-48d5-ae83-64f3ec48f372.png)

![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

## :artificial_satellite: Connectivity

To connect to the dashboard, ensure the client device and the RaspberryPi are within the same wi-fi network. Next point the IP address of the RaspberryPi with port 5005 on the web browser   
![Screenshot 2022-03-10 181115](https://user-images.githubusercontent.com/59201954/157641971-4c602f13-9307-4d59-bbfb-fb91f93c730a.png)

   
   
To connect to the dashboard without any wi-fi network, use an Ethernet cable connection to prevent network latency as the download size of .NET 5 Blazor Wasm is large. To access the dashboard, simply plug the ethernet cable to the client device and point the hostname of the RaspberryPi with port 5005 on the web browser
![Screenshot 2022-03-10 182338](https://user-images.githubusercontent.com/59201954/157642218-4b06e029-31ad-4001-9929-9728aa58bb24.png)


  
![-----------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)




