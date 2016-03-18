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
###  :+1: Extrait de page.jsp
<blockquote> 
<html>
<body>
Une page HTML !
<script language="jsp">
// Traitement java
....
</script>
</body>
</html>
</blockquote> 




