# Connexion SSH sans mot de passe via clé SSH

## Objectif
Permettre la connexion à votre VPS sans avoir à entrer un mot de passe à chaque fois en utilisant une clé SSH.

## Étapes
1. ### Générer une clé SSH sur la machine locale
Exécutez la commande suivante pour générer une nouvelle clé SSH :

bash
Copier le code
ssh-keygen -t rsa -b 4096 -C "ton_email@example.com"
2. Copier la clé publique sur le serveur
Utilisez ssh-copy-id pour copier la clé publique sur le VPS :

bash
Copier le code
ssh-copy-id root@92.113.29.79
3. Modifier les permissions sur le VPS
Assurez-vous que les permissions sont correctes :

bash
Copier le code
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
4. (Optionnel) Désactiver l'authentification par mot de passe
Modifiez /etc/ssh/sshd_config pour désactiver l'authentification par mot de passe et redémarrez SSH :

bash
Copier le code
sudo nano /etc/ssh/sshd_config
Assurez-vous que ces lignes sont présentes :

yaml
Copier le code
PasswordAuthentication no
PubkeyAuthentication yes
Ensuite, redémarrez le service SSH :

bash
Copier le code
sudo systemctl restart sshd
5. Tester la connexion SSH
Déconnectez-vous et reconnectez-vous à votre VPS sans mot de passe :

bash
Copier le code
ssh root@92.113.29.79
Cela devrait couvrir les étapes nécessaires pour permettre une connexion SSH sans mot de passe. Tu peux ajouter ce texte directement dans ton Wiki sur GitHub ou GitLab pour référence future.