Welcome to the docker-training wiki!

# Docker sheat code

## Container

### Volumes
### Réseaux

## Image

## Docker Hub

## Compose

...

ceci pour inspecter tous les containers, trouver leur nom & adresse IP respectifs:
```
docker ps -q | xargs -n 1 docker inspect --format '{{ .Name }} {{range .NetworkSettings.Networks}} {{.IPAddress}}{{end}}' | sed 's#^/##';
```
cela pour inspecter tous les containers, trouver leur labels:

```
docker ps -q | xargs -n 1 docker inspect -f '{{ printf "%s\n" .Name }} {{ range $k, $v := .Config.Labels -}}{{ printf "\t%s = %s\n" $k $v }}{{end }}' zordania
```
