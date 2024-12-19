
# Structure des Fichiers :
   Organisation des fichiers
 ```
 /local_game_project/
 ├── index.html            # Fichier HTML principal
 ├── js/
 │   ├── pong.js
 │   └── pong_ai.js
 ├── css/
 │   └── styles.css
 └── images/
	 └── background.png
 ```

# Intégration dans Django :
   - Une fois le développement terminé, copier les fichiers dans les répertoires de l'application Django. Par exemple :
     - Les fichiers JavaScript (`pong.js`, `pong_ai.js`) dans `game/static/game/js/`.
     - Les fichiers CSS dans `game/static/game/css/`.
     - Les images dans `game/static/game/images/`.
     - Le fichier HTML principal dans `game/templates/game/`. 
	     - Ce fichier doit être ajusté pour être un template Django (avec les balises `{% static %}`, `{% load static %}` et `{% static 'path/to/file' %}` et autres).

## Voir aussi
- [[Pong game - HTML and JS integration - example in django]]