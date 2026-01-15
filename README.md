# Installation php et composer

- Installation PHP : [https://www.php.net/downloads.php](https://www.php.net/downloads.php)
- Installation Composer : [https://getcomposer.org/download/](https://getcomposer.org/download/)

Ou plus simplement sur windows avec chocolatey : 

- Installation chocolatey [https://chocolatey.org/install](https://chocolatey.org/install#install-step1)

chocolatey install php composer

# Symfony

## Introduction

Symfony est un framework PHP qui implémente le pattern architectural MVC (Model-View-Controller). 

## Installation

### Créer un nouveau projet Symfony

Utilisez Composer pour initialiser un projet Symfony minimal :
```bash
composer create-project symfony/skeleton NomDuProjet
```

### Installer les dépendances pour une application web complète

Pour ajouter les composants nécessaires au développement d'une application web :
```bash
composer require webapp
```

## Structure du projet

### Dossiers principaux

- **bin/** : Contient les exécutables du framework
    - `console` : Interface en ligne de commande pour interagir avec Symfony
    - `phpunit` : Pont avec l'outil de tests unitaires PHPUnit

- **config/** : Configuration du framework (fichiers au format YAML)

- **migrations/** : Fichiers de migration pour la gestion de la base de données

- **public/** : Dossier racine accessible publiquement (point d'entrée de l'application)

- **src/** : Code source de l'application (contrôleurs, services, entités)

- **templates/** : Vues HTML (fichiers Twig)

- **tests/** : Tests unitaires et fonctionnels

- **translations/** : Fichiers de traduction pour l'internationalisation

- **var/** : Fichiers générés automatiquement (cache, logs, sessions)

- **vendor/** : Dépendances installées via Composer (non versionné)

## Lancement du serveur de développement

### Serveur PHP intégré

Démarrez un serveur de développement local avec PHP :

```bash
php -S localhost:8000 -t public
```

**Options :**
- `-S` : Spécifie l'adresse et le port du serveur
- `-t` : Définit le dossier racine (document root)

## Liens utiles

- Documentation officielle : [https://symfony.com/doc](https://symfony.com/doc)
- Symfony CLI : [https://symfony.com/download](https://symfony.com/download)
