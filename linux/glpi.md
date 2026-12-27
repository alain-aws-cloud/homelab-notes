# GLPI sur Debian 12

## Objectif
Installer GLPI (Gestionnaire Libre de Parc Informatique) pour gérer des tickets d'incident et l'inventaire d'un parc.

## Environnement
- VM Debian 12 sous VMware Workstation
- Apache2, PHP 8.2, MariaDB, GLPI 10.0.10

## Ce que j'ai fait
1. Installation d'Apache, de PHP et de ses extensions, puis de MariaDB.
2. Création du site `glpi.localhost` et activation dans Apache.
3. Installation de GLPI et première connexion.
4. Création des comptes techniciens et demandeurs.
5. Création de 10 tickets, attribués à 10 techniciens.
6. Activation de l'inventaire.

![Activation du site dans Apache](images/glpi-apache.png)

![Tableau de bord après l'installation](images/glpi-accueil.png)

Les 10 tickets, avec leur priorité et leur technicien (demandeurs masqués) :

![Liste des tickets](images/glpi-tickets.png)

## Commandes

| Commande | Rôle |
|----------|------|
| `apache2ctl configtest` | Vérifier la configuration Apache |
| `a2ensite glpi.conf` | Activer le site |
| `a2enmod rewrite cgi` | Activer les modules nécessaires |
| `a2dissite 000-default.conf` | Désactiver le site par défaut |
| `tar -xzf glpi-10.0.10.tgz` | Extraire l'archive |
| `chown -R root:www-data /var/www/glpi` | Donner l'accès au groupe d'Apache |

## Problèmes rencontrés
- `a2enmode` : commande introuvable. La bonne commande est `a2enmod`.

## Ce que j'ai retenu
- Après l'installation, GLPI demande de changer les mots de passe par défaut et de supprimer `install/install.php`.
- Un ticket suit toujours les mêmes étapes : enregistrement, priorité, attribution, résolution, clôture.
- Écrire la solution dans le ticket permet de la retrouver la fois suivante.
