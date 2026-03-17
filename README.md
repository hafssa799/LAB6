# LAB 6 : Analyse statique d'un APK avec MobSF dans la VM Mobexler

## Informations générales
- **Date d'analyse :** 17 Mars 2026
- **Analyste :** Hafssa
- **APK analysé :** app-debug.apk
- **Outils utilisés :** MobSF v3.9+ dans VM Mobexler

## Objectifs du Lab
L'objectif de ce laboratoire est de réaliser l'analyse statique détaillée d'une application Android (APK) en utilisant l'outil MobSF (Mobile Security Framework) au sein de la machine virtuelle Mobexler. Cela permet d'identifier les vulnérabilités de sécurité, d'étudier le code et la configuration réseau, et de corréler les résultats avec le standard OWASP MASVS.

---

## Étape 1 : Préparation de l'environnement d'analyse
1. Démarrage de la VM Mobexler et connexion.
2. Création de l'arborescence de travail (dans la VM).
   ```bash
   mkdir -p ~/apk_analysis/$(date +%Y-%m-%d)
   cd ~/apk_analysis/$(date +%Y-%m-%d)
   ```
3. Copie de l'APK (ex: `app-debug.apk`) dans le répertoire de travail et calcul de son intégrité via `sha256sum`.
   ```bash
   sha256sum app-debug.apk > apk_hash.txt
   ```
4. Création du fichier de traçabilité `analyse_info.txt`.

> **Note :** Insérez ici une capture d'écran du terminal montrant la création du dossier et le calcul du SHA-256.
> ![Capture d'écran - Préparation de l'environnement](./screenshots/etape1_preparation.png)

---

## Étape 2 : Lancement de MobSF
1. Ouverture du terminal pour lancer MobSF :
   ```bash
   cd ~/tools/Mobile-Security-Framework-MobSF
   ./run.sh 127.0.0.1:8000
   ```
2. Accès à l'interface web locale via `http://127.0.0.1:8000`.
3. Validation du démarrage du serveur.

> **Note :** Insérez ici une capture d'écran du terminal affichant "Server is running" et l'interface d'accueil de MobSF.
> ![Capture d'écran - Lancement de MobSF](./screenshots/etape2_mobsf_home.png)

---

## Étape 3 : Import et analyse de l'APK
1. Clic sur **Upload & Analyze** dans l'interface de MobSF.
2. Sélection de l'APK (`app-debug.apk`).
3. Attente de la fin de l'analyse et affichage du tableau de bord global avec le "Security Score".

> **Note :** Insérez ici une capture d'écran de l'analyse en cours et du rapport généré (Dashboard).
> ![Capture d'écran - Analyse Dashboard](./screenshots/etape3_dashboard_mobsf.png)

---

## Étape 4 : Analyse du manifeste et des permissions
1. Navigation vers l'onglet **App Information** pour voir le package, la version et le SDK.
2. Examen de l'onglet **Manifest Analysis** pour découvrir des configurations dangereuses (p. ex. `android:debuggable="true"` ou `android:allowBackup="true"`).
3. Identification des permissions dangereuses (comme `ACCESS_FINE_LOCATION`, etc.).
4. Analyse des composants exportés (`android:exported="true"`).

> **Note :** Insérez ici une capture d'écran des permissions et du manifeste.
> ![Capture d'écran - Manifeste & Permissions](./screenshots/etape4_manifest_permissions.png)

---

## Étape 5 : Analyse de la configuration réseau
1. Recherche du fichier `network_security_config.xml` dans l'onglet **Files** si existant.
2. Vérification de l'attribut `android:usesCleartextTraffic="true"` ou du support des trafics non chiffrés.
3. Listage des endpoints et URL communiquant avec l'application.

> **Note :** Insérez ici une capture d'écran montrant les Endpoints découverts ou les configurations de trafic.
> ![Capture d'écran - Analyse Réseau](./screenshots/etape5_network.png)

---

## Étape 6 : Analyse du code et des ressources
1. Accès à la section **Code Analysis** pour découvrir les vulnérabilités par sévérité.
2. Vérification des secrets embarqués dans **Hardcoded Secrets** (clés d'API, mots de passe).
3. Vérification des **URLs and Emails** ainsi que l'examen manuel des fichiers `.xml` et `.properties`.

> **Note :** Insérez ici une capture d'écran des alertes Code Analysis / Hardcoded Secrets.
> ![Capture d'écran - Code Analysis / Secrets](./screenshots/etape6_code_analysis.png)

---

## Étape 7 : Corrélation avec OWASP MASVS
1. Rapprochement des vulnérabilités avec les règles du standard OWASP MASVS (ex: MSTG-STORAGE-14 pour un secret hardcodé).
2. Identification des guides de test liés (MASTG) pour confirmer les vulnérabilités trouvées de façon statique.

> **Note :** Insérez ici une capture d'écran ou un extrait de votre fichier de corrélation MASVS.
> ![Capture d'écran - Corrélation MASVS](./screenshots/etape7_masvs.png)

---

## Étape 8 : Exportation et analyse du rapport complet
1. Dans l'interface web, clic sur **Generate PDF Report** pour obtenir le rapport détaillé.
2. Analyse du rapport généré et validation des vulnérabilités critiques pour trier les faux positifs des vrais problèmes exploitables.

> **Note :** Insérez ici une capture d'écran du téléchargement du rapport PDF.
> ![Capture d'écran - Export Rapport](./screenshots/etape8_export.png)

---

## Étape 9 : Rédaction du mini-rapport d'audit
Consultez le fichier `rapport_final.md` pour le résumé exécutif complet et détaillé des vulnérabilités et des recommandations.

### Aperçu du Résumé Exécutif
L'analyse statique de l'application **app-debug.apk** révèle plusieurs risques liés à la sécurité. Les principales vulnérabilités concernent :
- **Stockage non sécurisé de données sensibles** (Secrets dans le code et les ressources).
- **Configurations de déploiement** (L'application est susceptible d'être `debuggable`).
- **Sur-privilège** (Permissions demandées potentiellement excessives).

**Recommandations clés :**
1. Désactiver la fonctionnalité Debug (`android:debuggable="false"`).
2. Nettoyer les composants exportés (`android:exported="false"` sauf si nécessaire).
3. Utiliser un stockage sécurisé (ex: `EncryptedSharedPreferences`) et ne **jamais** stocker de clés d'API en dur dans le code (Hardcoded secrets).
4. Restreindre les permissions aux stricts cas d'usage obligatoires.

---
*Ce dépôt GitHub contient les rendus du LAB 6 - Analyse statique d'un APK avec MobSF.*
