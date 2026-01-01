# Pipeline CI/CD avec Jenkins, GitHub, Docker et ngrok

Projet de démonstration d'un pipeline CI/CD complet utilisant Jenkins, GitHub, Docker et ngrok pour automatiser le build, les tests et le déploiement d'une application Spring Boot.

## Description

Ce projet implémente un pipeline CI/CD automatisé pour une application Point of Sale (POS) développée avec Spring Boot. Le pipeline automatise le processus de build, de test et de création d'images Docker à chaque push sur GitHub.

## Technologies

- **Java 17** - Langage de programmation
- **Spring Boot 3.2.1** - Framework Java
- **Maven** - Gestionnaire de dépendances et build
- **Jenkins** - Serveur CI/CD
- **Docker** - Conteneurisation
- **ngrok** - Tunnel pour exposer Jenkins localement
- **GitHub** - Contrôle de version et webhooks

## Fonctionnalités

- API REST avec Spring Boot
- Pipeline Jenkins automatisé
- Build et packaging avec Maven
- Création d'images Docker
- Intégration GitHub via webhooks
- Exposition locale via ngrok

## Installation

### Prérequis

- Java 17 ou supérieur
- Maven 3.6+
- Docker Desktop
- Jenkins
- Compte ngrok

### Étapes d'installation

1. Cloner le repository :
```bash
git clone https://github.com/OsamaMansouri/Pipeline-CI-CD-Jenkins-GitHub-Docker-ngrok.git
cd Pipeline-CI-CD-Jenkins-GitHub-Docker-ngrok
```

2. Naviguer vers le projet :
```bash
cd POV-JAVA
```

3. Build du projet :
```bash
mvn clean install
```

4. Exécuter l'application :
```bash
mvn spring-boot:run
```

L'application sera accessible sur `http://localhost:8282`

## Structure du projet

```
Pipeline-CI-CD-Jenkins-GitHub-Docker-ngrok/
├── POV-JAVA/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── com/example/Point/of/sale/
│   │   │   │       ├── PointOfSaleApplication.java
│   │   │   │       └── controller/
│   │   │   │           └── HelloController.java
│   │   │   └── resources/
│   │   │       └── application.properties
│   │   └── test/
│   ├── Dockerfile
│   └── pom.xml
└── README.md
```

## Configuration CI/CD

### Jenkins Pipeline

Le pipeline Jenkins est configuré pour :
- Cloner le code depuis GitHub
- Build le projet avec Maven
- Créer une image Docker
- Gérer les artefacts

### Webhook GitHub

Configurer le webhook GitHub pour pointer vers votre URL ngrok :
```
https://[votre-url-ngrok]/github-webhook/
```

## Docker

### Build de l'image Docker

```bash
docker build -t lachgar/pos .
```

### Exécution du conteneur

```bash
docker run -p 8282:8282 --name pos-app lachgar/pos
```

## API Endpoints

- `GET /` - Message de bienvenue
- `GET /user` - Liste des utilisateurs
- `GET /presentation` - Présentation

## Licence

Ce projet est fourni à des fins éducatives.
