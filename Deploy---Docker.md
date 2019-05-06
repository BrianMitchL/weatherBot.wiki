## Deploying with Docker

weatherBot can easily be deployed using Docker.

### weatherBot from Docker Hub

To download the image, run:
```shell
docker pull brianmitchl/weatherbot
```
Start the bot with the following, replacing the API keys and secrets with the correct strings. You will also need to add your conf file to the container (I use the `-v` flag).
```shell
docker run --name weatherBot -d \
-v /home/brianmitchell/weatherBot/dist/custom.conf:/src/custom.conf \
-e WEATHERBOT_CONSUMER_KEY=xxx \
-e WEATHERBOT_CONSUMER_SECRET=xxx \
-e WEATHERBOT_ACCESS_TOKEN=xxx \
-e WEATHERBOT_ACCESS_TOKEN_SECRET=xxx \
-e WEATHERBOT_DARKSKY_KEY=xxx \
brianmitchl/weatherbot python weatherBot.py custom.conf
```

### Building Your Own weatherBot

Alternatively, if you wish to build the Docker image yourself, run:
```shell
docker build -t weatherbot .
```
Start the bot using the same run command as above, while replacing the image name with what you call yours.