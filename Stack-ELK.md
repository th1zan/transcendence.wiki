Modification du fichier `settings.py` de django pour sortir les logs sur Logstash.

```python
# settings.py

LOGGING = {
    'version': 1,
    'handlers': {
        'elk': {
            'class': 'logging.handlers.SysLogHandler',
            'formatter': 'verbose',
            'address': ('logstash', 5000),  # Adresse et port de Logstash
        },
    },
    'loggers': {
        'django': {
            'handlers': ['elk'],
            'level': 'INFO',
        },
    },
    'formatters': {
        'verbose': {
            'format': '{levelname} {asctime} {module} {message}',
            'style': '{',
        },
    },
}
```

# Voir aussi
[[Structure - django]]
[[Docker-compose - concept]]
