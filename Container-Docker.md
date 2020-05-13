# Container

démarre un container
`docker run`

mode détaché
`docker run -d`

liste tous (all) les conteneurs
`docker ps -a`

voir les stdout et stderr
`docker logs [-f] <container_id>`

process en cours d'exécution
`docker top <container_id>`

statistiques
`docker stats <container_id>`

différences avec l'image
`docker diff <container_id>`

mapping des ports
`docker port <container_id>`

inspecter le container
`docker inspect <container_id>`