# Docker deployment commands (WIP)
- Create persistent volume for storing videos:
**sudo docker volume create \<volume name\>**
- To build:
**sudo docker build -t \<name\> .**
- To run:
**sudo docker run -p 8888:5000 --name \<other name\> --mount src=\<volume name\>,dst=/usr/storage \<name\>**