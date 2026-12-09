# Canal de mise à jour Vélo'v+

Dépôt public de distribution, lu par la fonction « Mise à jour » de
l'application via `raw.githubusercontent.com` (sans aucun jeton) :

- `latest.json` — manifeste `{ versionCode, versionName, notes, apk }` ;
- `velovplus-<version>.apk` — l'APK courant.

Réécrit à chaque publication par `scripts/publish-apk.sh` (dépôt applicatif
`velo`, branche `v2-app`). Aucune valeur secrète : la clé d'API Vélo'v
embarquée dans l'APK est publique.
