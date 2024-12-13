# Connexion SSH sans mot de passe via clé SSH

## Objectif
Permettre la connexion à votre VPS sans avoir à entrer un mot de passe à chaque fois en utilisant une clé SSH.
Cette étape est indispensable pour le bon déroulement d'un workflow github action

## Étapes
### 1.  Générer une clé SSH sur la machine locale
Exécutez la commande suivante pour générer une nouvelle clé SSH : 

```bash
ssh-keygen -t rsa -b 4096 -C "ton_email@example.com"
```

### 2. Pour windows Copier manuellement sur le serveur
**1. Copier la clé publique**:
- Ouvre ton fichier de clé publique (~/.ssh/id_rsa.pub) avec un éditeur de texte (par exemple, Notepad++).
- Copie le contenu de ce fichier (la clé publique).

**2. Se connecter au serveur en SSH :**
- Utilise la commande suivante pour te connecter au serveur 
```bash
ssh root@(ton_ip) # commande ssh
```
3. **Créer le dossier** .ssh **sur le serveur** (si ce n'est pas déjà fait) et ajouter la clé publique : Une fois connecté, tu peux créer le dossier .ssh et ajouter la clé publique avec les commandes suivantes sur le serveur :

```bash
mkdir -p ~/.ssh
echo "copie-ta-clé-publique" >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys

```
### 1. mkdir -p ~/.ssh
- **Objectif**  : Créer le répertoire .ssh dans le répertoire personnel de l'utilisateur (si ce n'est pas déjà fait).

- **Détail**:
     - **mkdir** : Crée un répertoire.
     - **-p** : L'option **-p**permet de créer des répertoires parents si nécessaire. Par exemple, si le répertoire **~/.ssh** n'existe pas, cette commande le crée.
     - **~/.ssh** : C'est le chemin vers le répertoire **.ssh** du répertoire personnel de l'utilisateur. Le caractère **~**représente le répertoire personnel (souvent /home/username sur Linux, ou /root sur un compte root).

### 2. echo "copie-ta-clé-publique" >> ~/.ssh/authorized_keys
- **Objectif**  : Créer le répertoire .ssh dans le répertoire personnel de l'utilisateur (si ce n'est pas déjà fait).

- **Détail**:
     - **echo** :  Cette commande permet d'afficher un texte ou une chaîne.

     - **copie-ta-clé-publique** : C'est la clé publique que tu souhaites ajouter. Dans ce cas, remplace cette partie par ta véritable clé publique (c'est une longue chaîne de caractères générée avec **ssh-keygen**).

     - **~/.ssh** : C'est le chemin vers le répertoire **.ssh** du répertoire personnel de l'utilisateur. Le caractère **~**représente le répertoire personnel (souvent /home/username sur Linux, ou /root sur un compte root).

### 3. chmod 700 ~/.ssh
- **Objectif**  : Changer les permissions du répertoire .ssh pour le rendre privé et sécurisé.

- **Détail**:
     - **chmod ** :  La commande qui permet de modifier les permissions d'un fichier ou répertoire.

     - **700** : Ce mode de permission donne les droits suivants
          - 7 : Le propriétaire du fichier (toi) a tous les droits (lecture, écriture, et exécution).
          - 0 : Aucun autre utilisateur n'a le droit d'accéder à ce répertoire.

     - **~/.ssh** : Le répertoire pour lequel tu veux modifier les permissions.

Cette commande permet de s'assurer que le répertoire .ssh est uniquement accessible par le propriétaire (toi). Cela empêche d'autres utilisateurs de lire ou de modifier les fichiers dans ce répertoire.

### 4. chmod 600 ~/.ssh/authorized_keys
- **Objectif**  :  Changer les permissions du fichier authorized_keys pour qu'il soit privé et ne puisse être modifié que par le propriétaire.

- **Détail**:
     - **chmod** : Comme dans la commande précédente, cela modifie les permissions.

     - **600** : Ce mode de permission donne les droits suivants : 
          - 6 : Le propriétaire du fichier peut lire et écrire (mais pas exécuter).
          - 0 : Aucun autre utilisateur n'a accès à ce fichier

     - **~/.ssh/authorized_keys** :  Le fichier où les clés publiques autorisées sont stockées.




