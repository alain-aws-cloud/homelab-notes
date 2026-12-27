# Expérience terrain : stage chez PC Halle

## Objectif
Mettre en pratique la formation TSSR chez un infogérant de Tanger, auprès d'entreprises de secteurs variés (transit, transport, industrie, négoce…).

De septembre à novembre 2026 : 140 interventions pour 19 entreprises en 7 semaines, sur site ou à distance, en binôme avec un technicien. Quelques-unes ont été suivies en observation. Les clients ne sont pas nommés.

![Schéma de mon expérience terrain](images/experience-terrain.png)

## Interventions par domaine

| Domaine | Nombre |
|---------|--------|
| Sauvegarde et restauration | 27 |
| Support utilisateur et postes | 24 |
| Réseau et accès à distance | 19 |
| Impression et numérisation | 18 |
| Déploiement et migration de postes | 13 |
| Sécurité | 13 |
| Matériel et alimentation | 13 |
| Serveurs Windows, Active Directory et partages | 10 |
| Inventaire, devis et contrats | 3 |
| **Total** | **140** |

## Ce que j'ai fait

### Réseau et VPN
- Accès VPN (réseau privé virtuel) par FortiGate pour le télétravail et pour un bâtiment distant
- Remplacement de switches, tirage d'un câble réseau
- Installation d'une armoire murale, câblage et brassage : tous les postes passés en 1 Gb/s
- Ajout d'une seconde ligne Internet en redondance (devis validé)

### Sauvegarde
- Vérification régulière des sauvegardes Veeam et des NAS (serveurs de stockage) QNAP
- Sauvegardes hebdomadaires sur disque externe
- Création et test d'images ISO de restauration
- Diagnostic d'un NAS plein qui bloquait les sauvegardes depuis plusieurs semaines

### Support utilisateur
- Office et Outlook : réinstallation, Outlook qui ne se lance plus, affichage
- Migration de messagerie
- Mots de passe expirés ou oubliés, postes lents
- Aide sur les logiciels métier, dont Sage

### Impression et numérisation
- Installation d'imprimantes et de photocopieurs (HP, Canon, Kyocera, Epson, Xerox)
- Pilotes, format de papier, aperçu en feuille blanche
- Scan vers un dossier partagé

### Déploiement et migration
- Remplacement de postes et passage de Windows 10 à Windows 11
- Installation avec OSDCloud et Autopilot (Intune), chiffrement BitLocker
- Préparation de PC neufs

### Sécurité
- Kaspersky : installation, mises à jour, tours des postes
- MFA (authentification à plusieurs facteurs) : accès bloqué à cause de l'heure du téléphone
- PC portable perdu : changement du mot de passe de messagerie
- Accès à un enregistreur de vidéosurveillance rétabli

## Problèmes rencontrés

| Problème | Cause | Solution |
|----------|-------|----------|
| Connexion VPN refusée | Paramètres de chiffrement différents entre le client et le pare-feu | Aligner les deux côtés |
| Réseau lent dans un bureau | Switch limité à 100 Mb/s | Switch 1 Gb/s, puis câblage et brassage |
| Imprimante injoignable | Adresse IP en DHCP, donc variable : le port d'impression pointait vers l'ancienne | Adresse IP fixe hors de la plage DHCP, port d'impression reconfiguré |
| Scan vers le poste impossible, alors que l'impression marche | Imprimante et poste dans des VLAN différents | Scan par mail en attendant la modification du VLAN |

## Ce que j'ai retenu
- Une sauvegarde qui n'est pas vérifiée n'est pas une sauvegarde.
- Imprimer et scanner ne suivent pas le même chemin : l'impression part du poste, le scan part de l'imprimante.
- Écrire une fiche après chaque intervention permet de retrouver la solution la fois suivante.
