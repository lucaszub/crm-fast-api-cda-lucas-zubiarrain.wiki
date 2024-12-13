# Se connecter en SSH à un VPS et gérer les clés d'hôte

### 1. Se connecter au serveur via SSH
Pour te connecter à ton serveur VPS via SSH, ouvre un terminal ou une fenêtre de commande et utilise la commande suivante :

```bash
ssh root@mets_ton_ip
```
- **root** : le nom d'utilisateur (remplace-le si nécessaire).
- **mets_ton_ip** : l'adresse IP de ton serveur.

**Si la connexion fonctionne, tu es connecté à ton serveur. Sinon, passe à l'étape suivante.**
***
### 2. **Erreur : "WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED"**
Si tu vois ce message d'avertissement :
```bash 
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
```
Cela signifie que la clé d'hôte du serveur a changé et que ta machine locale la considère comme suspecte. Cette situation peut survenir après une réinstallation du serveur, un changement de clé par le fournisseur d'hébergement, ou dans des cas plus rares, lors d'une tentative d'attaque (comme une attaque _man-in-the-middle)_.
***
### 3. Vérifier la légitimité du changement de clé
Avant de supprimer la clé, il est important de vérifier que le changement de clé est légitime. Si tu sais que la clé a été modifiée (par exemple, après une réinstallation de ton serveur), tu peux continuer. Sinon, contacte ton fournisseur d'hébergement pour vérifier que le changement de clé est bien valide.
***
### 4. Supprimer l'ancienne clé d'hôte
Si tu confirmes que le changement de clé est légitime, tu peux supprimer l'ancienne clé d'hôte qui est stockée sur ta machine locale.

**Commande à exécuter dans ton terminal :**
```bash
ssh-keygen -R met_ton_ip
```
Cette commande supprimera la clé d'hôte associée à l'adresse **IP met_ton_ip** du fichier **known_hosts**.

***
### 5. Se reconnecter au serveur
Maintenant que l'ancienne clé est supprimée, essaie de te reconnecter au serveur avec la même commande :
```bash
ssh root@met_ton_ip
```
Et tape ensuite ton mot de passe



