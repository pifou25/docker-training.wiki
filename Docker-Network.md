MISE EN COMMUN DE PORT TCP INTERCONTENEUR.
• Nous allons d’abord créer un réseau : 

`→docker network create --driver bridge mon - bridge` 

• Puis pour verifier que notre reseau existe : 

`→docker network ls` 

• Pour obtenir des informations spécifiques sur notre reseau : 

`→docker network inspect mon - bridge` 

• Enfin nous créons deux conteneurs et les rattachons à notre reseau : 
```
→docker run -dit --name alpine1 --network mon - bridge alpine 
→docker run -dit --name alpine2 --network mon - bridge alpine 
```
• Nous pouvons alors verifier les addresses IP de chaque conteneur au sein de notre reseau avec de nouveau : 

`→docker network inspect mon - bridge` 

• Il est alors possible de pinger depuis notre premier conteneur le second : 

`→docker exec alpine1 ping -c 1 172.21.0.3` 

• Il est également possible d’attacher un conteneur existant à un réseau avec : 

`→docker network connect <network> <container>` 