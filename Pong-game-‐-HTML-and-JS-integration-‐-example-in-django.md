### Exemple

1. **`views.py`** :
   - Rendre une page HTML pour le jeu :
     ```python
     from django.shortcuts import render

     def pong_game(request):
         return render(request, 'pong_game.html')
     ```

2. **`urls.py`** :
   - Définir le chemin pour accéder au jeu :
     ```python
     from django.urls import path
     from . import views

     urlpatterns = [
         path('pong/', views.pong_game, name='pong_game'),
     ]
     ```

3. **`templates/pong_game.html`** :
   - Inclure le JavaScript pour le jeu et l'IA :
     ```html
     <!DOCTYPE html>
     <html lang="en">
     <head>
         <meta charset="UTF-8">
         <title>Pong Game</title>
         <script src="{% static 'js/pong_ai.js' %}"></script>
     </head>
     <body>
         <canvas id="pongCanvas"></canvas>
         <script>
             // Code JavaScript pour initialiser le jeu
         </script>
     </body>
     </html>
     ```

4. **`static/js/pong_ai.js`** :
   - Contenir le code JavaScript pour l'IA et la logique du jeu :
     ```javascript
     // Exemples de fonctions JavaScript pour le jeu Pong
     function startGame() {
         // Initialisation du jeu et de l'IA
     }

     function aiMove() {
         // Logique simple de l'IA
     }

     // Appel de startGame lorsque la page est chargée
     window.onload = startGame;
     ```

# Voir aussi
- [[Balises  HTML - Django]]