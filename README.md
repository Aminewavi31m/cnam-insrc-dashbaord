# cnam-insrc-dashbaord
# Cahier des charges - Brique Dashboard (Projet INSEC)

## 1. Contexte et Objectifs
Le centre associé CNAM INTEC Paris propose des formations entièrement à distance via le site INSEC.
Après un an d'existence, l'objectif est d'intégrer un **Dashboard (Tableau de bord)** centralisé 
permettant de piloter l'activité et de connecter les différents acteurs de la plateforme.

## 2. Périmètre Fonctionnel (Gestion des Rôles)
le dashboard sera segmenté en 3 profils d'utilisateurs distincts. Voici les pinformations et 
fonctionnalités proposées pour chacun :


### Profil 1 : Étudiants
Ce rôle permet à l'apprenant de suivre son parcours de formation à distance.
*  **Informations personnelles :** Nom, prénom, matricule, photo de profil, coordonnées (email, 
téléphone).
*  **Suivi académique :** Liste des formations et module rejoints, progression dans les cours,
calendrier des examens.
*  **Résultats :** Notes par module, bulletins téléchargeables, attestations de réussite.
*  **Suivi administratif :** Statut de l'inscription, historique et suivi des paiements.


###  Profil 2 : Enseignants
Ce rôle permet  aux formateurs de gérer leurs modules et le suivi de leurs étudiants.
* **Informations professionnelles :** Nom, prénom, spécialité/matières enseignées, planning des 
interventions.
* **Gestion pédagogique :** Liste des classes et des étudiants affectés à leurs cours.
* **Évaluations :** Interface de saisie et de modification des notes des étudiants.
* **Ressources :** Espace pour mettre en ligne des supports de cours ou des devoirs.

###  Profil 3 : Administrateurs
Ce rôle offre une vue globale et le contrôle total sur la plateforme.
* **Gestion des utilisateur (CRUD) :** Ajouter, modifier ou désactiver des comptes (Étudiants,
Enseignants, Admin).
* **Gestion des offres :** Création et modification des fiches "Formations" et "Modules".
* **Tableau de bord statistique :** Nombre d'étudiants actifs, taux de réussite par formation,
statistiques financières des inscriptions.


##  3. Amélioration Ergonomique
*    **Page Contact :** Intégration d'un formulaire de contact dynamique relié à une adresse email
ou à l'espace Admin pour centraliser et traiter les demandes d'assistance des utilisateurs.

##  4. Spécifations Techniques (En attente de validation)
*    **Stack technique :** À définir selon l'architecture existante du site INSEC.
*    **Base de données :** À définir.
