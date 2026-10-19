# Gestion des employés — Spring Boot

## Présentation du projet

Ce projet consiste à développer une application REST de gestion des employés à l'aide de Spring Boot, Spring Data JPA et MySQL.

Il est réalisé dans le cadre du module **Ingénierie des systèmes sécurisés** et constitue la première étape de la mise en place d'un pipeline CI/CD intégrant AWS RDS et SonarQube.

## Technologies utilisées

- Java
- Spring Boot
- Spring Web
- Spring Data JPA / Hibernate
- MySQL
- Maven
- Git et GitHub
- Postman

## Fonctionnalités

- Connexion à une base de données MySQL.
- Récupération des informations d'un employé par son identifiant.
- Exposition d'une API REST.
- Utilisation de ModelMapper pour la conversion des objets.

## Structure du projet

```text
src/main/java/ma/ensias/employe/
├── configuration/
├── controller/
├── entite/
├── reponse/
├── repository/
├── service/
└── EmployeApplication.java

src/main/resources/
└── application.properties
```

## Configuration

Configurer le fichier `application.properties` avec les paramètres de connexion à la base de données MySQL :

```properties
server.port=9090
spring.datasource.url=jdbc:mysql://localhost:3306/employedemo
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
```

Remplacer les variables d'environnement par les identifiants configurés sur votre environnement d'exécution. Ne jamais publier les mots de passe dans le dépôt GitHub.

## Installation et exécution

Cloner le dépôt :

```bash
git clone https://github.com/drbouzidi/employe.git
cd employe
```

Lancer l'application avec Maven :

```bash
./mvnw spring-boot:run
```

Sous Windows :

```bash
mvnw.cmd spring-boot:run
```

L'application sera accessible sur le port **9090**.

## Tester l'API

**Endpoint :**

```http
GET http://localhost:9090/employes/{id}
```

Exemple :

```http
GET http://localhost:9090/employes/1
```

Cette requête permet de récupérer les informations de l'employé ayant l'identifiant `1`, si celui-ci existe dans la base de données.

## Perspectives d'évolution

Les prochaines étapes du projet sont :

- **AWS RDS :** hébergement de la base de données MySQL dans le cloud.
- **SonarQube :** analyse statique du code et contrôle de la qualité.
- **Pipeline CI/CD :** automatisation de la compilation, des tests et de l'analyse du code.
- **Sécurité :** gestion sécurisée des identifiants et des variables d'environnement.

## Contexte académique

Projet réalisé dans le cadre du module **Ingénierie des systèmes sécurisés** à l'École Nationale Supérieure d'Informatique et d'Analyse des Systèmes (ENSIAS), Université Mohammed V de Rabat.
