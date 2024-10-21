# **Cahier des charges**
### **Projet : Modèle de reconnaissance faciale utilisant TensorFlow**

## 1. **Introduction**

### 1.1 Contexte du projet
Ce projet de reconnaissance faciale a pour but de développer un système capable de comparer une image faciale avec une base de données (DB) et d'identifier la personne correspondante. Le modèle de reconnaissance utilisera TensorFlow et sera entrainé par l'équipe de développement afin d'avoir la meilleure précision possible. 

### 1.2 Objectifs généraux
L'objectif principal du projet est de développer un modèle capable de :
- **Reconnaître et identifier** une personne à partir d'une image faciale en la comparant avec des images stockées dans une base de données.
- **Classer** les images faciales selon leur correspondance avec la base de données.
- Offrir une précision suffisante pour garantir une identification correcte même en présence de variations (expressions faciales, angles, luminosité).

### 1.3 Périmètre du projet
Le projet se limite à l’identification faciale à partir d'images statiques. Il ne couvre pas l'analyse de vidéos en temps réel ou la détection de plusieurs visages dans une même image. Il se concentre également sur la reconnaissance faciale d'individus présents dans une base de données limitée à un certain nombre d'entrées.

---

## 2. **Description fonctionnelle**

### 2.1 Fonctionnalités principales
Les fonctionnalités essentielles du projet incluent :
1. **Chargement et prétraitement des images** : Les images fournies par l'utilisateur doivent être analysées et traitées (redimensionnement, normalisation) pour être compatibles avec le modèle d'entraînement.
2. **Entraînement du modèle de reconnaissance faciale** : À partir d'un ensemble de données d'images faciales, un modèle sera entraîné pour extraire des caractéristiques distinctives et effectuer une comparaison avec une base de données.
3. **Comparaison avec une base de données** : Le modèle pourra comparer une nouvelle image avec celles stockées dans une base de données, afin de déterminer la personne correspondante.
4. **Affichage des résultats** : Une interface simple permettant de voir la correspondance entre l'image testée et la base de données, avec un score de confiance pour chaque identification.

### 2.2 Fonctionnalités secondaires
- **Gestion des images incorrectes** : Si une image ne respecte pas les critères (ex. : pas de visage), le système affichera une erreur indiquant les exigences minimales.
- **Interface utilisateur (UI)** : Création d’une interface utilisateur simple pour charger une image et afficher le résultat d’identification.
- **Ajout dynamique à la base de données** : Possibilité pour l’utilisateur d’ajouter de nouvelles images à la base de données en cours de fonctionnement.

---

## 3. **Exigences utilisateurs**

### 3.1 Profil des utilisateurs
- **Utilisateurs techniques** : Ceux qui entraînent et déploient le modèle.
- **Utilisateurs finaux** : Administrateurs ou responsables de sécurité souhaitant utiliser l'outil pour l'identification faciale.

### 3.2 Besoins des utilisateurs
Les utilisateurs finaux ont besoin :
- D’un système rapide et facile à utiliser pour comparer une image faciale avec la base de données.
- D'une interface simplifiée qui ne nécessite pas de compétences techniques pour effectuer des identifications.

### 3.3 Contraintes utilisateur
- **Matériel nécessaire** : L'utilisateur doit disposer d'un appareil capable de faire tourner le produit final et d'y mettre des photos.
- **Accès aux données** : L'utilisateur doit disposer d'une connexion locale ou distante à la base de données contenant les images de référence.

---

## 4. **Exigences techniques**

### 4.1 Plateforme cible
- **PC ou serveurs** avec des capacités suffisantes pour l'entraînement de modèles TensorFlow. Le projet ne supportera pas initialement les plateformes mobiles.


### 4.2 Technologies utilisées
- **TensorFlow** : Pour la création, l'entraînement et le déploiement du modèle de reconnaissance faciale.
- **Python** : Pour le développement du pipeline de traitement des images et de gestion de la base de données.
- **OpenCV** : Pour le prétraitement des images (redimensionnement, détection faciale).
- **SQLite, MongoDB, PostgreSQL** : Pour stocker les images faciales et leurs caractéristiques associées dans une base de données.
  
### 4.3 Performances attendues
- **Précision du modèle** : Le modèle doit atteindre une précision d'au moins 90 % sur les images de test.
- **Temps de traitement** : L’identification faciale d’une image doit se faire en moins de 3 secondes après le chargement.

---

## 5. **Livrables**

### 5.1 Liste des livrables
- **Modèle de reconnaissance faciale** : Modèle entraîné capable d'identifier des visages.
- **Base de données d'images** : Ensemble d'images prétraitées pour l'entraînement et la validation.
- **Documentation technique** : Explication du code, du modèle et des étapes d'entraînement.
- **Interface utilisateur** : Outil permettant de charger une image et de comparer avec la base de données.

---

## 6. **Critères de validation**

### 6.1 Tests fonctionnels
- **Reconnaissance d’image** : Tester avec des images non vues pendant l'entraînement pour vérifier l’efficacité du modèle.
- **Robustesse** : Tester la capacité du modèle à reconnaître des visages malgré des variations (lumière, angle, expressions).
- **Performance du système** : Mesurer le temps d'exécution et vérifier que les délais fixés sont respectés.

### 6.2 Métriques de performance
- **Précision** : Le modèle doit avoir une précision d'au moins 90 % sur le jeu de test.
- **Temps de traitement** : Moins de 3 secondes pour identifier un visage dans la base de données.

---

## 7. **Annexes**

- **Diagrammes d'architecture** : Plans détaillés du modèle de réseau de neurones utilisé.
- **Base de données utilisée** : Détails sur le dataset d'images faciales et les étapes de prétraitement.
