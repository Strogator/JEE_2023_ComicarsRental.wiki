# Cahier des charges - API de Gestion de Location de Véhicules

## Introduction
L'objectif de ce projet est de développer une API RESTful basée sur Spring pour la gestion de locations de véhicules. Cette API permettra aux utilisateurs de rechercher, réserver, annuler et gérer des locations de véhicules.

## Fonctionnalités principales

1. **Authentification et Gestion des Utilisateurs**
   - Les utilisateurs doivent pouvoir s'inscrire, se connecter et gérer leur profil.
   - Différenciation des rôles entre clients et administrateurs.

2. **Gestion des Véhicules**
   - Ajouter, mettre à jour, supprimer des informations sur les véhicules disponibles (marque, modèle, année, etc.).
   - Fournir une liste des véhicules disponibles avec des filtres de recherche.

3. **Réservation de Véhicules**
   - Permettre aux utilisateurs de rechercher des véhicules disponibles pour une plage de dates donnée.
   - Effectuer une réservation en spécifiant la date de début et la date de fin.
   - Annuler une réservation existante.

4. **Administration**
   - Les administrateurs doivent pouvoir gérer les utilisateurs, les véhicules et les locations.

## Fonctionnalités bonus
1. **Notifications**
   - Envoyer des notifications aux utilisateurs pour confirmer la réservation, rappeler le retour du véhicule, etc.

2. **Gestion des Locations**
   - Afficher l'historique des locations pour chaque utilisateur.
   - Calculer le coût total d'une location en fonction de la durée et du tarif du véhicule.

3. **Administration**
   - Visualiser les statistiques sur l'utilisation des véhicules.

## Endpoints API

- `/auth` - Gestion de l'authentification (inscription, connexion, déconnexion).
- `/users` - Gestion des profils utilisateurs.
- `/vehicles` - Gestion des informations sur les véhicules.
- `/reservations` - Gestion des réservations de véhicules.
- `/rentals` - Gestion des locations et de l'historique.
- `/admin` - Endpoints réservés aux administrateurs.

## Technologies

- Utilisation du framework Spring Boot.
- Utilisation de la base de données pour stocker les informations sur les utilisateurs, les véhicules et les réservations.

## Tests
Mettre en place des tests unitaires uniquement sur les fonctions publiques.

# Diagramme de la base de donné
```mermaid
erDiagram
    User ||--o{ Reservation : "Creates"
    User ||--o{ Rental : "Makes"
    Reservation }|..|{ Vehicle : "Applies to"
    Rental }|..|{ Reservation : "Includes"
    
    User {
        int UserID
        varchar Username
        varchar Password
        varchar Email
        varchar Role
    }

    Reservation {
        int ReservationID
        int UserID
        int VehicleID
        date StartDate
        date EndDate
        varchar Status
    }

    Rental {
        int RentalID
        int ReservationID
        decimal TotalCost
        date RentalDate
        date ReturnDate
        date ActualReturnDate
        varchar Status
    }

    Vehicle {
        int VehicleID
        varchar Brand
        varchar Model
        int Year
        decimal RentalRate
    }
```

## Planification
```mermaid
gantt
    title Planification du Projet
    dateFormat YYYY-MM-DD

    section Phases du Projet
        Analyse des Besoins           :2023-12-01, 2023-12-06
        Conception                    :2023-12-06  , 2023-12-13
        Développement                 :2023-12-13 , 2024-01-12
        Tests Unitaires               :2024-01-07 , 2024-01-16
        Documentation                 :2024-01-03 , 2024-01-19
```