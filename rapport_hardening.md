# Rapport de TP — Séance 2 : Diagnostic Performance & Durcissement Linux (Hardening)

**Binôme :** [Ramazazni Israel]  
**Cours :** MGGT1103 : Administration Système, Cloud-Native & DevOps  
**Enseignant :** Dr. NIBITANGA Romeo — Université Espoir d'Afrique  
**Date :** 10 Juillet 2026

---

##  ÉTAPE 1 : Diagnostic Système en Direct (Performance Monitoring)

### 1.1 CPU & RAM avec `htop`
Nous avons déployé et configuré les outils de diagnostic, puis analysé les ressources en temps réel. Le tri par consommation de CPU (`PERCENT_CPU`) nous a permis d'isoler l'impact des processus sur le serveur.

### 1.2 Analyse Réseau Avancée
Le diagnostic réseau a été effectué en adaptant les commandes à l'interface réseau active de notre VM (carte privée `enp0s8`). La bande passante a été supervisée dynamiquement à l'aide de l'outil `iftop`.

---

##  ÉTAPE 2 : Sécurité Avancée, ACLs, PAM et Durcissement (Hardening)

### 2.1 Les ACLs (Access Control Lists)
Pour respecter le cloisonnement des données, nous avons créé un fichier confidentiel lisible uniquement par le super-utilisateur, puis appliqué une règle ACL spécifique pour l'utilisateur `vagrant`.

**Validation de la liste d'accès (Commande `getfacl /tmp/secret.txt`) :**
* Le fichier applique désormais un droit exclusif : `user:vagrant:r--`.

### 2.2 Durcissement via PAM (Mots de passe & Anti-Brute Force)
* **Complexité :** Intégration du module `libpam-pwquality` pour interdire les mots de passe de moins de 12 caractères ou manquant de diversité (majuscules, chiffres, caractères spéciaux).
* **Verrouillage :** Configuration du module `pam_faillock.so` pour bloquer automatiquement un compte pendant 10 minutes (600 secondes) après 5 échecs consécutifs.

---

## ÉTAPE 3 : Script Bash de Sauvegarde de Production

Nous avons écrit et validé le script `backup_system.sh` en appliquant le mode strict de Bash (`set -euo pipefail`) et une gestion défensive des erreurs via un mécanisme de nettoyage automatique (`trap`).

Le script s'exécute avec succès, crée l'archive compressée de `/etc`, sauvegarde la table de routage réseau, et enregistre son activité directement dans les logs centralisés du système (`journalctl` sous le tag `BACKUP_ENGINE`).

---

##  ÉTAPE 4 : Audit de Sécurité avec Lynis

### 4.1 Index de Durcissement Initial
Lors de notre premier scan complet de la machine virtuelle avec Lynis, nous avons obtenu le score de sécurité suivant :

> 📸 **CAPTURE D'ÉCRAN : Hardening Index Initial** > *[tp2-2]*

### 4.2 Résolution de 3 suggestions de sécurité faites par Lynis
Pour améliorer la sécurité du serveur, nous avons appliqué les corrections réelles suivantes :

1. **Sécurisation des accès distants (SSH) :**
   * *Action :* Interdiction des connexions en root, limitation des tentatives et désactivation de l'authentification par simple mot de passe.
   * *Commandes :* Ajout de `PermitRootLogin no`, `PasswordAuthentication no`, `X11Forwarding no` et `MaxAuthTries 3` dans `/etc/ssh/sshd_config`, puis `sudo systemctl restart ssh`.
2. **Durcissement de la politique de complexité des mots de passe :**
   * *Action :* Forcer des mots de passe robustes via PAM.
   * *Commandes :* Configuration de `pam_pwquality.so` dans `/etc/pam.d/common-password`.
3. **Protection Anti-Brute Force :**
   * *Action :* Verrouillage des comptes après plusieurs échecs d'authentification.
   * *Commandes :* Intégration de `pam_faillock.so` dans `/etc/pam.d/common-auth` et `/etc/pam.d/common-account`.

---

##  Réponses aux Questions Théoriques

### 1. Différence entre un signal système SIGTERM (15) et un SIGKILL (9)
* **SIGTERM (Signal 15) :** C'est le signal d'arrêt standard et "poli". Il demande gentiment à l'application de s'éteindre. Celle-ci peut intercepter le signal pour terminer ses tâches, vider ses caches, fermer proprement ses fichiers ouverts et nettoyer ses fichiers temporaires avant de quitter.
* **SIGKILL (Signal 9) :** C'est l'arrêt immédiat et brutal. Ce signal n'est pas envoyé à l'application mais directement géré par le noyau Linux (Kernel), qui détruit instantanément le processus. L'application n'a aucun moyen de se défendre ou de nettoyer ses fichiers, ce qui engendre un risque de perte de données ou de corruption de fichiers. On l'utilise uniquement si le programme est totalement figé.

### 2. But et fonctionnement de la limitation dans `limits.conf`
* **But :** Immuniser le système contre les attaques de type *Fork Bomb* (un script qui s'auto-réplique en boucle à l'infini pour saturer la table des processus du noyau, ce qui gèle instantanément le serveur).
* **Fonctionnement :** En ajoutant la configuration `vagrant hard nproc 100`, le noyau Linux applique un quota strict. Si l'utilisateur `vagrant` (ou un script malveillant s'exécutant sous son identité) tente d'ouvrir plus de 100 processus simultanés, le noyau bloque toutes les demandes de création suivantes. Le serveur reste ainsi stable et disponible pour les autres services.