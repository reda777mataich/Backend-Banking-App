# Backend Banking Application

## 📋 Présentation générale

Cette application backend bancaire est une API REST développée avec Spring Boot qui simule les fonctionnalités essentielles d'un système bancaire. Elle fournit une interface robuste pour la gestion des comptes bancaires et des opérations financières.

### 🎯 Objectif

Fournir une solution backend complète pour gérer les opérations bancaires courantes dans un environnement sécurisé et performant. Cette application peut être utilisée comme base pour des projets académiques ou comme référence pour l'apprentissage du développement backend avec Spring Boot.

### 🏦 Contexte

Application backend destinée à gérer les opérations bancaires de base telles que :
- Création et gestion de comptes bancaires
- Opérations de dépôt et retrait
- Virements entre comptes
- Consultation de soldes et d'historiques de transactions

---

## ✨ Fonctionnalités principales

- **Gestion des comptes bancaires**
  - Création de nouveaux comptes
  - Consultation des informations de compte
  - Mise à jour des informations
  - Suppression de comptes

- **Opérations bancaires**
  - Dépôt d'argent sur un compte
  - Retrait d'argent d'un compte
  - Virement entre deux comptes
  - Consultation du solde

- **Historique des transactions**
  - Enregistrement de toutes les opérations
  - Consultation de l'historique par compte
  - Suivi des mouvements financiers

---

## 🛠️ Technologies utilisées

### Backend
- **Java 17+** - Langage de programmation
- **Spring Boot** - Framework principal
- **Spring Data JPA** - Gestion de la persistance des données
- **Spring Web** - Développement d'API REST
- **Maven** - Gestion des dépendances et build

### Base de données
- **H2 Database** (par défaut) - Base de données en mémoire pour le développement
- Support de bases de données relationnelles (MySQL, PostgreSQL) via configuration

### Outils
- **Lombok** (si utilisé) - Réduction du code boilerplate
- **Spring Boot DevTools** - Rechargement automatique en développement

---

## 📁 Architecture du projet

```
Backend-Banking-App/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/banking/app/
│   │   │       ├── controller/      # Contrôleurs REST
│   │   │       ├── service/         # Logique métier
│   │   │       ├── repository/      # Accès aux données (JPA)
│   │   │       ├── entity/          # Entités JPA
│   │   │       ├── dto/             # Data Transfer Objects
│   │   │       └── exception/       # Gestion des exceptions
│   │   │
│   │   └── resources/
│   │       ├── application.properties   # Configuration
│   │       └── data.sql                 # Données initiales (optionnel)
│   │
│   └── test/                        # Tests unitaires et d'intégration
│
├── pom.xml                          # Configuration Maven
└── README.md                        # Documentation
```

### Rôle des couches

- **Controller** : Gère les requêtes HTTP et les réponses
- **Service** : Contient la logique métier de l'application
- **Repository** : Interface avec la base de données via JPA
- **Entity** : Représentation des tables de la base de données
- **DTO** : Objets de transfert de données entre couches

---

## 🚀 Installation et exécution

### Prérequis

- **JDK 17** ou supérieur installé
- **Maven 3.6+** installé
- **Git** pour cloner le repository
- Un IDE Java (IntelliJ IDEA, Eclipse, VS Code)

### Étapes d'installation

1. **Cloner le repository**
```bash
git clone https://github.com/reda777mataich/Backend-Banking-App.git
cd Backend-Banking-App
```

2. **Configuration de la base de données**

Modifier le fichier `src/main/resources/application.properties` selon vos besoins :

```properties
# Configuration H2 (par défaut)
spring.datasource.url=jdbc:h2:mem:bankingdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

# JPA Configuration
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# H2 Console (pour tester)
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console

# Port du serveur
server.port=8080
```

**Pour MySQL (optionnel) :**
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/banking_db
spring.datasource.username=root
spring.datasource.password=votre_mot_de_passe
spring.jpa.database-platform=org.hibernate.dialect.MySQL8Dialect
```

3. **Compiler le projet**
```bash
mvn clean install
```

4. **Lancer l'application**
```bash
mvn spring-boot:run
```

Ou directement avec Java :
```bash
java -jar target/backend-banking-app-0.0.1-SNAPSHOT.jar
```

L'application sera accessible sur : `http://localhost:8080`

---

## 📡 Endpoints de l'API

### Gestion des comptes

