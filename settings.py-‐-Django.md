##  Pour des static files

Assurez-vous que votre projet Django est correctement configuré pour servir des fichiers statiques. Dans votre fichier `settings.py`, vérifiez que ces paramètres sont définis :

```python
# settings.py

STATIC_URL = '/static/'

# Si vous utilisez le serveur de développement de Django, assurez-vous que STATICFILES_DIRS est configuré si nécessaire
# STATICFILES_DIRS = [BASE_DIR / "static"]
```

En utilisant le tag `{% static %}` dans vos modèles, Django peut correctement servir vos fichiers statiques, que ce soit en développement ou en production (avec une configuration supplémentaire pour servir les fichiers statiques directement).

## Pour une stack ELK, logs to logstash
Modification du fichier `settings.py` de django pour sortir les logs sur Logstash.
--> Voir [[Stack ELK]]

## Pour Prometheus and grafana (monitoring)
Modification du fichier `settings.py` de django pour exposer automatiquement les métriques à l'URL `/metrics`. 
--> Voir [[Stack Monitoring]]