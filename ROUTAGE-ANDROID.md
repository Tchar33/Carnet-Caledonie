# Itinéraires hors ligne : plan pour l'application Android

## Principe
Le site (Carnet Calédonie) reste l'interface. L'application Android l'affiche dans une WebView
et fournit un moteur de calcul d'itinéraire (Valhalla) qui travaille sans réseau.

## Ce qui est déjà prêt dans le site
`fetchRoute(from, to, mode)` appelle d'abord `window.NativeRouter.route(latDep, lngDep, latArr, lngArr, mode)`
s'il existe, puis retombe sur les serveurs en ligne (OSRM) sinon.

- `mode` : "car", "bike" ou "foot".
- Retour attendu : une chaîne JSON (ou une Promise) au format OSRM :
  `{"code":"Ok","routes":[{"distance":m,"duration":s,"geometry":{"type":"LineString","coordinates":[[lng,lat],...]},
  "legs":[{"steps":[{"distance":m,"duration":s,"name":"...","geometry":{...},
  "maneuver":{"type":"turn","modifier":"left","location":[lng,lat]}}]}]}]}`
- Le côté Android convertit la réponse de Valhalla (maneuvers, shape polyline6) vers ce format.

## À faire côté Android (non fait, non testé)
1. Projet Android Studio avec une WebView qui charge le site en local (assets) ou en ligne.
2. Intégrer Valhalla (bibliothèque native ou service local) et le déclarer via `addJavascriptInterface(..., "NativeRouter")`.
3. Données : créer les tuiles Valhalla de la Nouvelle-Calédonie à partir de l'extrait OpenStreetMap (`.osm.pbf`),
   puis les copier dans le stockage de l'application (téléchargement unique depuis GitHub Releases).
4. Appeler Valhalla avec les profils auto, vélo et piéton, et convertir la sortie au format ci-dessus.

## Limites
- Rien de ce qui précède n'a été compilé ni testé sur un téléphone.
- Taille des données : GitHub accepte au plus 25 Mo par envoi dans le navigateur, 100 Mo par fichier dans un dépôt,
  et jusqu'à 2 Go par fichier dans « Releases ».
