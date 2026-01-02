# Étude de cas : Clients Synchrones (RestTemplate vs Feign vs WebClient)

## 📋 Table des matières

- [Vue d'ensemble](#-vue-densemble)
- [Architecture](#-architecture)
- [Technologies utilisées](#-technologies-utilisées)
- [Structure du projet](#-structure-du-projet)
- [Versions des clients](#-versions-des-clients)
  - [Feign Version](#1-feign-version)
  - [RestTemplate Version](#2-resttemplate-version)
  - [WebClient Version](#3-webclient-version)
- [Service Discovery](#-service-discovery)
- [Prérequis](#-prérequis)
- [Installation et démarrage](#-installation-et-démarrage)
- [Comparaison des approches](#-comparaison-des-approches)
- [Tests de performance](#-tests-de-performance)
- [Endpoints API](#-endpoints-api)

---

## 🎯 Vue d'ensemble

Ce projet est une **étude de cas comparative** qui démontre trois approches différentes pour implémenter des clients HTTP synchrones dans une architecture microservices Spring Boot :

1. **Feign Client** - Client déclaratif avec annotations
2. **RestTemplate** - Client HTTP traditionnel synchrone
3. **WebClient** - Client HTTP réactif moderne (utilisé en mode synchrone)

Le projet illustre également l'intégration avec deux solutions de **service discovery** :
- **Eureka Server** (Netflix OSS)
- **Consul** (HashiCorp)

### 🎓 Objectifs pédagogiques

- Comprendre les différentes approches pour la communication inter-services
- Comparer les avantages et inconvénients de chaque approche
- Apprendre l'intégration avec les services de découverte (Service Discovery)
- Tester les performances avec JMeter

---

## 🏗 Architecture

Le projet implémente une architecture microservices simple avec deux services métier :

```mermaid
graph TB
    subgraph "Service Discovery"
        Eureka[Eureka Server :8761]
        Consul[Consul :8500]
    end
    
    subgraph "API Gateway"
        GW[Spring Cloud Gateway :8888]
    end
    
    subgraph "Microservices"
        Client[Service Client :8087]
        Voiture[Service Voiture :8088]
    end
    
    subgraph "Testing"
        JMeter[Apache JMeter]
    end
    
    Client -->|Register| Eureka
    Client -->|Register| Consul
    Voiture -->|Register| Eureka
    Voiture -->|Register| Consul
    
    GW -->|Route| Client
    GW -->|Route| Voiture
    
    Voiture -->|Get Client Info| Client
    
    JMeter -->|Load Test| GW
    
    style Eureka fill:#f9f,stroke:#333
    style Consul fill:#9cf,stroke:#333
    style GW fill:#ff9,stroke:#333
    style Client fill:#9f9,stroke:#333
    style Voiture fill:#9f9,stroke:#333
```

### Flux de communication

1. Les microservices s'enregistrent auprès du serveur de découverte (Eureka ou Consul)
2. L'API Gateway route les requêtes vers les services appropriés
3. Le Service Voiture communique avec le Service Client pour récupérer les informations client
4. Chaque version utilise un client HTTP différent pour cette communication

---

## 🛠 Technologies utilisées

| Technologie | Version | Utilisation |
|-------------|---------|-------------|
| **Java** | 17 | Langage de développement |
| **Spring Boot** | 4.0.0 | Framework principal |
| **Spring Cloud** | 2025.1.0-RC1 | Outils microservices |
| **Spring Cloud Consul** | - | Service discovery (Consul) |
| **Spring Cloud Netflix Eureka** | - | Service discovery (Eureka) |
| **Spring Cloud Gateway** | - | API Gateway |
| **Spring Cloud OpenFeign** | - | Client déclaratif |
| **Spring WebFlux** | - | WebClient réactif |
| **H2 Database** | - | Base de données en mémoire |
| **Lombok** | - | Réduction du code boilerplate |
| **Apache JMeter** | - | Tests de charge |

---

## 📁 Structure du projet

```
Etude-de-cas-Clients-Synchrones/
│
├── feign-version/              # Version utilisant Feign Client
│   ├── Client_MS/              # Service Client
│   ├── Voiture_MS/             # Service Voiture avec Feign
│   ├── Eureka_Server/          # Serveur Eureka
│   ├── GateWay/                # API Gateway
│   └── Jmeter/                 # Tests de performance
│
├── rest-template-version/      # Version utilisant RestTemplate
│   ├── SERVICE-CLIENT/         # Service Client
│   ├── SERVICE-VOITURE/        # Service Voiture avec RestTemplate
│   ├── Eureka-Server/          # Serveur Eureka
│   ├── GateWay/                # API Gateway
│   └── Jmeter/                 # Tests de performance
│
├── web-client-version/         # Version utilisant WebClient
│   ├── client/                 # Service Client
│   ├── car/                    # Service Voiture avec WebClient
│   ├── server_eureka/          # Serveur Eureka
│   └── Jmeter/                 # Tests de performance
│
└── README.md                   # Ce fichier
```

---

## 🔌 Versions des clients

### 1. Feign Version

**Feign** est un client HTTP déclaratif développé par Netflix qui simplifie l'écriture de clients de services web.

#### ✨ Caractéristiques

- **Interface déclarative** : Définition du client via une interface Java annotée
- **Intégration native** avec Spring Cloud
- **Load balancing** automatique
- **Circuit breaker** compatible (Resilience4j, Hystrix)

#### 📄 Implémentation

**Interface Feign Client** (`ClientService.java`):
```java
@FeignClient(name = "SERVICE-CLIENT")
public interface ClientService {
    
    @GetMapping("/clients/{id}")
    Client clientById(@PathVariable Long id);
}
```

**Configuration** (`application.properties`):
```properties
server.port=8088
spring.application.name=SERVICE-VOITURE

# Consul Configuration
spring.cloud.consul.host=localhost
spring.cloud.consul.port=8500
spring.cloud.consul.discovery.register=true
spring.cloud.consul.discovery.service-name=SERVICE-VOITURE
spring.cloud.consul.discovery.health-check-path=/actuator/health
```

#### ✅ Avantages

- Code minimaliste et lisible
- Abstraction complète de la communication HTTP
- Gestion automatique de la sérialisation/désérialisation
- Support natif du load balancing

#### ❌ Inconvénients

- Moins de contrôle sur les requêtes HTTP
- Peut être "magique" pour les débutants
- Dépendance supplémentaire

---

### 2. RestTemplate Version

**RestTemplate** est le client HTTP synchrone classique de Spring, largement utilisé mais maintenant en mode maintenance.

#### ✨ Caractéristiques

- Client HTTP **synchrone** et **bloquant**
- API simple et directe
- Largement documenté et utilisé

#### 📄 Implémentation

**Service avec RestTemplate** (`VoitureService.java`):
```java
@Service
public class VoitureService {
    
    @Autowired
    private RestTemplate restTemplate;
    
    private static final String CLIENT_SERVICE_URL = 
            "http://localhost:8888/SERVICE-CLIENT/api/client/";
    
    private VoitureResponse mapToVoitureResponse(Voiture voiture) {
        Client client = null;
        try {
            client = restTemplate.getForObject(
                    CLIENT_SERVICE_URL + voiture.getId_client(),
                    Client.class);
        } catch (Exception e) {
            System.err.println("Erreur: " + e.getMessage());
        }
        
        return VoitureResponse.builder()
                .id(voiture.getId())
                .marque(voiture.getMarque())
                .model(voiture.getModel())
                .matricule(voiture.getMatricule())
                .client(client)
                .build();
    }
}
```

#### ✅ Avantages

- API simple et intuitive
- Contrôle total sur les requêtes HTTP
- Pas de "magie" : code explicite
- Très bien documenté

#### ❌ Inconvénients

- **En mode maintenance** depuis Spring 5.0
- Code plus verbeux que Feign
- Gestion manuelle de la sérialisation
- Synchrone uniquement (bloquant)

> [!WARNING]
> RestTemplate est en mode maintenance depuis Spring 5.0. Spring recommande d'utiliser **WebClient** pour les nouveaux projets.

---

### 3. WebClient Version

**WebClient** est le client HTTP réactif moderne de Spring WebFlux, remplaçant de RestTemplate.

#### ✨ Caractéristiques

- Client HTTP **réactif** et **non-bloquant**
- Support des flux réactifs (Reactive Streams)
- Peut être utilisé de manière synchrone (avec `.block()`)
- API fluide et moderne

#### 📄 Implémentation

**Configuration WebClient** (`WebClientConfig.java`):
```java
@Configuration
public class WebClientConfig {
    
    @Bean
    @LoadBalanced
    public WebClient.Builder webClientBuilder() {
        return WebClient.builder();
    }
}
```

**Service API Client** (`ClientApi.java`):
```java
@Service
public class ClientApi {
    private final WebClient.Builder builder;
    
    public ClientApi(WebClient.Builder builder) {
        this.builder = builder;
    }
    
    public Client findClientById(Long id) {
        return builder.build()
                .get()
                .uri("http://SERVICE-CLIENT/api/clients/" + id)
                .retrieve()
                .bodyToMono(Client.class)
                .block();  // Utilisation synchrone
    }
}
```

**Configuration** (`application.yml`):
```yaml
server:
  port: 8082

spring:
  application:
    name: SERVICE-CAR
  cloud:
    consul:
      host: localhost
      port: 8500
      discovery:
        register: true
        service-name: SERVICE-CAR
        health-check-path: /actuator/health
```

#### ✅ Avantages

- Client **recommandé** par Spring
- Support réactif natif
- API moderne et fluide
- Meilleures performances en mode non-bloquant
- Support HTTP/2

#### ❌ Inconvénients

- Courbe d'apprentissage si nouveau à la programmation réactive
- Utilisation de `.block()` annule les avantages réactifs
- Plus complexe pour des cas d'usage simples

> [!TIP]
> Pour profiter pleinement de WebClient, utilisez-le de manière réactive avec `Mono` et `Flux` au lieu de `.block()`.

---

## 🔍 Service Discovery

### Eureka Server

**Eureka** est un service de découverte développé par Netflix dans le cadre de Spring Cloud Netflix.

**Configuration** (`application.properties`):
```properties
spring.application.name=Eureka_Server
server.port=8761
eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false
```

**Accès** : http://localhost:8761

### Consul

**Consul** est une solution complète de service mesh développée par HashiCorp.

**Configuration dans les microservices**:
```properties
spring.cloud.consul.host=localhost
spring.cloud.consul.port=8500
spring.cloud.consul.discovery.register=true
spring.cloud.consul.discovery.service-name=SERVICE-CLIENT
spring.cloud.consul.discovery.health-check-path=/actuator/health
```

**Accès** : http://localhost:8500

> [!NOTE]
> Les versions utilisent soit Eureka soit Consul. Consultez les fichiers de configuration pour savoir quelle version utilise quel service discovery.

---

## 📋 Prérequis

### Logiciels requis

- **Java 17** ou supérieur
- **Maven 3.6+**
- **Consul** (pour les versions utilisant Consul)
- **Apache JMeter** (pour les tests de performance)

### Installation de Consul

**Windows** :
```powershell
# Télécharger depuis https://www.consul.io/downloads
# Décompresser et ajouter au PATH
consul agent -dev
```

**Linux/Mac** :
```bash
# Installation via Homebrew (Mac)
brew install consul

# Ou téléchargement direct
wget https://releases.hashicorp.com/consul/1.x.x/consul_1.x.x_linux_amd64.zip
unzip consul_1.x.x_linux_amd64.zip
sudo mv consul /usr/local/bin/

# Démarrage
consul agent -dev
```

---

## 🚀 Installation et démarrage

### Option 1 : Démarrage manuel

#### 1. Démarrer le service de découverte

**Pour Eureka** :
```bash
cd [version]/Eureka_Server  # ou Eureka-Server ou server_eureka
mvn clean install
mvn spring-boot:run
```

**Pour Consul** :
```bash
consul agent -dev
```

#### 2. Démarrer l'API Gateway

```bash
cd [version]/GateWay
mvn clean install
mvn spring-boot:run
```

#### 3. Démarrer le Service Client

```bash
cd [version]/Client_MS  # ou SERVICE-CLIENT ou client
mvn clean install
mvn spring-boot:run
```

#### 4. Démarrer le Service Voiture

```bash
cd [version]/Voiture_MS  # ou SERVICE-VOITURE ou car
mvn clean install
mvn spring-boot:run
```

### Option 2 : Démarrage avec script

Vous pouvez créer des scripts pour automatiser le démarrage :

**Windows** (`start-all.bat`):
```batch
@echo off
start cmd /k "cd Eureka_Server && mvn spring-boot:run"
timeout /t 20
start cmd /k "cd GateWay && mvn spring-boot:run"
timeout /t 10
start cmd /k "cd Client_MS && mvn spring-boot:run"
timeout /t 10
start cmd /k "cd Voiture_MS && mvn spring-boot:run"
```

**Linux/Mac** (`start-all.sh`):
```bash
#!/bin/bash
cd Eureka_Server && mvn spring-boot:run &
sleep 20
cd ../GateWay && mvn spring-boot:run &
sleep 10
cd ../Client_MS && mvn spring-boot:run &
sleep 10
cd ../Voiture_MS && mvn spring-boot:run &
```

### Vérification

Une fois tous les services démarrés :

- **Eureka Dashboard** : http://localhost:8761
- **Consul UI** : http://localhost:8500
- **API Gateway** : http://localhost:8888
- **Service Client** : http://localhost:8087
- **Service Voiture** : http://localhost:8088 (ou 8082 pour web-client-version)

---

## 📊 Comparaison des approches

| Critère | Feign | RestTemplate | WebClient |
|---------|-------|--------------|-----------|
| **Simplicité** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Performance (sync)** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Performance (async)** | ❌ | ❌ | ⭐⭐⭐⭐⭐ |
| **Maintenance** | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Load Balancing** | ✅ Natif | ✅ Avec config | ✅ Avec config |
| **Circuit Breaker** | ✅ | ⚠️ Manuel | ✅ |
| **Réactif** | ❌ | ❌ | ✅ |
| **Verbosité** | Minimal | Moyen | Moyen |
| **Courbe apprentissage** | Facile | Facile | Moyenne |
| **Recommandé par Spring** | ✅ | ❌ (deprecated) | ✅ |

### 🎯 Recommandations

#### Utilisez **Feign** si :
- ✅ Vous voulez un code minimal et déclaratif
- ✅ Vous utilisez déjà Spring Cloud
- ✅ Vous n'avez pas besoin de programmation réactive
- ✅ Vous voulez une intégration facile avec Eureka/Consul

#### Utilisez **RestTemplate** si :
- ⚠️ Vous maintenez du code legacy
- ⚠️ Vous avez besoin de compatibilité avec d'anciennes versions
- ❌ **Évitez pour les nouveaux projets**

#### Utilisez **WebClient** si :
- ✅ Vous commencez un nouveau projet
- ✅ Vous voulez tirer parti de la programmation réactive
- ✅ Vous avez besoin de performances optimales
- ✅ Vous voulez utiliser les technologies recommandées par Spring

---

## 🧪 Tests de performance

Chaque version du projet inclut un dossier `Jmeter/` contenant des scripts de tests de charge.

### Lancer les tests JMeter

1. **Installer Apache JMeter**
   ```bash
   # Windows
   # Télécharger depuis https://jmeter.apache.org/download_jmeter.cgi
   
   # Linux
   sudo apt-get install jmeter
   
   # Mac
   brew install jmeter
   ```

2. **Exécuter les tests**
   ```bash
   cd [version]/Jmeter
   jmeter -n -t test-plan.jmx -l results.jtl -e -o report/
   ```

3. **Visualiser les résultats**
   - Ouvrir `report/index.html` dans un navigateur
   - Ou utiliser l'interface graphique de JMeter

### Métriques à surveiller

- **Throughput** : Nombre de requêtes par seconde
- **Response Time** : Temps de réponse moyen
- **Error Rate** : Taux d'erreur
- **CPU/Memory** : Consommation des ressources

---

## 🌐 Endpoints API

### Service Client

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| `GET` | `/clients` ou `/api/client` | Liste tous les clients |
| `GET` | `/client/{id}` ou `/api/client/{id}` | Récupère un client par ID |
| `POST` | `/api/client` | Ajoute un nouveau client |

### Service Voiture

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| `GET` | `/voitures` ou `/api/voitures` | Liste toutes les voitures avec info clients |
| `GET` | `/voiture/{id}` ou `/api/voiture/{id}` | Récupère une voiture par ID |

### Exemples de requêtes

**Récupérer tous les clients** :
```bash
curl http://localhost:8888/SERVICE-CLIENT/api/client
```

**Récupérer un client spécifique** :
```bash
curl http://localhost:8888/SERVICE-CLIENT/api/client/1
```

**Récupérer toutes les voitures** :
```bash
curl http://localhost:8888/SERVICE-VOITURE/api/voitures
```

**Ajouter un nouveau client** :
```bash
curl -X POST http://localhost:8888/SERVICE-CLIENT/api/client \
  -H "Content-Type: application/json" \
  -d '{"nom": "Dupont", "age": 30}'
```

---

## 📝 Notes importantes

> [!IMPORTANT]
> - Les bases de données H2 sont en mémoire et sont réinitialisées à chaque redémarrage
> - Les ports par défaut doivent être disponibles (8761, 8888, 8087, 8088)
> - Démarrez toujours le service discovery en premier

> [!CAUTION]
> Ne pas utiliser en production sans configuration appropriée de la sécurité, de la persistance et du monitoring.

---

## 🤝 Contribution

Ce projet est un projet pédagogique. Les contributions pour améliorer les exemples ou ajouter de nouvelles comparaisons sont les bienvenues.

---

## 📚 Ressources supplémentaires

- [Spring Cloud Documentation](https://spring.io/projects/spring-cloud)
- [OpenFeign Documentation](https://spring.io/projects/spring-cloud-openfeign)
- [WebClient Documentation](https://docs.spring.io/spring-framework/docs/current/reference/html/web-reactive.html#webflux-client)
- [Eureka Documentation](https://cloud.spring.io/spring-cloud-netflix/reference/html/)
- [Consul Documentation](https://www.consul.io/docs)

---

## 📄 Licence

Ce projet est fourni à des fins éducatives.

---

**Développé avec dark pour l'apprentissage des microservices Spring Boot**
