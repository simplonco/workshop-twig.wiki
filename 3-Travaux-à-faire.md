## Créer une base de template

Vous allez créé un layout de base qui vous permettra d'avoir la même structuration pour vos vues futures qui hériterons de cette base. Voici un exemple très simpliste d'un layout :

```
<!DOCTYPE html>
 <html>
  <head>
   <title>{% block title %}{% endblock %}</title>
  </head>
 <body>
  <div id="content">
   {% block content %}{% endblock %}
  </div>
  <div id="footer">
   {% block javascript %}{% endblock %}
  </div>
 </body>
 </html>
```

## Créer un thème enfant qui hérite de la base

Nous allons créer un thème enfant qui va hérité du template de base. Nous allons utiliser le tag

`{% extends 'base.html.twig' %}`

>    Oh, ça ne vous rappelle rien ? Le mot clé extends comme en PHP!

Une fois que vous avez spécifié que ce template enfant hérite de la base, vous pouvez à présent intégrer les blocks que vous désirer **réécrire** (override).

Par exemple, vous pouvez avoir la même structuration de page pour tout votre site, mais certaines pages doivent charger une librairie Javascript spécifique, dans ce cas, vous devez réécrire le block correspondant.

Vous devez donc créer un thème enfant index.html.twig qui hérite de base.html.twig et choisir parmi ces blocks suivants lesquels vous souhaitez réécrire

*    {% block content %}
*    {% block stylesheet %}
*    {% block javascript %}

## Charger dans des blocks spécifiques les fichiers de style et le javascript nécéssaire

Pensez bien à mettre vos ressources web publiques dans le dossier spécifique **'web'** et de les charger facilement avec `{{ asset('css/bootstrap.min.css') }}`

Exemple

```
{% block stylesheets %}
     <link rel="stylesheet" href="{{ asset(...) }}" type="text/css" />
     ...
{% endblock %}
```

>     À votre avis, où allons-nous mettre ce block? ;)

## Voir les données envoyés par le contrôleur

``{% dump(peoples) %}``

Cette commande permet de voir le contenu de votre entité sur votre vue là où vous le désirez, peut être très utile pour le debug.
## Manipuler les principales syntaxes (tags et filtres)

Maintenant, nous allons travailler un peu notre vue index.html.twig Dans le contrôleur, nous avons fait en sorte de binder le paramètre peoples qui fetch tout le contenu de l'entité Simplon (déjà créé dans le projet)

Vous allez donc utiliser les tags principaux de Twig pour afficher les contenus de l'entité

*      Grâce à une boucle, vous allez afficher les propriétés de chaque people
*     Grâce aux conditions, vous allez afficher l'image babyCoder.png pour les personnes qui ont comme valeur apprenant pour la propriété fonction
*    Et afficher l'image ninja.png pour les personnes qui ont comme valeur formateur pour la propriété fonction
*    Utiliser un filtre Twig pour dire de mettre la première lettre de leur nom et de leur prénom en Majuscule

>    À vous de chercher comment intégrer un filtre dans un tag Twig, may the force be with you

Exemples de tags

*    `{% for people in peoples %}`
*    `{% if people.fonction == ... %}`

## Intégrer un footer en include

Nous allons à présent utiliser le tag `{% include '...' %}` pour charger plus facilement des portions de code qui seraient amenés à être réutilisé

Par exemple, nous pouvons très bien faire un petit include de notre cher footer. **Pensez donc à faire de votre block footer une page Twig à part entière :)**
## Utilisation d'un macro Twig

Voici une fonctionnalité intéressante de la part de Twig, l'utilisation des macros. Un macro permet de définir une fonction Twig dans un fichier à part entière et de l'implémenter ailleurs.

Voici un exemple de définition d'un macro dans un fichier `functions.html.twig`
```
{% macro input(type) %}
    <input type="{{ type|default('text') }}" />
{% endmacro %}
```

Et un exemple d'intégration de ce macro dans une autre vue Twig
```
{% import "::functions.html.twig" as funcs %}
{{ funcs.input() }}
```
À présent nous allons externaliser la condition d'affichage des image pour les apprenants et formateurs. Vous allez donc créer un macro externe functions.html.twig et le charger dans votre vue index.html.twig

>    Pensez bien à envoyer les données en paramètre dans votre appel de votre macro ;)

## You win

Voici un petit screen des vues que vous devez normalement avoir dans votre projet

![](http://i.imgur.com/2RpW44S.png)

Bravo, vous avez à présent manipuler les principales fonctionnalités du moteur de template Twig! Vous pouvez être fier de vous :)

Vous êtes à présent bien armé pour affronter les regardes des gros dev Symfony qui vous demanderont d'afficher leurs méchantes données

See you next workshop!