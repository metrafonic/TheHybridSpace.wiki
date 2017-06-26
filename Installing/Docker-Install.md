This is the guide to running in a docker container, if you dont want to run via docker, see [Baisc Install](Basic-Install)

## Build docker images:
```
git clone https://github.com/metrafonic/TheHybridSpace
cd TheHybridSpace
```
Create web service docker image
```
docker build -t  metrafonic/hybridspace_web Docker/hybridspace_web
```
Create database image:
```
docker build -t  metrafonic/hybridspace_db Docker/hybridspace_db

```
## Run with docker-compose
```
docker-compose up -d
```