# Testing RabbitMQ & WebSockets

## Prerequisites
[Docker Setup](https://github.com/Northrop-Grumman-Collaboration-Project/gcs-database-api/wiki/Docker-Setup)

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
