Mercredi 02 Mars 2016
***
Réalisation d'un connexion entre une application WPF et une BDD mysql.
Bout de programme que j'ai réalisé puis par la suite incorporé au programme WPF de Mohamed Bougrine.

***

Mardi 01 Mars 2016
***
Tâche à accomplir:
* Ce connecter à une base de donnée.
J'ai réaliser un script jquery qui utilise donc Ajax afin de demander des informations en "sous terrain".
Ma page Index.html lance donc mon jquery.manu.js qui lui grâce à ajax lance ma page connect.php qui établit une connexion à la Bdd. Je récupère les données souhaité et je les affiches dans la console du navigateur web.
***
Mardi 26 Janvier 2016
***
[14h00:18h00]
***
Tâche à accomplir:
* Ce connecter à une base de donnée.

***
Problèmes rencontrés:

Pour ce faire j'ai utilisé de Ajax afin de pouvoir lancer une page en PHP qui me permettra de me connecter à la base de donnée. Pour ce test, j'ai mis en place un button qui lorsque je clique, doit lancer une page PHP, mais un message d'erreur au niveau de la console apparaît:

* XMLHttpRequest cannot load file:///C:/Users/hamma/Desktop/rao.html. Cross origin requests are only supported for protocol schemes: http, data, chrome, chrome-extension, https, chrome-extension-resource.
That means that you are trying to run the file without a server i.e. file:///[...] and for security reasons you can't run AJAX requests like that.

* You need to setup a server and run the page through that to send requests.

***
[8h00:10h00]
***
Tâche à accomplir: 
* Changer les valeurs d'un polyline SVG avec Jquery.

***

Lors de ces deux heures, j'ai du trouver un moyen de  pouvoir modifier les valeurs "points" d'un polyline 
(ex: polyline id="myrect" points="50,50 200,100 20,200 200,40 300,50 400,60") .Pour ce faire j'ai créer un fichier javascript afin de pouvoir rendre dynamique mon fichier html. Grâce à l'id "myrect" j'ai la possibilité d'avoir accès à mon polyline depuis le javascript. Le fichier javascript me permet d'utiliser le jquery. C'est grâce au jquery et à l'architecture DOM que j'ai accès à mon polynome et que je peut modifier ces attributs.