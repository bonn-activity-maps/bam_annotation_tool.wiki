# Docker deployment commands (WIP)
- Create persistent volume for storing videos:
**sudo docker volume create \<volume name\>**
- To build:
**sudo docker-compose build \<service\>**
- To run:
**sudo docker-compose up \<service\>**

# Requirements
- Docker and docker composer
- Mongo client for initializing DB: **sudo apt install mongodb-clients**

# Initialize DB
mongo 172.18.0.2:27017/users initialize.js