# Installation de MySQL sur un VPS avec Docker
Ce guide décrit comment installer MySQL sur un VPS à l'aide de Docker. Cela permet de déployer rapidement une instance MySQL sans avoir à gérer l'installation manuelle du serveur de base de données.

## Prérequis
Un VPS avec Docker installé (si Docker n'est pas encore installé, suivez ce guide pour l'installer).
Accès root ou sudo à votre VPS.
## Étapes d'installation
### 1. Mettre à jour le VPS
Avant de commencer, assurez-vous que votre VPS est à jour en exécutant les commandes suivantes :

```bash
sudo apt-get update
sudo apt-get upgrade
```
### 2. Installer Docker
Si Docker n'est pas encore installé sur votre VPS, voici la commande pour l'installer :

```bash
sudo apt-get install docker.io
```
Vérifiez ensuite l'installation de Docker avec la commande :

```bash
docker --version
```
### 3. Tirer l'image Docker de MySQL
Téléchargez l'image officielle de MySQL depuis Docker Hub. Dans cet exemple, nous utiliserons MySQL version 8 :

```bash
sudo docker pull mysql:8
```
### 4. Lancer MySQL dans un conteneur Docker
Lancez un conteneur MySQL avec la commande suivante :

```bash
sudo docker run --name mysql-container -e MYSQL_ROOT_PASSWORD=tonmotdepasse -d -p 3306:3306 -v /path/to/mysql/data:/var/lib/mysql mysql:8
```
Explication des options :

- **--name mysql-container**: Définit le nom du conteneur.
- **-e MYSQL_ROOT_PASSWORD=tonmotdepasse**: Définit le mot de passe root pour MySQL (remplacez **tonmotdepasse** par un mot de passe sécurisé).
- **-d**: Lance le conteneur en mode détaché (en arrière-plan).
- **-p 3306:3306** : Mappe le port 3306 de votre VPS au port 3306 du conteneur.
- **-v /path/to/mysql/data:/var/lib/mysql**: Définit un volume persistant pour les données MySQL. Remplacez **/path/to/mysql/data** par le chemin local où vous souhaitez stocker les données.
### 5. Vérifier que MySQL fonctionne
Vérifiez que le conteneur MySQL fonctionne correctement avec la commande :

```bash
sudo docker ps
```
Cela vous donnera une liste des conteneurs en cours d'exécution.

### 6. Se connecter à MySQL
Pour se connecter à MySQL dans le conteneur, utilisez la commande suivante :

```bash
sudo docker exec -it mysql-container mysql -u root -p
```
Il vous sera demandé de saisir le mot de passe root que vous avez défini précédemment.
