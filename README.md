# EcoHouse - Soyez écolo !

**EcoHouse** est un jeu de gestion domestique développé sur Android. Le défi : gérer les imprévus du quotidien pour maintenir un domicile aussi écologique que possible face à un chaos grandissant.

## Concept & Gameplay

Dans **EcoHouse**, le calme est une illusion. Des problèmes écologiques surviennent de façon aléatoire dans votre maison, et vous devez agir avec rapidité et précision pour les neutraliser.

### Les mécaniques de jeu
Chaque problème nécessite une interaction spécifique pour être résolu :
- **Plomberie :** Des fuites d'eau apparaissent dans la cuisine ou la salle de bain. Tournez les robinets pour les stopper.

- **Électricité :** Éteignez les lumières restées allumées en cliquant sur les interrupteurs.

- **Électroménager :** Fermez le réfrigérateur ou éteignez les plaques de cuisson via une icône d'interaction.

- **Thermique :** Régulez la cheminée par un glissement de doigt sur une jauge dédiée pour éviter la surchauffe.

### La Jauge d'Urgence
Le cœur du défi repose sur la gestion de la pression:
- **Malus :** La jauge augmente proportionnellement au nombre de problèmes actifs.

- **Bonus :** Chaque problème résolu diminue la jauge (actuellement fixé à 20% de réduction par rapport aux problèmes actifs).

- **Fin de partie :** La partie s'arrête quand la jauge est pleine. Vous pouvez alors consulter votre temps, le nombre de problèmes résolus et votre record personnel.

## Architecture & Conception Technique
Le projet a été développé en Java pour Android, en utilisant l'architecture **MVVM (Model-View-ViewModel)** pour garantir une séparation stricte entre la logique de jeu et l'affichage.

### Structure du Code
- **ViewModel (GameViewModel) :** Le cerveau du jeu. Il gère la boucle principale, l'apparition des problèmes et le calcul de la jauge d'urgence.

- **Vue (GameFragment) :** Capte les interactions tactiles et observe les données (LiveData) pour mettre à jour l'interface en temps réel.

- **Modèle de données :** Utilisation de l'héritage pour une extensibilité maximale:

    - `EcoProblem` (Classe abstraite) : Définit la base de chaque problème.
    - `BasicProblem :` Pour les actions simples de type On/Off.
    - `FaucetProblem :` Pour les interactions complexes (ex: calcul de l'angle de rotation du robinet).

### Accessibilité & Responsivité
- Utilisation systématique de `contentDescription` pour les lecteurs d'écran.

- Interface construite avec `ConstraintLayout` pour assurer la compatibilité et la réactivité sur toutes les tailles d'écrans Android.

## Évolutions futures
- **Audio :** Ajout d'effets sonores (eau, clics, alertes) et d'une musique d'ambiance.

- **Immersion :** Remplacer le tutoriel textuel par une mini-démo jouable.

- **Équilibrage :** Calculer les bonus de jauge de façon dynamique selon la difficulté du problème résolu.

- **Personnalisation :** Messages de "Game Over" variés selon la cause de l'échec.