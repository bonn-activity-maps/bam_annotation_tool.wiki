# Requirements
- Docker and docker composer
- Mongo client for initializing DB: **sudo apt install mongodb-clients**

# Docker deployment commands (WIP)
- To build:
**sudo docker-compose build \<service\>**
- To run:
**sudo docker-compose up \<service\>**


# Initialize DB
mongo 172.18.0.2:27017/users initialize.js