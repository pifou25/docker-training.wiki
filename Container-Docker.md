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

attacher à un container 
`docker attach <container_id>`

copier des fichiers entre hôte / container
`docker cp <hostpath> <container:path>`

`docker cp <source> <destination>`

exporter le container en archive tar
`docker export <container> <args>`

lancer une commande shell dans un container
`docker exec <container> <args>`

ouvrir un terminal:
`docker exec <container> -ti /bin/bash`

attendre
`docker wait <container>`

commiter un contener dans une image
`docker commit <container> <image>`
