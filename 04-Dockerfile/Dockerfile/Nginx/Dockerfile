FROM nginx:latest
# This is base image for Docker 

COPY index.html /usr/share/nginx/html/
# File copy from server or weare image is build 

ADD https://freewebsitetemplates.com/download/rehabilitation-yoga/  /mnt/
# Files download from urls to docker images 

WORKDIR /data
It sets working dir the for commands to execute $ if dir not present so to create dir 

ARG version = 0.0.1
# build time argument app version

ENV env=prod{version}
# To set env variables dev, test, prod, stage

EXPOSE 80
# TO port binding port number 

USER user1

CMD ["nginx","-g","daemon off;"]
# Defalt command to run cont
