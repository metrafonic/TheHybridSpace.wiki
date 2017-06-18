This is the guide to running in a docker container, if you dont want to run via docker, see [Baisc Install](Basic-Install)

## Build image
```
git clone https://github.com/metrafonic/TheHybridSpace
cd TheHybridSpace
docker build -t  metrafonic/hybridspace .
```
## Run with docker-compose
```
docker-compose up -d
```