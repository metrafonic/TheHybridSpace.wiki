This is the guide to running in a docker container, if you dont want to run via docker, see [Baisc Install](Basic-Install)

## Features:
With docker, everything is contained in the folder. All database files are placed in the `database` folder, allowing easy moving from server to server.

Settings can be customized by editing the `docker-compose.yml` file. This like the webui pass can be changed here.

## Build docker images:
Clone repo:
```
git clone https://github.com/metrafonic/TheHybridSpace
cd TheHybridSpace
```
Exempt folder from SELinux:
```
chcon -Rt svirt_sandbox_file_t .
```

Create web service docker image
```
docker build -t  thehybridspace_web .
```
Create database image:
```
docker build -t  thehybridspace_db Docker/hybridspace_db

```
## Run with docker-compose
```
docker-compose up -d
```