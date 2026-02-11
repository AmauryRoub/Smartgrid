
# Rendu final

## Groupe

Ce travail a été réalise par **Amaury ROUBERTOU** et **Maxime GOARIN**.

## HandlerConsumers

Ce gestionnaire traite les requêtes liées aux consommateurs d’électricité.  
Il permet notamment de :

- Récupérer la liste de tous les consommateurs.
- Obtenir un consommateur spécifique via son ID.
- Créer, mettre à jour ou supprimer un consommateur (`Consumer`).
- Créer une borne de recharge pour véhicule électrique (`EVCharger`).

## HandlerConsumptionGrid

Ce gestionnaire répond à une requête qui retourne la **consommation totale d’énergie** d’un réseau électrique donné.

## HandlerPersonPut

Ce gestionnaire permet **d’ajouter un utilisateur** dans le système.

Une fois Docker et Gradle lancés, l'interface accessible sur `localhost:8082` affiche un onglet **Add User**.  
Ce formulaire permet de saisir les informations nécessaires (nom, prénom, etc.) pour créer une nouvelle personne.

## HandlerPersonDelete

Ce gestionnaire permet **de supprimer un utilisateur** existant.

Après avoir démarré Docker et Gradle, l'interface sur `localhost:8082` affiche une **icône en forme de poubelle** permettant de supprimer un utilisateur de la base.

## HandlerGrid

Ce gestionnaire traite les requêtes HTTP concernant un **réseau électrique spécifique** (`Grid`).

Lorsqu’un client envoie une requête avec l’identifiant d’un réseau :

- Les informations correspondantes sont extraites de la base de données (nom, description, liste des utilisateurs et capteurs associés).
- La réponse est renvoyée au format JSON via l’API REST Vert.x.

Il gère également les cas d’erreur (ID invalide, réseau inexistant...).

## HandlerGrids

Ce gestionnaire permet **de récupérer la liste des réseaux électriques** disponibles.

Il interroge la base de données pour obtenir les identifiants (`ID`) de tous les réseaux (`Grid`) et renvoie un tableau JSON contenant uniquement ces identifiants.  
Cela permet, par exemple, d’alimenter une interface de sélection de réseau.

## HandlerIngressWindTurbine

Ce gestionnaire reçoit les **données transmises par une éolienne**.

Lorsqu’une requête POST est envoyée avec :

- Un identifiant d’éolienne.
- Un horodatage.
- Des mesures de vitesse et de puissance.

Le gestionnaire :

- Traite les données.
- Associe chaque mesure à son capteur.
- Les enregistre en base sous forme de `DataPoints`.
- Calcule l’énergie produite (avec un intervalle supposé de 60 secondes).
- Renvoie une réponse JSON de confirmation.

## HandlerMeasurement

Ce gestionnaire permet **de récupérer les détails d’une mesure** spécifique à partir de son ID.

Il interroge la base pour retourner les informations suivantes sous forme JSON :

- Nom de la mesure.
- Unité.
- Capteur associé.

Il gère aussi les cas d’erreur (ID invalide, mesure inexistante, problème serveur...).

## HandlerPerson

Ce gestionnaire permet **de récupérer les informations d’une personne** via son identifiant.

Les données retournées sous forme JSON incluent :

- Le nom et le prénom.
- Le réseau associé.
- Les capteurs possédés.

En cas d’erreur (ID invalide, personne introuvable...), une réponse adaptée est renvoyée.

## HandlerPersonPost

Ce gestionnaire permet **de mettre à jour les informations d’une personne** via son ID.

Il traite les requêtes HTTP `PUT` ou `PATCH` contenant un corps JSON avec les champs à modifier (prénom, nom, réseau, capteurs, etc.).

- Les éléments non valides sont ignorés sans provoquer d’erreur.
- Une réponse de succès est envoyée si la mise à jour réussit.
- Sinon, une réponse d’erreur est renvoyée.

## HandlerPersons

Ce gestionnaire permet **de récupérer tous les identifiants des personnes** enregistrées.

Il interroge la table `Person` de la base de données et renvoie un tableau JSON contenant tous les IDs.  
En cas d’erreur serveur, une réponse 500 est renvoyée.

## HandlerProducers

Ce gestionnaire répond à une requête renvoyant la **liste des producteurs d’énergie**.

Pour chaque producteur, des données spécifiques sont fournies :

- Type (éolienne, panneau solaire...).
- Taille (éolienne).
- Efficacité (`efficiency` pour les panneaux solaires).

## HandlerProductionGrid

Ce gestionnaire traite une requête HTTP permettant **de récupérer la production totale d’énergie d’un réseau**.

Fonctionnement :

- Vérifie que le réseau (via son ID) existe en base.
- Calcule la somme des dernières valeurs de production des producteurs via une requête SQL.
- Renvoie le total en JSON.
- En cas d’erreur (ID invalide, réseau absent...), une réponse d’erreur appropriée est envoyée.

## HandlerSensor

Ce gestionnaire traite une requête GET sur un **capteur spécifique** via son ID.

Il renvoie toutes les informations détaillées du capteur :

- Type.
- Mesures associées.
- Propriétaires.
- Attributs spécifiques.

## HandlerSensorsKind

Ce gestionnaire répond à une requête GET pour obtenir **tous les capteurs d’un certain type**.

Il renvoie un **tableau JSON** contenant uniquement les identifiants (`ID`) de ces capteurs.

## HandlerSensorPost

Ce gestionnaire traite les requêtes PUT permettant **de modifier un capteur existant**.

Il met à jour :

- Les données générales.
- Les attributs spécifiques selon le type du capteur.

Le bon fonctionnement peut être vérifié via l’interface accessible sur `localhost`.

## HandlerValuesMeasurement

Ce gestionnaire traite les requêtes GET visant **à récupérer toutes les valeurs temporelles associées à une mesure donnée**.

