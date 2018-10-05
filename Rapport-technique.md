Projet : développer un protocole de communication pour exécuter du code contenu dans une base de donnée en gardant le temps de chargement des pages sous deux secondes


1. Contexte fonctionnel


Le contexte du projet est la création d'un système qui permettra l’exécution du code contenu dans une base de données et non dans un fichier de code comme c’est le cas habituellement. Un examen exhaustif des technologies disponibles montre qu’il n’existe actuellement aucun moyen d’exécuter le code à partir d’une base de données en plus de garder une connexion persistante entre la base et le client. Nous avons élaboré un modèle théorique qui permettrait de le faire tout en gardant le temps de chargement sous la barre des 2 secondes. 


Si nous réussissons notre modèle théorique, nous pourrons alors bâtir une interface graphique qui permettrait à un utilisateur d’interagir avec notre système en répondant aux requêtes en bas de 2 secondes.


2. Contexte technologique


Nous allons tenter de faire notre protocole de communication avec Javascript côté serveur avec Node.js et côté client avec React.js. La base de donnée utilisée sera PostgreSQL. 


Généralement, les sites utilisent un modèle de communication requête/réponse avec, par exemple, un serveur en REST API et un client intelligent qui interroge le serveur ou encore un serveur qui retourne le HTML directement à partir d'une template.


La différence entre notre projet et les technologies déjà connues réside dans le fait que normalement, le code est exécuté à partir d’un fichier de code (.php, .py, etc) tandis que nous essayons de réaliser l’exécution du code à partir de la base de données. 


Nous ferions une connexion qui reste ouverte entre le client et le serveur ce qui permettrait au serveur de pousser directement un updates aux clients concernés en plus d'exécuter le code contenu dans une collection de la base de donnée au lieu d'un traditionnel fichier de code. 


Cela signifierait une réactivité augmentée pour les utilisateurs, une économie substantielle sur les coûts de serveur car ils ne seraient pas interrogé sans raison par les clients ainsi qu'une capacité à reproduire le code sans avoir à l'héberger ailleurs ce qui constituerait un progrès technologique. 





3. Objectifs technologiques


Nous aurons atteint notre objectif technologique lorsque nous réussirons à exécuter une page Web bâtie en Javascript côté client et serveur liée par un système de modèle-vue-contrôleur contenu dans la base de donnée PostgreSQL, en moins de deux secondes. 



4. Enjeux technologiques


Pour le moment, aucun projet sur le Web ou open source ne permet de le faire. Les projets existants font une exécution directement à partir du fichier de code. Nous croyons le tout possible tout en étant conscient des risques technologiques associés au projet. Premièrement, l'exécution du code à partir d'une base de donnée PostgreSQL avec un code Django s'est avéré problématique pour garder le temps de chargement sous les deux secondes, donc, il y a un risque que Javascript pose le même problème. Deuxièmement, dans l'optique où nous réussissons à exécuter le code à partir d'une base de donnée, il y a un risque technologique par rapport à réussir à exécuter le code contenu dans la base de donnée en moins de deux secondes. Troisièmement, nous devons nous assurer que tous les protocoles de sécurité soient respectés.


5. Hypothèses de travail 


Notre hypothèse repose sur la possibilité de créer une interface en Javascript en exécutant du code contenu dans la base de donnée en PostgreSQL. En contrôlant les lignes de codes disponibles, nous pensons être capable de créer un protocole pouvant le faire.


Pour surmonter l’enjeu de la vitesse, nous avons décidé de choisir le même langage côté serveur et côté client. En effet, une nous avons déterminé après avoir utilisé Python qui offre l'avantage d'être compilé que la perte de vitesse principale était dûe au fait que le langage côté client et côté serveur différait. 


Enfin, nous croyons qu’en contrôlant les options de code disponibles, nous serons capable d’exécuter le tout de manière sécuritaire en respectant tous les protocoles de sécurité (XSS, CSRF, injection SQL et clickjacking)



6. Résumé des travaux 


Les travaux effectués ont été diverses qui ont commencé par une phase de planification technique. Ensuite, nous avons fait une étude de faisabilité technologique qui comprenait une recherche sur les techniques et méthodes que nous pourrions utiliser. 


Par la suite, la programmation informatique comporte la majorité des travaux effectués. Nous avons plus de 5000 commits à notre code. Les premières versions (de 0.1 à 0.4) du projet étaient programmées en Django/Python avec une base de donnée en MySQL. Ensuite, les version suivantes (de 0.5 à 0.7) ont programmées en Javascript et MongoDB. Plus recemment, nous avons programmés la version 0.8 et 0.9 en Javascript avec une base de donnée PostgreSQL. Nous avons suivi la philosophie du développement piloté par les tests (test driven development) qui assure que les bogues ne se réintroduisent pas dans notre système. 


Chaque itération du code a comportée une phase de collecte de donnée pour appuyer notre développement expérimental ainsi qu'une phase d'essai. 


7. Conclusions sur ce qu'on a découvert 


Nous avons appris que MySQL comporte une limitation par rapport à exécuter du code contenu dans sa base de donnée. En effet, une limitation sur le nombre de requête en cascade nous empêchait de faire des requêtes successives à la base de donnée pour exécuter une page sous les deux secondes, le temps dépassant souvent les 5 ou 6 secondes. 


De plus, nous avons fait un avancement technologique sur la structure d'un projet en Python en trouvant une structure qui permettait une exécution du code plus rapide tout en gardant tous les avantages d'une structure bien définie.


Nous avons fait une cascade de système de cache pour optimiser la vitesse d'exécution en plus de développer des outils d'essais. 


Nous avons appris que Django et Python étaient limités au niveau de l'écriture de code sensible dans une base de donnée et donc, nous avons développé plusieurs techniques de sérialisation pour faire accepter les lignes de codes directement dans la base de donnée. 


Nous avons appris les différences fondamentales dont MySQL et MongoDB (deux engins de base de donnée) gèrent l'entrée de code sérialisée et les meilleures techniques pour streamer ce contenu à un fichier de code pour l'exécuter en temps réel. 


Comme MongoDB comporte plusieurs problèmes de schématisation de base de donnée comme une impossibilité de créer des schémas moderne (Foreign Key, OneToOne, OneToMany, ManyToMany), nous pensions quand même être capable de faire fonctionner notre ORM sans ces schémas. Nous avons appris que l'absence de ces schémas est problématique, parce que les données répétées augmentent de manière significative la base de donnée. 


Aussi, nous avons appris que Javascript est définitivement supérieur à Python en ce qui a trait au temps d'exécution, surtout sur des VMs dans le cloud. 

