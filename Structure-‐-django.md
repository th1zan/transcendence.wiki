# Schema
![[thizan-all/1 PROJECTS/42 - Projet/20 - Transcendence/Home 2024-12-12 11.28.46.excalidraw.md#^area=ba2knQQ4GeFJ_v2ACzA4z|1200]]

# Tree
## Codeblock avec commentaires

```
transcendance_project/
├── db.sqlite3          # Database file used during development (consider using a PostgreSQL DB in a Docker container for production)
├── README.md           # Project documentation
├── manage.py           # Management script for common Django tasks
└── transcendance_website/
    ├── __init__.py     # Empty file indicating that this directory should be treated as a package
    ├── __pycache__/    # Directory containing compiled Python bytecode
    ├── asgi.py         # Entry point for ASGI-compatible web servers
    ├── settings.py     # Project configuration file, including static files, logging to Logstash, and Prometheus integration
    ├── urls.py         # URL routing definitions for the project
    ├── wsgi.py         # Entry point for WSGI-compatible web servers
    ├── authentification/  # Application managing user authentication
    │   ├── __init__.py
    │   ├── __pycache__/
    │   ├── models.py   # Defines data models (database tables)
    │   │   ├── class UserProfile  # Model for user profiles (name, email, password)
    │   │   └── class DoubleAuth   # Model for two-factor authentication (adjust as needed)
    │   ├── views.py    # View logic to handle login, logout, and two-factor authentication processes
    │   ├── urls.py     # URL path definitions specific to the authentication app
    │   └── templates/  # HTML templates for authentication forms and pages
    │       ├── inscriptionForm.html
    │       └── connexionPage.html
    ├── game/  # Application managing the Pong game
    │   ├── __init__.py
    │   ├── __pycache__/
    │   ├── models.py   # Defines data models for game sessions
    │   │   └── class Games  # Model for game sessions (player 1, player 2, game result)
    │   ├── views.py    # View logic to render the game and integrate JavaScript
    │   ├── urls.py     # URL path definitions specific to the game app
    │   ├── templates/  # HTML templates for the game, including JavaScript
    │   │   └── game.html
    │   └── static/     # Directory for static files specific to the game app
    │       └── game/
    │           ├── js/
    │           │   ├── pong.js
    │           │   └── pong_ai.js
    │           ├── css/
    │           │   └── style.css
    │           └── images/
    │               └── background.png
    └── stats/  # Application managing user statistics
        ├── __init__.py
        ├── __pycache__/
        ├── models.py   # Defines data models for user activity history
        │   └── class Stats  # Model for statistics (player 1, number of games, victories, losses, time played)
        ├── views.py    # View logic to render statistics
        ├── urls.py     # URL path definitions to access the statistics dashboard
        └── templates/  # HTML templates for the statistics dashboard
            └── dashboard.html
```

## Codeblock sans commentaire
```
transcendance_project/
├── db.sqlite3
├── README.md
├── manage.py
└── transcendance_website/
    ├── __init__.py
    ├── __pycache__/
    ├── asgi.py
    ├── settings.py
    ├── urls.py
    ├── wsgi.py
    ├── authentification/
    │   ├── __init__.py
    │   ├── __pycache__/
    │   ├── models.py
    │   │   ├── class UserProfile
    │   │   └── class DoubleAuth
    │   ├── views.py
    │   ├── urls.py
    │   └── templates/
    │       ├── inscriptionForm.html
    │       └── connexionPage.html
    ├── game/
    │   ├── __init__.py
    │   ├── __pycache__/
    │   ├── models.py
    │   │   └── class Games
    │   ├── views.py
    │   ├── urls.py
    │   ├── templates/
    │   │   └── game.html
    │   └── static/
    │       └── game/
    │           ├── js/
    │           │   ├── pong.js
    │           │   └── pong_ai.js
    │           ├── css/
    │           │   └── style.css
    │           └── images/
    │               └── background.png
    └── stats/
        ├── __init__.py
        ├── __pycache__/
        ├── models.py
        │   └── class Stats
        ├── views.py
        ├── urls.py
        └── templates/
            └── dashboard.html
```


## Liste avec commentaires
![list2astreeH|code()]
- transcendance_project/
	- db.sqlite3  # Database file used during development (consider using a PostgreSQL DB in a Docker container for production)
	- README.md   # Project documentation
	- manage.py   # Management script for common Django tasks
	- transcendance_website/
	  - __init__.py  # Empty file indicating that this directory should be treated as a package
	  - __pycache__/ # Directory containing compiled Python bytecode
	  - asgi.py      # Entry point for ASGI-compatible web servers
	  - settings.py  # Project configuration file, including static files, logging to Logstash, and Prometheus integration - see [[Stack ELK]] and [[Stack Monitoring]] and [[settings.py - Django]]
	  - urls.py      # URL routing definitions for the project
	  - wsgi.py      # Entry point for WSGI-compatible web servers
	  - authentification/  # Application managing user authentication
	    - __init__.py
	    - __pycache__/
	    - models.py   # Defines data models (database tables)
	      - class UserProfile  # Model for user profiles (name, email, password)
	      - class DoubleAuth   # Model for two-factor authentication (adjust as needed)
	    - views.py    # View logic to handle login, logout, and two-factor authentication processes
	    - urls.py     # URL path definitions specific to the authentication app
	    - templates/  # HTML templates for authentication forms and pages
	      - inscriptionForm.html
	      - connexionPage.html
	  - game/  # Application managing the Pong game - voir [[Pong game - HTML and JS integration - example in django]]
	    - __init__.py
	    - __pycache__/
	    - models.py   # Defines data models for game sessions
	      - class Games  # Model for game sessions (player 1, player 2, game result)
	    - views.py    # View logic to render the game and integrate JavaScript
	    - urls.py     # URL path definitions specific to the game app
	    - templates/  # HTML templates for the game, including JavaScript
	      - game.html
	    - static/     # Directory for static files specific to the game app
	      - game/
	        - js/
	          - pong.js
	          - pong_ai.js
	        - css/
	          - style.css
	        - images/
	          - background.png
	  - stats/  # Application managing user statistics
	    - __init__.py
	    - __pycache__/
	    - models.py   # Defines data models for user activity history
	      - class Stats  # Model for statistics (player 1, number of games, victories, losses, time played)
	    - views.py    # View logic to render statistics
	    - urls.py     # URL path definitions to access the statistics dashboard
	    - templates/  # HTML templates for the statistics dashboard
	      - dashboard.html


