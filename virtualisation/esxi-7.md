# ESXi 7 dans VMware Workstation

## Objectif
Installer un premier hôte ESXi (ESX-A) en virtualisation imbriquée, puis y faire tourner une VM Debian, pour préparer les TP de virtualisation du TSSR.

## Environnement
- Machine : Windows 11 Pro, i7-8650U, 32 Go de RAM
- Hyperviseur : ESXi 7.0 U3n dans VMware Workstation, en mode évaluation (60 jours)
- Réseau : VMnet12 (NAT, 192.168.64.0/24)
- VM ESX-A : 2 cœurs, 4 Go de RAM, disque de 80 Go, puis un second disque de 50 Go

## Ce que j'ai fait
1. Désactivation de l'hyperviseur Windows, pour transmettre VT-x à la VM.
2. Création de la VM ESX-A avec l'option « Virtualize Intel VT-x/EPT ».
3. Installation d'ESXi, puis IP fixe 192.168.64.11 sur le réseau de management.
4. Ajout d'un disque de 50 Go et création de la banque de données `datastore-A` (VMFS 6).
5. Création de la VM Debian-01 (1 vCPU, 1 Go de RAM, 16 Go en provisionnement dynamique) et installation de Debian 13 sans bureau.
6. Test de connexion SSH à Debian-01 depuis PowerShell.

L'erreur du début, tant que l'hyperviseur Windows était actif :

![Échec du démarrage de la machine virtuelle](images/echec-demarrage.png)

La banque de données créée sur le second disque :

![Banque de données datastore-A](images/datastore.png)

Le résumé de la VM Debian-01 avant sa création :

![Résumé de la VM Debian-01](images/vm-debian-resume.png)

La connexion SSH depuis Windows :

![Connexion SSH à Debian-01](images/ssh-debian.png)

## Commandes

| Commande | Rôle |
|----------|------|
| `Get-FileHash .\fichier.iso` | Calculer l'empreinte SHA256 de l'ISO |
| `msinfo32` | Vérifier si un hyperviseur Windows est actif |
| `bcdedit /set hypervisorlaunchtype off` | Désactiver l'hyperviseur Windows (redémarrage nécessaire) |
| `bcdedit /set hypervisorlaunchtype auto` | Le réactiver plus tard |
| `apt install -y open-vm-tools` | Installer les outils VMware dans Debian |
| `systemctl status ssh` | Vérifier que le service SSH est actif |
| `ssh alain@192.168.64.136` | Se connecter à Debian-01 |

## Problèmes rencontrés

| Problème | Cause | Solution |
|----------|-------|----------|
| « Échec du démarrage de la machine virtuelle » | Hyperviseur Windows actif | Le désactiver, puis redémarrer |
| IP `0.0.0.0`, « DHCP lookup failed » | VMnet8 sans DHCP sur ce PC | Carte sur VMnet12 et IP fixe |
| Aucune banque de données | La partition système d'ESXi 7 occupe presque tout le disque de 80 Go | Ajouter un disque de 50 Go |
| ISO envoyée dans `.sdd.sf` | Dossier système sélectionné par erreur | Sélectionner la racine de la banque de données avant l'envoi |

## Ce que j'ai retenu
- La virtualisation imbriquée ne fonctionne pas tant que l'hyperviseur Windows est actif.
- ESXi 7 n'est plus supporté depuis octobre 2025 : acceptable pour un labo isolé, pas en production.
- `.sdd.sf` est un dossier système VMFS, il ne faut pas y toucher.
- La connexion SSH de root est refusée par défaut sur Debian : passer par un utilisateur, puis `su -`.
