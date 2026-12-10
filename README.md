# Palmarès et ranking list des judokas polynésiens

Site public en lecture seule : palmarès de chaque judoka, résultats par compétition et ranking list de la Fédération Polynésienne de Judo.

## Mettre à jour les résultats

### Avec la page Administration (le plus simple)

Ouvrez `admin.html` (lien « Administration » en bas du site), collez votre code d'accès (jeton GitHub), puis importez un fichier Excel ou CSV : vous vérifiez les lignes et cliquez sur « Publier sur le site ». Sans code, personne ne peut rien modifier.

### Avec les maquettes privées

Les données du site sont deux fichiers du dossier `donnees/` :

| Fichier | D'où il vient |
|---|---|
| `donnees/palmares.json` | Bouton « Exporter pour le site » de l'onglet Importer, dans la maquette privée « Palmarès judokas polynésiens » |
| `donnees/ranking.json` | Bouton « Exporter pour le site » de l'onglet Compétitions, dans la maquette privée « Ranking List PYF Judo » |

Pour publier :

1. Dans la maquette privée, cliquez sur « Exporter pour le site » : un fichier `palmares.json` ou `ranking.json` est téléchargé.
2. Sur GitHub, ouvrez le dossier `donnees`, puis « Add file » > « Upload files ».
3. Glissez le fichier téléchargé, puis cliquez sur « Commit changes ».

Le site est à jour une à deux minutes plus tard. Le nouveau fichier remplace l'ancien (GitHub garde l'historique, on peut revenir en arrière).

## Photos des athlètes

Déposez une photo JPG dans le dossier `photos/`, nommée avec le nom et le prénom en minuscules, sans accents, séparés par des tirets, comme sur la fiche : par exemple `popoff-ambre.jpg` pour POPOFF Ambre. Sans photo, la fiche affiche les initiales.

L'accord de publication des photos est signé par chaque licencié (ou ses parents s'il est mineur) lors de la prise de licence. Le plus simple pour ajouter une photo : Admin, rubrique « Judokas ».

## Ce qui n'est pas sur le site public

Les attestations de palmarès (avec la signature) et la saisie des résultats restent dans les maquettes privées. Le fichier de la ranking list ne contient que l'année de naissance, jamais la date complète.
