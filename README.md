# Comparateur de prix carburants

> **Projet personnel.** Une seule page, sans serveur : les prix viennent directement des données publiques officielles, sans clé d'API, et rien n'est stocké.

![Comparateur carburants : 212 stations autour de Lyon, classées par prix](docs/screenshot.png)

**Démo** : https://carburants.vercel.app · **Stack** : HTML / CSS / JavaScript sans build · Leaflet · OpenStreetMap · open data du ministère de l'Économie.

Page unique (HTML/CSS/JS, aucune dépendance de build) qui liste les stations-service
dans un rayon donné autour d'un point, classées par prix au litre.

Prod : https://carburants.vercel.app — projet Vercel `carburants`.
Déploiement : `npx vercel deploy --prod --yes` depuis ce dossier.
Dev local : `npx http-server . -p 8150 -c-1`.

## Données

Tout est appelé côté navigateur, sans clé d'API, sans backend.

- **Prix** : `data.economie.gouv.fr`, jeu `prix-des-carburants-en-france-flux-instantane-v2`
  (API Opendatasoft Explore v2.1). Filtre géographique côté serveur via
  `where=distance(geom, geom'POINT(lon lat)', <n>km)`, pagination par pages de 100
  (plafond 1200 enregistrements). CORS ouvert, quota 50 000 appels/jour/IP.
- **Géocodage** : `api-adresse.data.gouv.fr` (Base Adresse Nationale), recherche
  autocomplétée et géocodage inverse après `navigator.geolocation`.
- **Fond de carte** : tuiles OpenStreetMap via Leaflet 1.9.4 (cdnjs).

## Choix notables

- **Quantité libre en litres** (champ nombre, 1 à 200, défaut 50). Chaque station
  affiche le prix au litre **et la somme à payer** pour cette quantité ; le bandeau de
  synthèse donne aussi le total au prix moyen du secteur.
- **La référence de comparaison est la station la plus proche**, pas la moyenne : c'est
  elle qu'on remplace en allant ailleurs. Chaque ligne porte le gain correspondant.
- **Le détour est chiffré.** Le bloc « meilleure affaire » déduit du gain le carburant
  brûlé par l'aller-retour supplémentaire (base 7 L/100 km) et dit franchement quand le
  détour coûte plus qu'il ne rapporte. Sans ça, l'écart de prix ment par omission.
- **Règle de dispersion** en haut : un point par station entre le prix mini et le prix
  maxi, avec la moins chère et la plus proche mises en évidence.
- Les prix sont déclarés par les stations : certains datent de plusieurs mois. Le
  filtre « masquer les prix de plus de 15 jours » est actif par défaut, et chaque
  ligne affiche la date du prix. Sans ce filtre, la station « la moins chère » est
  souvent une station qui n'a simplement pas mis son prix à jour.
- Les carburants en rupture (champs `carburants_rupture_*`) sont exclus du classement.
- Le jeu de données **ne contient pas l'enseigne** des stations (ni Total, ni Leclerc…),
  seulement l'adresse. Rien à corriger côté code : l'information n'existe pas dans le flux.
- **Casse des adresses** : le flux mélange capitales intégrales et texte déjà bien écrit.
  `fixCase()` ne remet en forme que les chaînes à plus de 80 % de capitales, et garde en
  majuscules les codes de route (RN, RD, D7, A63…). Ne pas titlecaser aveuglément : ça
  produit « 2 Bis Route De Cornimont » et « Rn 356 ».
- Point de départ, carburant, rayon et quantité sont mémorisés en `localStorage`
  (clés `carb_*`), lecture et écriture sous `try/catch`.
- Mise en page : deux colonnes au-dessus de 950 px (classement + carte collante toujours
  visible), une seule colonne en dessous, où la barre de réglages n'est pas collante
  (trop haute sur téléphone) et la carte passe derrière un bouton.