#### Créer un compte
```http
POST /api/accounts
Content-Type: application/json

{
  "accountHolderName": "John Doe",
  "initialBalance": 1000.00
}
```

#### Obtenir tous les comptes
```http
GET /api/accounts
```

#### Obtenir un compte par ID
```http
GET /api/accounts/{id}
```

#### Supprimer un compte
```http
DELETE /api/accounts/{id}
```

### Opérations bancaires

#### Effectuer un dépôt
```http
POST /api/accounts/{id}/deposit
Content-Type: application/json

{
  "amount": 500.00
}
```

#### Effectuer un retrait
```http
POST /api/accounts/{id}/withdraw
Content-Type: application/json

{
  "amount": 200.00
}
```

#### Effectuer un virement
```http
POST /api/accounts/transfer
Content-Type: application/json

{
  "fromAccountId": 1,
  "toAccountId": 2,
  "amount": 300.00
}
```

#### Consulter le solde
```http
GET /api/accounts/{id}/balance
```

### Historique des transactions

#### Obtenir l'historique d'un compte
```http
GET /api/accounts/{id}/transactions
```

---

## 📝 Exemples d'utilisation

### 1. Création d'un compte

**Requête :**
```bash
curl -X POST http://localhost:8080/api/accounts \
  -H "Content-Type: application/json" \
  -d '{
    "accountHolderName": "Alice Martin",
    "initialBalance": 2000.00
  }'
```

**Réponse :**
```json
{
  "id": 1,
  "accountHolderName": "Alice Martin",
  "balance": 2000.00,
  "createdAt": "2026-01-02T10:30:00"
}
```

### 2. Effectuer un dépôt

**Requête :**
```bash
curl -X POST http://localhost:8080/api/accounts/1/deposit \
  -H "Content-Type: application/json" \
  -d '{
    "amount": 500.00
  }'
```

**Réponse :**
```json
{
  "message": "Deposit successful",
  "newBalance": 2500.00
}
```

### 3. Effectuer un retrait

**Requête :**
```bash
curl -X POST http://localhost:8080/api/accounts/1/withdraw \
  -H "Content-Type: application/json" \
  -d '{
    "amount": 300.00
  }'
```

**Réponse :**
```json
{
  "message": "Withdrawal successful",
  "newBalance": 2200.00
}
```

### 4. Effectuer un virement

**Requête :**
```bash
curl -X POST http://localhost:8080/api/accounts/transfer \
  -H "Content-Type: application/json" \
  -d '{
    "fromAccountId": 1,
    "toAccountId": 2,
    "amount": 400.00
  }'
```

**Réponse :**
```json
{
  "message": "Transfer successful",
  "fromAccountBalance": 1800.00,
  "toAccountBalance": 2400.00
}
```

---

## 🧪 Tests

Pour exécuter les tests unitaires et d'intégration :

```bash
mvn test
```

---

## 🔧 Améliorations futures possibles

- **Sécurité**
  - Implémentation de Spring Security
  - Authentification JWT
  - Autorisation basée sur les rôles (Admin, User)

- **Fonctionnalités avancées**
  - Gestion de plusieurs devises
  - Système de notifications (email, SMS)
  - Limites de transaction quotidiennes
  - Historique détaillé avec filtres avancés
  - Génération de relevés bancaires (PDF)

- **Performance**
  - Mise en cache avec Redis
  - Pagination des résultats
  - Optimisation des requêtes JPA

- **Documentation**
  - Intégration de Swagger/OpenAPI pour la documentation interactive
  - Ajout de Javadoc complète

- **Déploiement**
  - Dockerisation de l'application
  - Configuration pour le déploiement cloud (AWS, Azure, Heroku)
  - CI/CD avec GitHub Actions

---

## 📄 Licence

Ce projet est développé dans un cadre académique et est disponible pour l'apprentissage et la référence.

---

## 👤 Auteur

**Reda Mataich**
- GitHub: [@reda777mataich](https://github.com/reda777mataich)

---

## 🤝 Contribution

Les contributions, issues et demandes de fonctionnalités sont les bienvenues !

---

## 📞 Support

Pour toute question ou problème, veuillez ouvrir une issue sur le repository GitHub.

---

**Note** : Cette application est conçue à des fins éducatives. Pour une utilisation en production, des mesures de sécurité supplémentaires et des tests approfondis sont nécessaires.
