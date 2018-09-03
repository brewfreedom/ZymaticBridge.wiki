This project builds on work from hotzenklotz's original python based picobrew-server https://github.com/hotzenklotz/picobrew-server/wiki/PicoBrew-API. The goal of the Zymatic bridge is to provide a local desktop run multi platform implementation of the Zymatic's brew API. Secondary goals are to improve on the overall feature-set of the brew api and deliver a few of the things that Pico-brew refuses to implement since they abandoned the Zymatic and its owners years ago.

ZymaticBridge is written in C# using .net core 2.1. In its current implementation it is a simple command line application that hosts a webapi that supports loading Beer xml files exported from the Picobrew.com recipe editor. Beersmith should work as well. I have not dived too deep into how the two platforms implement beer xml. Your mileage may vary.

You should be able to build the ZymaticBridge using any version of visual studio including community and mac editions as long as it supports .net core 2.1. You can probably get buy with the base SDK and just build from the command line. I'm lazy and have been drinking my beer so I'm using an IDE.
 

## DNS/Ports
Picobrew hardcoded the host name into the Zymatic with no way outside of the firmware to alter. That's right. If they ever forget to renew that domain. Its over. Your $1500 brew machine is a brick.
 

To address this you will need to redirect picobrew.com (not www just picobrew.com) to the IP address on your local network that is going to run the ZymaticBridge software. This is going to be different depending on your setup but let us all be thankful they did not have the wherewithal to implement SSL and certificate updates. Then this project would not be feasible without firmware changes.

Port 80 must be available on the machine running ZymaticBridge. If you are a developer by trade and have IIS on your windows machine this will be a pain point to unwind. There is no way around this without firmware changes or some type of proxy mechanism which will depend on your setup. 

## Running
Current build release is here https://github.com/brewfreedom/ZymaticBridge/blob/master/ZymaticBridge%20Release%200.0.2.zip

### Pre-requisites 
1.Install .net core 2.1 runtime https://www.microsoft.com/net/download/dotnet-core/2.1
2.Unzip the ZymaticBridge release
3.Update applicationsettings.json
  Change urls to your ip address
  Change RecipesFolder for where you want ZymaticBridge to load your recipe files
{
  "urls": "http://192.168.1.192:80",
  "RecipesFolder": "C:\\PicoBrew\\ZymaticBridge\\Recipes\\",
  "Logging": {
    "IncludeScopes": false,
    "Debug": {
      "LogLevel": {
        "Default": "Warning"
      }
    },
    "Console": {
      "LogLevel": {
        "Default": "Warning"
      }
    }
  }
}

4. from a command prompt type dotnet ZymaticBridge.dll
5. Brew