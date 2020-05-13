# MISE EN COMMUN DE STOCKAGE INTERCONTENEUR
• Pour créer un volume, on utilise la commande : docker volume create (ici on créer un volume qui s’appelle dataVolume)
 `→$ docker volume create −−name dataVolume `

• Puis on attache le volume créé à notre conteneur lors de son lancement : (on monte notre volume dans le dossier /data de notre conteneur) 
`→$ docker run −t −i −v dataVolume :/ data ubuntu /bin/bash`

• Pour monter un volume sur plusieurs conteneurs : 
```
$ docker volume create −−name dataVolume 
$ docker run −t −i −v dataVolume :/ data : rw −−name myUbuntu ubuntu /bin/bash 
$ docker run −t −i −−volumes−from myUbuntu ubuntu /bin/bash
```

• Pour monter un partage depuis le système hôte : 
`$ docker run −t −i −v ${PWD}:/ data : ro ubuntu /bin/bash`
