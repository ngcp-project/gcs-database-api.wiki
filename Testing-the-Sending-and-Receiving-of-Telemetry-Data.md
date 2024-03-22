# Testing the Sending and Receiving of Telemetry Data
This page provides instructions on how to set up and test:
* The RabbitMQ connection from vehicle integration to backend
* The WebSocket connection between frontend and backend
* The saving of telemetry data to the Redis database

## Prerequisites
1. Install [.NET 7.0](https://dotnet.microsoft.com/en-us/download/dotnet/7.0)
2. Setup [Docket Container](https://github.com/Northrop-Grumman-Collaboration-Project/gcs-database-api/wiki/Docker-Setup)
3. Setup Python virtual environment

## Setting up virtual environment
 
### Creating a virtual environment
`python3 -m venv test`

1. Activating virtual environment
`(env) source test/bin/activate`

2. Install the dependencies:
`(test) python3 -m pip install -r requirements.txt`

3. Start server
`(test) python app.py`

4. Install dependencies 
`(test) pip install pika`

5. Might need to install json
`(test) pip install json`

6. run script
`(test) pyrhon3 test.py`

#### Leaving the virtual environment
`deactivate`
