Welcome to the docker-training wiki!

# Docker sheat code

ceci pour inspecter tous les containers, trouver leur nom & adresse IP respectifs:
```
docker ps -q | xargs -n 1 docker inspect --format '{{ .Name }} {{range .NetworkSettings.Networks}} {{.IPAddress}}{{end}}' | sed 's#^/##';
```
cela pour inspecter tous les containers, trouver leur labels:

```
docker ps -q | xargs -n 1 docker inspect -f '{{ printf "%s\n" .Name }} {{ range $k, $v := .Config.Labels -}}{{ printf "\t%s = %s\n" $k $v }}{{end }}'
```
Et idem pour avoir la liste des variables d'environnement des containers:
```
docker ps -q | xargs -n 1 docker inspect -f '{{ printf "%s\n" .Name }} {{ range $k, $v := .Config.Env -}}{{ printf "\t%d = %s\n" $k $v }}{{end }}'
```