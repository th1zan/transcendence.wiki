### Structure des Conteneurs

![[thizan-all/1 PROJECTS/42 - Projet/20 - Transcendence/Home 2024-12-12 11.28.46.excalidraw.md#^group=_58JS-x6cuPvzoglon7w_|transc_containers|600.svg]]

**Conteneur Nginx** : 

- Sert de serveur proxy inversé pour l'application Django.
- Distribue les requêtes entrantes aux services appropriés, tels que Django pour le contenu non-statique.
- Sert les fichiers statiques tels que les fichiers CSS, JavaScript, et les images. Cela permet de réduire la charge sur Django, car Nginx est optimisé pour servir des fichiers statiques rapidement et efficacement.
- *Non nécessaire pendant la phase initiale de développement*, car le serveur de développement intégré de Django peut gérer les requêtes.

**Conteneur Django** :

- Héberge l'application Django.
- Génère les pages HTML dynamiques en réponse aux requêtes des utilisateurs. Il traite la logique de l'application, les requêtes à la base de données, et renvoie les réponses HTML.
- Envoie des logs et des données pertinentes au stack ELK (à Logstash) pour la surveillance et l'analyse.
- Envoie des métriques à Prometheus sur les performances de l'application.
- Dnjango sera hébergé en production sur un container Gunicorn.

**Conteneur PostgreSQL** :

- Héberge la base de données PostgreSQL pour l'application Django.
- *Non nécessaire pendant la phase initiale de développement*, car une base de données SQLite intégrée est suffisante pour commencer.

### [[Stack ELK]]

**Conteneur Logstash** (optionnel, mais souvent utilisé) :

- Prend les logs de Django, les transforme et les envoie à Elasticsearch.
- Utilisé pour filtrer et formater les logs avant de les envoyer.

**Conteneur Elasticsearch** :

- Stocke et indexe les logs et les données envoyées par Django et Logstash.
- Permet des recherches et des analyses rapides des logs collectés.

**Conteneur Kibana** :

- Fournit une interface utilisateur pour visualiser, rechercher et analyser les données stockées dans Elasticsearch.
- Utilisé pour créer des tableaux de bord interactifs et des visualisations.

### [[Stack Monitoring]]

**Conteneur Prometheus** :

- Prometheus collecte des métriques à intervalles réguliers et est utilisé pour surveiller les performances de l'application et de l'infrastructure.

**Conteneur Grafana** :

- Grafana visualise les données collectées par Prometheus et permet de créer des tableaux de bord personnalisés pour surveiller les systèmes en temps réel.

# Docker
Un [[Docker-compose - concept]] permet d'illustrer la structure du projet en container.
# OLD

Schéma mermaid

```mermaid
graph LR;
    subgraph Web
        A[Nginx]
        B[Django]
    end
    subgraph Database
        C[PostgreSQL]
    end
    subgraph Stack_ELK
        D[Logstash]
        E[Elasticsearch]
        F[Kibana]
    end
    subgraph Monitoring
        G[Prometheus]
        H[Grafana]
    end

    A --> B
    B --> C
    B --> D
    D --> E
    E --> F
    
    B --> G
    G --> H
```
