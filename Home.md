# Requirements
- Docker: **sudo apt-get install docker**
- Docker compose: **sudo apt-get install docker-compose**
- Mongo client for initializing DB: **sudo apt-get install mongodb-clients**

# Automatic mode
- **sudo ./launch.sh** (Check the options with -h)

# Manual mode
## Docker deployment commands (WIP)
- Execute inside src folder: **cd src/**
- List of services:
  - web (build) (up)
  - db (up)
- To build:
**sudo docker-compose build \<service\>**
- To run:
**sudo docker-compose up \<service\>**


## Initialize DB
(inside src/)
- **mongo 172.18.0.2:27017/users db/initializeUsers.js**
- **mongo 172.18.0.2:27017/videos db/initializeVideos.js**

Ignore `WARNING: shell and server versions do not match` error.

## Reset DB
(inside src/)
**mongo 172.18.0.2:27017/users db/reset.js**