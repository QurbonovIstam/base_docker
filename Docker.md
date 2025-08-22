docker exec -it 64d5b3b7c767  bash

docker cp wine.data 64d5b3b7c767:/home/jovyan/wine.data

docker run -p 8888:8888 -v ~/notebooks:/home/jovyan/work jupyter/datascience-notebook start-notebook.sh

docker run -v ./:/home/jovyan/ -p 8888:8888 jupyter

docker build -t jupyter .

docker-compose up
