# Cadre du projet
Objectif : L'objectif de notre projet est de développer un système capable de reconnaître des visages et les identifier sur des images. Nous allons entraîner notre propre modèle de machine learning à partir de zéro, sans utiliser de modèles pré-entraînés. 

Le projet présente quelques limites importantes : la première est la capacité de traitement local, ce qui signifie que nous devons gérer efficacement l'entraînement pour éviter des temps de calcul excessifs. Nous devons aussi garantir une précision minimale, tout en maintenant un bon compromis entre performance et temps d'exécution. 
Concernant les contraintes pour l'utilisateur, nous visons une interface simple où l’utilisateur pourra charger des images et obtenir des résultats précis, sans avoir besoin de compétences techniques pour interagir avec l’outil.

Le cahier des charges que nous avons défini comprend donc ces éléments : une précision minimale acceptable, un temps de traitement raisonnable, et une simplicité d’utilisation. (faudrait le faire pour si il demande. Au moins un vite fait)

# Jeu de données
Pour entraîner et tester notre modèle, nous avons constitué un jeu de données spécifique. Nous avons sélectionné un ensemble d’images variées qui comprend plusieurs catégories d’objets. Cela nous permettra de créer un modèle capable de généraliser sur différents types d’images. En ce qui concerne la taille, nous nous sommes assurés d'avoir un dataset assez large pour éviter les biais d'entraînement, avec un bon équilibre entre les différentes classes d'images. Cela est essentiel pour que notre modèle soit capable de traiter efficacement des données non vues.


# Stratégie de validation
Pour valider la robustesse de notre technique, nous avons mis en place une stratégie claire. Nous avons déjà divisé notre jeu de données en trois ensembles : un pour l'entraînement, un pour la validation, et un dernier pour les tests finaux. Nous allons effectuer plusieurs tests dans des contextes différents pour vérifier la robustesse du modèle. 

Par exemple, nous prévoyons d’introduire du bruit visuel sur certaines images pour voir comment le modèle réagit, ou d'utiliser des angles différents pour observer son comportement face à des variations. Chaque test est conçu pour ajuster les hyperparamètres du modèle, tels que le taux d'apprentissage et le nombre de couches, et pour surveiller des métriques comme la précision, le taux d'erreur, et la robustesse face à des images perturbées.

Nous avons décider d'utiliser tensorflow qui facilite la création de réseaux de neurones, c'est un outil qui aide à construire des modèles d'apprentissage automatique. Il est conçu pour fonctionner sur différents types de matériel (ordinateurs personnels, serveurs avec GPU pour un traitement plus rapide, etc.), ce qui le rend puissant et flexible.