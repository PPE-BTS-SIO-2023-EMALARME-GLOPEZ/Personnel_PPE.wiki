# Architecture de la Base de données
## Modéle conceptuel de données 
![Personnel 3](https://user-images.githubusercontent.com/91618272/226358739-a6f794d8-ef5e-4414-8502-40076ab85e94.svg)

## Modéle logique de données relationnelles
**EMPLOYE** (<ins>id_employe</ins>, nom_employe, prenom_employe, password, mail, date_arrivee, date_depart, _#id_ligue_)<br>
**LIGUE** (<ins>id_ligue</ins>, nom_ligue, _#id_employe_)


# Architecture de l'application

Le design pattern Singleton est utilisé dans la classe `GestionPersonnel` qui représente l'application.
Il est utilisé pour garantir qu'une seule instance de cette classe soit créée pendant toute la durée d'exécution de l'application.

Le design pattern Singleton est implémenté dans cette classe en utilisant les caractéristiques suivantes:

- Un constructeur privé qui empêche la création d'une nouvelle instance de la classe en dehors de la classe elle-même.
- Une variable de classe privée statique `gestionPersonnel` qui stocke l'unique instance de la classe.
- Une méthode statique `getGestionPersonnel` qui renvoie l'unique instance de la classe. Cette méthode est synchronisée pour garantir que deux threads ne peuvent pas créer simultanément deux instances de la classe.
- Un contrôle à l'intérieur du constructeur qui vérifie si une instance de la classe existe déjà, si c'est le cas, une exception est levée pour empêcher la création d'une nouvelle instance.

## Classe GestionPersonnel

La classe `GestionPersonnel` implémente l'interface `Serializable`. Cette classe possède les caractéristiques suivantes:

- Une variable de classe privée statique `gestionPersonnel` qui stocke l'unique instance de la classe.
- Une variable de classe privée statique `passerelle` qui est utilisée pour la persistance des données de la classe `GestionPersonnel`. Cette variable utilise le design pattern Factory Method pour créer une instance de la classe `jdbc.JDBC` ou de la classe `serialisation.Serialization`.
- Une méthode statique `getGestionPersonnel` qui renvoie l'unique instance de la classe. Cette méthode utilise la variable `passerelle` pour récupérer l'instance de `GestionPersonnel` stockée dans la base de données. Si aucune instance n'existe en base de données, une nouvelle instance est créée.
- Un contrôle à l'intérieur du constructeur vérifie si une instance de la classe existe déjà. Si c'est le cas, une exception est levée. Si aucune instance n'existe, le constructeur initialise les variables de la classe, crée l'instance unique de la classe et la stocke dans la variable `gestionPersonnel`.

La classe `GestionPersonnel` possède également les attributs suivants:

- Une variable de classe privée `serialVersionUID` pour la sérialisation de la classe.
- Une variable d'instance privée `ligues` de type `SortedSet<Ligue>` qui stocke toutes les ligues enregistrées a la Maison des Ligues.
- Une variable d'instance privée `root` de type `Employe` qui représente le super-administrateur de la Maison des Ligues.

## Utilisation de la classe GestionPersonnel

Pour utiliser la classe `GestionPersonnel`, il suffit d'appeler la méthode statique `getGestionPersonnel()`. Cette méthode renvoie l'unique instance de la classe `GestionPersonnel`.

```java
GestionPersonnel gestionPersonnel = GestionPersonnel.getGestionPersonnel();
```
# Utilisation de JDBC ou Serialization pour stocker les données

L'application utilise une architecture qui permet de stocker les données soit avec JDBC (Java Database Connectivity), soit avec Serialization. Le choix du mode de stockage est déterminé par une variable statique `TYPE_PASSERELLE` dans la classe `GestionPersonnel`.

## JDBC

Si `TYPE_PASSERELLE` est égal à `JDBC`, l'application utilise JDBC pour stocker les données. JDBC est une API Java qui permet d'accéder à une base de données relationnelle. Dans le cas de cette application, la base de données utilisée est une base de données MySQL. 

L'implémentation JDBC se trouve dans la classe `jdbc.JDBC` et elle est appelée par la classe `Passerelle` qui est instanciée dans la classe `GestionPersonnel`.

## Serialization

Si `TYPE_PASSERELLE` est égal à `SERIALIZATION`, l'application utilise Serialization pour stocker les données. Serialization est un mécanisme Java qui permet de convertir des objets Java en une séquence d'octets, qui peuvent ensuite être stockés dans un fichier ou transférés sur un réseau.

L'implémentation Serialization se trouve dans la classe `serialisation.Serialization` et elle est appelée par la classe `Passerelle` qui est instanciée dans la classe `GestionPersonnel`.

## Fonctionnement

Lorsque l'application démarre, la méthode `getGestionPersonnel` de la classe `GestionPersonnel` est appelée pour récupérer l'unique instance de cette classe. Si cette instance n'existe pas encore, la méthode utilise la classe `Passerelle` pour récupérer l'instance existante (si elle existe) ou pour créer une nouvelle instance en utilisant soit JDBC, soit Serialization. 

L'utilisation de JDBC ou Serialization pour stocker les données dépend donc du choix de la valeur de la variable statique `TYPE_PASSERELLE` dans la classe `GestionPersonnel`.

