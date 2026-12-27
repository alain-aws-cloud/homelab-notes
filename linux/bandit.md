# OverTheWire - Bandit

Jeu en ligne pour pratiquer la ligne de commande Linux, en SSH (Secure Shell).

## Niveaux passés : 0 à 11

| Niveau | Notion | Commande clé |
|--------|--------|--------------|
| 0 → 4 | Connexion SSH, fichiers cachés, noms de fichiers particuliers | `ssh -p 2220`, `ls -la`, `cat ./-` |
| 4 → 5 | Identifier le type d'un fichier | `file ./*` |
| 5 → 6 | Chercher selon la taille et les droits | `find . -type f -size 1033c ! -executable` |
| 6 → 7 | Chercher sur tout le serveur, masquer les erreurs | `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null` |
| 7 → 8 | Filtrer un fichier | `grep millionth data.txt` |
| 8 → 9 | Trouver une ligne unique | `sort data.txt \| uniq -u` |
| 9 → 10 | Extraire le texte d'un binaire | `strings data.txt \| grep "=="` |
| 10 → 11 | Décoder du Base64 | `base64 -d data.txt` |
