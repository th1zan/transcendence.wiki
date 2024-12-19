## Intégration de Prometheus dans Django

1. **Installation de Django Prometheus** :
    - Bibliothèque `django-prometheus` pour exposer des métriques compatibles avec Prometheus.
    
    ```bash
    pip install django-prometheus
    ```
    
2. **Configuration de Django Prometheus** :
    
    - Ajout de `django_prometheus` à la liste des applications installées dans `settings.py` :
        
        ```python
        INSTALLED_APPS = [
           ...
           'django_prometheus',
        ]
        ```
        
    - Ajout du middleware et des backends Prometheus :
        
        ```python
        MIDDLEWARE = [
            'django_prometheus.middleware.PrometheusBeforeMiddleware',
            ...
            'django_prometheus.middleware.PrometheusAfterMiddleware',
        ]
        
        DATABASES = {
            'default': {
                'ENGINE': 'django_prometheus.db.backends.sqlite3',  # ou un autre backend de base de données
                ...
            }
        }
        ```
        
3. **Exposition des Métriques** :
    
    - Django Prometheus expose automatiquement les métriques à l'URL `/metrics`. Prometheus peut scraper cette URL pour collecter les données.

4. **Configuration de Prometheus** :
    
    - Ajout d'un job dans le fichier `prometheus.yml` :
        
        ```yaml
        scrape_configs:
          - job_name: 'django'
            static_configs:
              - targets: ['your_django_host:your_django_port']
        ```
        
5. **Configuration de Grafana** :
    - Ajoutez de Prometheus comme source de données dans Grafana.
    - Création de tableaux de bord pour visualiser les métriques collectées.

# Voir aussi
- [[Structure - django]]
- [[Docker-compose - concept]]

