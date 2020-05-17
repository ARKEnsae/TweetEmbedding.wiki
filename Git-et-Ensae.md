# Manuel pour configurer git sur les postes Ensae

## Faire un clone sur son ordinateur 

1. Ouvrir `Git-bash` situé sous `W:\Bureau\Scientific_Apps\Git\`  
2. Configurer son nom d'utilisateur : 
```
$ git config --global user.name "AQLT"
```
(Ne pas copier le "$")  
On peut vérifier que ça a bien marché : 
```
$ git config --global user.name
> AQLT
```
3. Configurer maintenant son adresse email : 
```
$ git config --global user.email "your_email@example.com"
```
4. Pour éviter d'avoir à tout le temps taper son mot de passe on va aussi générer une clef SSH que l'on va ajouter à son compte GitHub :
```
$ ssh-keygen -t rsa -C "your_email@example.com"
```
La console demande alors le fichier où l'on souhaite enregistrer la clef, mettre par exemple la clef dans un dossier "ssh" sur le bureau. Attention, quand on déplace le fichier de la clef SSH, ça ne fonctionne plus. Il vaut mieux la ranger dans un dossier plutôt que sur le bureau... Mais pas dans le dossier que l'on push sur github, pour des raisons de sécurité.
```
W:/Bureau/ssh/id_rsa
```
Vous pouvez laisser vide le *passphrase*.  
Ouvrir le fichier  `W:/Bureau/ssh/id_rsa.pbup`, copier le contenu, aller sur son compte GitHub, sur les [paramètres](https://github.com/settings/profile), ensuite [clef SSH](https://github.com/settings/ssh), ajouter une clef SSH et coller le contenu.  
Cette étape n'est à faire qu'une fois.

Pour vérifier que la configuration marche bien vous pouvez taper le code suivant : 
```
$ eval $(ssh-agent -s)
> Agent pid 7460
$ ssh-add W:/Bureau/ssh/id_rsa
> Identity added: W:/Bureau/ssh/id_rsa (W:/Bureau/ssh/id_rsa)
$ ssh -T git@github.com
> Hi AQLT! You've successfully authenticated, but GitHub does not provide shell access.
```

Pour copier le projet, créé un dossier vide "StatApp", par exemple sur le bureau : 
```
$ git clone git@github.com:AQLT/StatApp.git W:/Bureau/StatApp
```

### Résumé si clef SSH déjà créée

```
git config --global user.name "AQLT"
git config --global user.email "your_email@example.com"
eval $(ssh-agent -s)
ssh-add W:/Bureau/ssh/id_rsa
ssh -T git@github.com
cd "W:/Bureau/StatApp"
git clone git@github.com:AQLT/StatApp.git 
```
## Faire un pull

Mieux vaut faire cette étape avant de faire un push

```
git pull
```

## Faire un push

```
cd "W:/Bureau/StatApp/StatApp"
git add .
git commit -m "[message descriptif]"
git push
```

## Changement de repo

git remote set-url origin https://github.com/ARKEnsae/TweetEmbedding.git

