# 📘 Projet : Tests Automatiques Bash en Python

## 🎯 Objectif
Développer un ensemble de **tests automatisés en Python** permettant de **vérifier si un script Bash exécute correctement les commandes Unix attendues**.  
Ce système servira à **évaluer automatiquement les travaux des étudiants de L1 sur Caséine**, en remplacement des quiz sur Eprel.

---

## 🧩 Besoins Fonctionnels
- Créer des **tests Python** capables de :
  - Vérifier la **présence** et la **structure** des fichiers/dossiers.
  - **Lire** le contenu d’un fichier pour valider la syntaxe ou la logique.
  - **Exécuter** un script Bash fourni par l’étudiant.
  - **Comparer** les résultats obtenus avec ceux attendus.
  - **Attribuer une note finale** (totale ou partielle selon la justesse).
  - **Gérer les erreurs** et renvoyer des messages explicites à l’étudiant.

---

## 🧠 Attentes Pédagogiques
- Les tests doivent **correspondre exactement à l’exercice donné**.
- Chaque test doit **couvrir toutes les possibilités de réponse**.
- Les **notes partielles** doivent être attribuées en cas de réponse incomplète mais correcte en partie.
- Le système doit être **fiable et réutilisable** pour d’autres exercices.

---

## 🗓️ Calendrier Prévisionnel

| Période | Objectifs principaux |
|----------|----------------------|
| **27 oct – 2 nov** | Étude du fonctionnement de Caséine (structure des fichiers, gestion des exercices) OU révision Python/Linux. |
| **10 nov – 16 nov** | Répartition des tâches entre les membres du groupe. |
| **24 nov – 30 nov** | Début du développement des tests Python. |
| **8 déc – 14 déc** | Intégration et validation des premiers tests. |
| **22 déc – 28 déc** | Tests finaux et préparation à la soutenance. |
| **Janvier** | **Première soutenance** |
| **Mars** | **Deuxième soutenance** |

🗣️ Réunions chaque **mardi et mercredi à 14h** sur **Discord** (en appel vocal).

---

## 🛠️ Outils et Ressources
- **Gestion de version :** [GitHub](https://github.com)
- **Plateforme d’évaluation :** Caséine
- **Suivi de projet :** [Trello – Projet M1](https://trello.com/b/pGt4OsMO/projet-m1)
- **Documentation utile :**
  - IVPL (pour le validator)
  - Documentation Caséine

---

## 🐍 Compétences Python requises
- Vérifier l’existence de fichiers et de dossiers (`os`, `pathlib`)
- Lire et analyser le contenu d’un fichier
- Exécuter un script Bash (`subprocess`)
- Comparer des sorties attendues / obtenues
- Gérer les exceptions et afficher les erreurs
- Calculer et afficher une **note finale et partielle**

---

## 🧪 Architecture des Tests
1. **Exécution du fichier Bash** soumis par l’étudiant.  
2. **Analyse du résultat :**
   - Sortie standard / erreurs
   - Création de fichiers / dossiers attendus  
3. **Comparaison** avec une **maquette de référence**.  
4. **Attribution d’une note :**
   - ✅ 100 % si tout est correct  
   - ⚠️ Note partielle selon les éléments validés  
5. **Retour utilisateur** clair avec erreurs identifiées.

---

## ⚙️ Travail sur Caséine
- Utilisation de **VPL (Virtual Programming Lab)** et de son fichier `vpl_evaluate.cases`.
- Création d’un **validator** adapté.
- Vérification :
  - Des noms de fichiers
  - De l’absence de fichiers ou dossiers supplémentaires
- Tests sur **IVPL** avant intégration finale.

---

## 🧾 Remarques
- Le système doit permettre une **évaluation partielle** en cas de réponse partiellement correcte.  
- Une **maquette** sera créée pour comparer les résultats attendus et obtenus.

---
