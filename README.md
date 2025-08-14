# Analyseur de Répertoire Audio avec Extraction JSON

## 📋 Description

Ce programme analyse un répertoire d'enregistrements audio et extrait automatiquement les dates, heures et durées depuis les noms de fichiers au format `Voix [yymmdd_hhmmss].extension`.

## 🎯 Fonctionnalités

*   **✅ Extraction automatique** : Date, heure, durée, et taille depuis le nom de fichier.
*   **📊 JSON structuré** : Export complet avec métadonnées et statistiques.
*   **🕐 Calcul de durée** : Utilise `mutagen` (léger) ou `pydub` (fallback).
*   **🔄 Suggestions de renommage** : 5 formats proposés automatiquement.
*   **📱 Affichage interactif** : Tableaux `pandas` + JSON viewer intégré.

## 📁 Format de fichier supporté

Le programme est conçu pour traiter les fichiers audio dont le nom suit ce modèle :

`Voix aammjj_hhmmss.extension`

**Exemples :**

*   `Voix 250730_153949.m4a` → `30/07/2025 15:39:49`
*   `Voix 241225_083012.mp3` → `25/12/2024 08:30:12`

**Extensions supportées :** `.m4a`, `.mp3`, `.wav`, `.mp4`, `.aac`, `.ogg`, `.flac`.

## 🚀 Utilisation rapide

1.  **Configurer** : Modifiez la variable `AUDIO_DIRECTORY` dans la Cellule 1 pour indiquer le chemin vers votre répertoire audio.
2.  **Exécuter** : Lancez les 2 cellules séquentiellement.
3.  **Résultats** : Un fichier JSON, les statistiques et les suggestions de renommage sont générés automatiquement.

## 📊 JSON généré (exemple)

Voici un exemple du format de sortie JSON pour un fichier analysé :

```json
{
  "original_filename": "Voix 250730_153949.m4a",
  "parsed_date": "2025-07-30",
  "parsed_time": "15:39:49",
  "duration_formatted": "02:07",
  "file_size_mb": 12.4
}
```

## 🛠️ Dépendances optionnelles

Pour le calcul de la durée des fichiers audio, vous pouvez installer les paquets suivants :

```bash
pip install mutagen pydub
```

*   **`mutagen`** : Léger et rapide, recommandé pour extraire les métadonnées.
*   **`pydub`** : Plus puissant, il nécessite `ffmpeg` pour fonctionner. C'est une solution de repli universelle.

## ⚡ Avantages

*   **🎯 Aucune configuration complexe requise** : Simple à mettre en place.
*   **🔍 Détection automatique du format des fichiers** : Gère les formats de nom de fichier de manière robuste.
*   **📈 Statistiques complètes** : Durée totale, durée moyenne, et taux de succès de l'analyse.
*   **🛡️ Mode simulation** : Prévisualisez les changements de nom avant de les appliquer réellement.
*   **💾 Export multiple** : Génère un fichier JSON, des suggestions de renommage et des rapports d'analyse.
