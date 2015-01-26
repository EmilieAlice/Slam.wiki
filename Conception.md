## 1 - Afin de développer notre application, un Serveur de développement a été déployé
***


Une machine Debian SID [1] est installée dans le réseau local du Greta (machine repérée P101, actuellement en salle 306 près de la porte de communication avec la salle de cours voisine).

En autres, cette machine dispose des services suivants :
apache2 v2.4.10-8
php v5.6.3
mysql-server v5.5.40
mysql-workbench v6.2.3
phpmyadmin v4.2.12
tomcat v8.0.14
openssh-server v1.6.7

Adresse côté LAN : 192.168.92.10
FQDN côté LAN : sio92250.no-ip.org

Par ailleurs, les ports suivants sont redirigés sur le modem/routeur :
adresse WAN, tcp 10080 => adresse LAN, tcp 80
adresse WAN, tcp 18080 => adresse LAN, tcp 8080
adresse WAN, tcp 10022 => adresse LAN, tcp 22

Par exemple :
pour accéder à la page par défaut du serveur Apache2, vous devrez - depuis l'extérieur, saisir dans votre navigateur l'adresse suivante :** http://sio92250.no-ip.org:10080/**;

pour administrer cette machine par ssh depuis l'extérieur, vous devrez indiquer à votre client ssh (PuTty [2], par exemple), **sio92250.no-ip.org:10022**. Via ssh, il est également possible de profiter de scp et de sftp en utilisant, par exemple, le logiciel WinSCP [3]).

Informations de connexion :
**- user = root**
**- password = greta**

Les différents accès :
**- putty hote : sio92250.no-ip.org port : 10022**
**- accès sftp (avec filezilla) hote : sftp://sio92250.no-ip.org utilisateur : root mot de passe : greta**
**- le dossier ou déposer les WAR : /var/lib/tomcat8/webapps**

Git du projet :
**https://github.com/EmilieAlice/Slam.git**
(vous seront demandés vos identifiants et mots de passe)

Gmail du projet :
**login : lagarenne2015@gmail.com**
**mdp : azerty2015**

Une base de test sur le serveur MYSQL a été pour les tests. Il y a bien sur l'utilisateur root d'activé avec tout les privilèges. Un utilisateur Slam avec un mot de passe sio2015 a également été crée. Il a seulement le droit de faire des SELECT.

[1] https://wiki.debian.org/fr/DebianUnstable#Introduction
[2] http://www.putty.org/
[3] http://winscp.net/eng/docs/lang:fr


## 2 - Le candidat peut s'inscrire sur le site et recevoir un mail de confirmation pour valider.
***

Le site est présenté sur une page d'accueil **index.html**, où un lien est disponible pour l'inscription **FormulaireInscription.jsp**. Il faut que les champs obligatoire soient remplis pour accepter l'inscription.
Grâce à la servlet **Inscrire.java** les données entrés dans le formulaire sont envoyées à la base de données **lagarenne2015**.
Un mail est ensuite envoyé à l'utilisateur grâce à la classe **EnvoiMail.java**. Ce dernier contient un lien cliquable qui permet de valider l'inscription dans la base de données. Les utilisateurs peuvent desormais acceder à leur espace personnel.

Les données utilisateurs sont entrées dans la base de données grâce aux classes **DataBase.java** (qui permet la connexion à la base de données), et **PersonneHome.java** (qui contient les méthodes "valider", "insert", "update", "findById" et "delete").

Toutes les javadocs sont disponible avant chaque méthodes utilisées.