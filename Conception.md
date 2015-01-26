


###Le candidat peut s'inscrire sur le site et recevoir un mail de confirmation pour valider.
***

Le site est présenté sur une page d'accueil **index.html**, où un lien est disponible pour l'inscription **FormulaireInscription.jsp**. C'est la servlet **Inscrire.java** qui va permettre de faire ce lien.  
Il faut que les champs obligatoire soient remplis pour accepter l'inscription.  
Grâce à la servlet **Inscrire.java** les données entrées dans le formulaire sont envoyées à la base de données **lagarenne2015**.

Un mail est ensuite envoyé à l'utilisateur grâce à la classe **EnvoiMail.java**. Ce dernier contient un lien cliquable qui permet de valider l'inscription dans la base de données. Ce lien n'est valable que pendant un certain temps.  
Ce temps peut etre modifié grace à l'atribut **DELAI_VALIDATION** de la classe **PersonneHome.java**. Les utilisateurs peuvent désormais accéder à leur espace personnel.

Les données utilisateurs sont entrées dans la base de données grâce aux classes **DataBase.java** (qui permet la connexion à la base de données), et **PersonneHome.java** (qui contient les méthodes "valider", "insert", "update", "findById" et "delete").

Toutes les javadocs sont disponible avant chaque méthodes utilisées.