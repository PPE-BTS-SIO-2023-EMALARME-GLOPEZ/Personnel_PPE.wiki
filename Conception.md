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

