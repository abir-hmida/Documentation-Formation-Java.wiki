 <br>Les JSP sont un standard permettant de développer des applications Web interactives, c'est à-
dire dont le contenu est dynamique.</br>
 <br>Une page web JSP (repérable par l'extension .jsp) aura un contenu
pouvant être différent selon certains paramètres (des informations stockées dans une base de données, les
préférences de l'utilisateur,...) tandis qu'une page web "classique" (dont l'extension est .htm ou .html)
affichera continuellement la même information.</br>
<br>Les spécifications des JSP sont basées sur la technologie des servlets. </br><br>Les JSP ont vu le
jour afin de faciliter les développements webs.</br>
En effet, une servlet est écrite en Java. Le code HTML est imbriqué à l'intérieur du code Java
ce qui rend fastidieux toute modification importante du code HTML.
<br>Dans le cas d'application web d'envergure un grand nombre de page peut être nécessaire,
certaines parties de ses pages sont statiques et d'autres dynamiques.</br>
 <br>L'utilisation systématique des servlets impliques que l'on intègre l'ensemble du code HTML à l'aide d'instruction Java.</br>
<br>Les JSP sont intégrables au sein d'une page Web en HTML à l'aide de balises spéciales
permettant au serveur Web de savoir que le code compris à l'intérieur de ces balises doit être interprété afin
de renvoyer du code HTML au navigateur du client.</br>
<br>Une JSP est composée de code à destination du client ( HTML, WML, ...) et de code Java
inséré à l'intérieur de balise spéciale</br>
###  :+1: Extrait de page.jsp:

<img src="Bibliothèques\images\Capture.jpg" class="imageGauche"  />

###  :+1:Le fonctionnement des JSP:
<p>Une page utilisant les JSP est exécutée au moment de la requête par un moteur de JSP,
fonctionnant généralement avec un serveur Web ou un serveur applicatif. Le modèle des JSP étant dérivé
de celui des servlets (en effet les JSP sont un moyen d'écrire des servlets), celle-ci est donc une classe
Java dérivant de la classe HttpServlet, et utilisant les méthodes do Get() et doPost permettant de renvoyer
une réponse HTTP.

<br></br> Lorsqu'un utilisateur appelle une page JSP, le serveur Web appelle le moteur de JSP qui crée
un code source Java à partir du script JSP, compile la classe afin de fournir un fichier compilé (d'extension
.class), c'est-à-dire qu'il constitue en fait une servlet à partir du script JSP...

<br></br> En réalité ce processus est un peu plus perfectionné: le moteur de JSP vérifie si la date du
fichier .jsp correspond à celle du fichier .class. Le moteur de JSP ne transforme et compile uniquement la
classe au cas où le script JSP a été mis à jour. Ainsi, le fait que la compilation ne se fasse que lors de la
mise à jour du script JSP, fait de cette technologies une des plus rapides pour créer des pages dynamiques.

<br></br>En effet, la plupart des technologies de pages actives (ASP,PHP,...) reposent sur un code
interprété, ce qui requiert beaucoup de ressources pour fournir la réponse HTTP. Etant donné que les JSP
sont compilées (en fait il s'agit d'un bytecode) elles sont beaucoup plus rapides à l'exécution.</p>
###:+1:Caractéristiques des JSP:

Les JSP permettent donc d'écrire facilement des servlets, en incluant dans des balises
spécifiques le code JSP au sein du fichier HTML. De cette façon, elles fournissent une technologie rapide
afin de créer des pages dynamiques.
De plus, les JSP étant basées sur Java côté serveur possèdent toutes les caractèrisitques
faisant la force de Java:
* les JSP sont orientées objet
* les JSP sont portables

<ul style="list-style-type: none;padding-left: 10px;">
<li style="padding-bottom: 5px;"><span class="wikilink"><a href="https://github.com/abir-hmida/Documentation-Formation-Java/wiki/JEE">exemple de code jsp realisé au cours de mon alternance: </a></span></li>


