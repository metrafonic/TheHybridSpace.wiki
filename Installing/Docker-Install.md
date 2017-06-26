This is the guide to running in a docker container, if you dont want to run via docker, see [Baisc Install](Basic-Install)

## Build web image:
```
git clone https://github.com/metrafonic/TheHybridSpace
cd TheHybridSpace
docker build -t  metrafonic/hybridspace_web .
```
## Build database image:
```
cd TheHybridSpace_DB
docker build -t  metrafonic/hybridspace_db .

```
## Run with docker-compose
```
docker-compose up -d
```