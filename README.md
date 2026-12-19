# KABO Assistant — applications Android (APK) et Windows (EXE)

Application autonome de KABO EDUCATION :

- **Base** : 2 069 leçons du CI au CM2 (CEB, franco-arabe, anglais, langues nationales MOHEBS). Elle fonctionne **sans internet**, avec recherche, filtres et fiche détaillée.
- **Assistant** : rédaction de fiches, épreuves CFEE et situations d'intégration avec Claude. Il a besoin d'internet et de **votre clé API Anthropic**. La clé se saisit dans « Réglages » et reste enregistrée sur l'appareil.

## 1. Obtenir les fichiers installables (sans rien installer sur votre PC)

La compilation se fait gratuitement sur GitHub Actions.

1. Créez un compte sur github.com, puis un **nouveau dépôt** (*New repository*), par exemple `kabo-assistant`. Il peut être privé.
2. Dans le dépôt, cliquez sur **Add file → Upload files**. Glissez **tout le contenu** du dossier décompressé, y compris le dossier caché `.github`, puis cliquez sur **Commit changes**.
   - Si le dossier `.github` ne passe pas par glisser-déposer, créez le fichier à la main : *Add file → Create new file*, nommez-le `.github/workflows/build.yml` et collez-y le contenu du fichier fourni.
3. Ouvrez l'onglet **Actions**. La compilation « Construire APK et EXE » démarre. Elle dure environ 10 minutes.
4. Quand les deux coches sont vertes, ouvrez l'exécution et téléchargez en bas de page :
   - **KABO-Assistant-Android** : contient le fichier `.apk` ;
   - **KABO-Assistant-Windows** : contient l'installateur `KABO Assistant Setup 1.0.0.exe` et la version portable `KABO-Assistant-portable-1.0.0.exe`.

Pour une version publique stable, créez un tag `v1.0.0` (*Releases → Draft a new release*). Les fichiers sont alors joints automatiquement à la release.

## 2. Installer

**Android**
1. Copiez le fichier `.apk` sur le téléphone, puis ouvrez-le.
2. Autorisez « Installer des applications inconnues » pour l'application qui ouvre le fichier (Fichiers, Chrome…).
3. L'APK est une version de test (*debug*), non publiée sur le Play Store. Android peut afficher un avertissement Play Protect : choisissez « Installer quand même ».

**Windows**
1. Lancez `KABO Assistant Setup 1.0.0.exe`.
2. Le fichier n'est pas signé numériquement. Windows SmartScreen peut afficher « Windows a protégé votre ordinateur » : cliquez sur « Informations complémentaires », puis « Exécuter quand même ».
3. La version **portable** ne s'installe pas : elle se lance directement, par exemple depuis une clé USB.

## 3. Activer l'assistant IA

1. Créez une clé sur console.anthropic.com (*API Keys*). L'usage de l'API est payant à la consommation, séparément de l'abonnement Claude.
2. Dans l'application : **Réglages → Clé API Anthropic**, collez la clé, puis **Enregistrer**.
3. Modèle conseillé : Claude Sonnet 5.5. Haiku 5.5 est moins cher ; Opus 5.5 est plus puissant.

Sécurité : ne partagez pas un APK ou un PC où votre clé est enregistrée. Utilisez « Effacer la clé » avant de prêter l'appareil.

## 4. Mettre à jour les données

Les leçons sont dans `www/catalogue.js`. Remplacez ce fichier par une nouvelle version, envoyez-le dans le dépôt GitHub, et une nouvelle compilation se lance automatiquement. Changez aussi le numéro `version` dans `package.json`.

## Structure du projet

| Élément | Rôle |
|---|---|
| `www/` | L'application (HTML, catalogue, bibliothèques locales) |
| `electron/main.js` | Fenêtre Windows |
| `capacitor.config.json` | Configuration Android |
| `assets/` | Icône et écran de démarrage |
| `.github/workflows/build.yml` | Compilation automatique APK + EXE |

Tester sur PC avant compilation (Node.js 22 requis) : `npm install` puis `npm start`.

---
Conception : kabomczocoly — Ingénieur Pédagogique, IEF de Keur Massar.
