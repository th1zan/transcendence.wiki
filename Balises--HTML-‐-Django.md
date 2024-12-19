
Les balises Django, également appelées **balises de template Django**, sont des éléments utilisés dans les fichiers de template pour intégrer la logique et les fonctionnalités spécifiques de Django dans le code HTML. Elles permettent de manipuler des données, de générer du contenu dynamique, et d'insérer des éléments statiques comme des fichiers CSS ou JavaScript. 

Voici quelques balises couramment utilisées :

1. **`{% static 'path/to/file' %}`** : Utilisée pour référencer des fichiers statiques tels que des images, des fichiers CSS ou JavaScript. Elle résout le chemin du fichier en fonction de la configuration des fichiers statiques de Django.

   ```html
   <link rel="stylesheet" type="text/css" href="{% static 'game/css/style.css' %}">
   ```

2. **`{% url 'name_of_the_url_pattern' %}`** : Génère une URL pour un nom de schéma d'URL défini dans le fichier `urls.py`. Cela permet de lier des pages sans coder une URL en dur.

   ```html
   <a href="{% url 'game_home' %}">Home</a>
   ```

3. **`{% for item in list %}` ... `{% endfor %}`** : Utilisée pour itérer sur des listes ou des ensembles de données, permettant d'afficher des éléments répétés.

   ```html
   <ul>
       {% for game in games %}
           <li>{{ game.name }}</li>
       {% endfor %}
   </ul>
   ```

4. **`{% if condition %}` ... `{% endif %}`** : Utilisée pour conditionnellement afficher du contenu.

   ```html
   {% if user.is_authenticated %}
       <p>Welcome, {{ user.username }}!</p>
   {% else %}
       <p>Please log in.</p>
   {% endif %}
   ```

5. **`{{ variable }}`** : Une syntaxe pour afficher la valeur d'une variable passée au template depuis la vue.

   ```html
   <p>Hello, {{ user.first_name }}!</p>
   ```

Ces balises permettent de créer des templates flexibles et dynamiques qui peuvent interagir avec les données et les logiques définies dans l'application Django.